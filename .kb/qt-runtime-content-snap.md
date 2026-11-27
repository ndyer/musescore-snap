# Preface

This document explains where Qt comes from for the MuseScore snap: which snap provides the libraries at build time, which snap provides them at run time, and how the two are wired together.

The short version is that the snap bundles **no Qt at all**. Qt headers and pkg-config files are consumed at build time from the `kde-neon-6` extension's SDK build-snaps, and every Qt shared object used at run time is bind-mounted from the `kf6-core24` content snap into `$SNAP/kf6`. The effective Qt version is therefore a property of the `kf6-core24` revision installed on the user's machine, not of this repository.

IMPORTANT: Read the `.kb/agents.md` file.


# Laws

## §1 - Qt is never bundled

The built snap contains no Qt libraries and must not contain any. `prime/usr/lib/x86_64-linux-gnu/` holds only the `dependencies` part's stage-packages and their transitive libs (alsa-lib, jack, portmidi, lcms2, hwy, libmnxdom); there is no `libQt6Core` or `libQt6Qml` anywhere under `prime/`.

## §2 - Runtime Qt comes only from `kf6-core24`

Qt shared objects reach the snap exclusively through the content interface plug `kf6-core24` (`content: kf6-core24-all`, matched by the provider's `kf6-core24-slot`, `read: [.]`) with `target: $SNAP/kf6`. The provider's entire root filesystem is mounted at `$SNAP/kf6`, so `$SNAP/kf6/usr/lib/$ARCH/libQt6Core.so.6` is the Qt that runs.

## §3 - Staged Qt is deleted before priming

`parts.cleanup` declares `build-snaps: [mesa-2404, kf6-core24]` and, in `override-prime`, deletes those snaps' `usr/lib` and `usr/share` contents from `$CRAFT_PRIME`. This guarantees the snap cannot ship a second, shadowing copy of Qt or the Mesa driver stack. Never remove or weaken this cleanup step.

## §4 - Build-time and runtime Qt are independent

Build-time Qt comes from the extension's `kde-qt6-core24-sdk` and `kf6-core24-sdk` build-snaps; the revisions actually used are recorded in `parts/kde-neon-6/sdk/state/build`. These are unrelated to the runtime provider's revision. A successful build says nothing about which Qt the user will run.

## §5 - Qt version is the first field of the provider version string

`kf6-core24`'s `version` is `<Qt>-<KF>-<Plasma>-<stamp>`, e.g. `6.11.2-6.31.0-6.7.5-26.08.2` means Qt 6.11.2, KDE Frameworks 6.31.0, Plasma 6.7.5. Read the Qt version from the first field; do not infer it from the `base`, from MuseScore's version, or from the SDK revisions.

## §6 - The provider's Qt can exceed MuseScore's supported ceiling

MuseScore's `buildscripts/cmake/SetupQt6.cmake` declares `find_package(Qt6 6.8 ...)` and `qt_standard_project_setup(REQUIRES 6.8 SUPPORTS_UP_TO 6.10)`. Because §2 forces the provider's Qt, a `kf6-core24` refresh that moves past that ceiling introduces incompatibilities the snap has no build-time control over. When MIDI, preferences or the GUI misbehave after a content-snap refresh, suspect a Qt-version jump first. The remedy is to backport the relevant upstream fix (see `## Qt version ceiling and backports` below) or to `snap refresh --hold kf6-core24` to freeze the provider.


# Concepts

## Build-time flow

`extensions: [kde-neon-6]` on the `musescore` app expands into a full set of app properties (plugs, environment, layout, command-chain, configure hook) and adds the SDK build-snaps. MuseScore's CMake build finds Qt through those SDK snaps using the extension-provided prefix, exactly as it would against a normal Qt 6 development install. The resulting binaries link `libQt6*.so.6` by soname, not by absolute path into the SDK.

Because only sonames are recorded, the binaries are indifferent to which provider supplies them. That is what allows the content snap to be swapped or refreshed underneath an unchanged build.

## Plug and environment wiring

From `prime/meta/snap.yaml`, the app-level settings that make the provider loadable:

- plug `kf6-core24`: `interface: content`, `content: kf6-core24-all`, `target: $SNAP/kf6`, `default-provider: kf6-core24`. The `default-provider` is what makes snapd auto-install and auto-connect the content snap on install.
- `environment.SNAP_DESKTOP_RUNTIME: $SNAP/kf6` — the extension's convention for "where the desktop runtime lives".
- `environment.PLATFORM_PLUG: kf6-core24` — selects which launcher branch runs.
- `environment.LD_LIBRARY_PATH: ${SNAP_LIBRARY_PATH}${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}:$SNAP/usr/lib:$SNAP/usr/lib/$ARCH` — seeds the search path with the snap's own directories (`$ARCH` is rendered per build platform, e.g. `x86_64-linux-gnu` on amd64).

Note the ordering consequence: the launcher *appends* the content snap's directories, so the snap's own libs win for any duplicated soname. Bundled libs always take precedence over the provider's.

## Command-chain resolution

The app runs `snap/command-chain/gpu-2404-wrapper` then `snap/command-chain/desktop-launch`, both vendored from the extension into `parts/kde-neon-6/sdk/`.

`desktop-launch` dispatches on `PLATFORM_PLUG`: values matching `kf5` go to the `kf5` launcher, values matching `qt6` go to the `qt6` launcher, and everything else falls through to the `kf6` launcher. Since `kf6-core24` contains neither substring, MuseScore takes the fall-through branch and hands off to `$SNAP/kf6/snap/command-chain/desktop-launch6`, i.e. a launcher shipped *inside the content snap*.

The handoff goes through `snap/command-chain/run`, which emulates `exec` in-process: it sets `BASH_ARGV0` to the target path, shifts, and `source`s it, so the script replaces the shell instead of spawning a child.

`hooks-configure-desktop` uses the same `PLATFORM_PLUG` test for the `configure` hook, but prepends `$SNAP/kf6/command-chain/desktop-launch6` (no `snap/` segment). That path is the hook's own concern, not the app's library resolution.

## What the provider's launcher does

`$SNAP/kf6/snap/command-chain/desktop-launch6` (revision-dependent, so it can change with a content snap refresh):

1. Guards with `snapctl is-connected kf6-core24` and exits 1 with `ERROR: not connected to the kf6-core24 content interface.` if the plug is disconnected.
2. Maps `SNAP_ARCH` to a multiarch triplet (`x86_64-linux-gnu`, `aarch64-linux-gnu`, ...).
3. `append_dir LD_LIBRARY_PATH` for `$SNAP_DESKTOP_RUNTIME/lib/$ARCH`, `.../usr/lib/$ARCH`, `.../usr/lib`, `.../lib`, then the Mesa, libunity and pulseaudio subdirectories, plus `/var/lib/snapd/lib/gl` and `/var/lib/snapd/lib/gl/vdpau` for the proprietary NVIDIA drivers.
4. Exports the remaining paths Qt and GLib read from the runtime: `XKB_CONFIG_ROOT`, `XCURSOR_PATH`, `FONTCONFIG_PATH`/`FONTCONFIG_FILE`, `XLOCALEDIR`, `LIBGL_DRIVERS_PATH`, `LIBVA_DRIVERS_PATH`, `__EGL_VENDOR_LIBRARY_DIRS`, `PIPEWIRE_*`, `SPA_PLUGIN_DIR`, `GST_PLUGIN_*`, `GI_TYPELIB_PATH`, and prepends `XDG_DATA_DIRS` / `XDG_CONFIG_DIRS` with `$SNAP/kf6/usr/share` and `$SNAP/kf6/etc/xdg`.

In short: `$SNAP_DESKTOP_RUNTIME` is the single root from which the launcher derives every path, and it points at the content snap mount.

## Plugins, QML modules and share directories

Neither the snap nor the content snap sets `QT_PLUGIN_PATH`, `QML2_IMPORT_PATH`, `QML_IMPORT_PATH`, `QT_PLUGIN_SCANNER` or `QT_QPA_PLATFORMTHEME` — verified by searching both command-chain directories and both manifests.

Qt instead falls back to its own compiled-in prefix, which resolves inside the provider: plugins at `$SNAP/kf6/usr/lib/$ARCH/qt6/plugins`, QML modules at `$SNAP/kf6/usr/lib/$ARCH/qt6/qml`. The content snap ships `usr/lib/$ARCH/qt6/{metatypes,modules,plugins,qml}` and a single `libQt6*.so.6.<version>` set in `usr/lib/$ARCH/`; it has no `qt.conf`.

Share-directory data reaches Qt through the `layout` section in `prime/meta/snap.yaml`, which exposes absolute paths Qt hardcodes:

- `/usr/share/qt6` → `$SNAP/kf6/usr/share/qt6`
- `/usr/share/X11` → `$SNAP/kf6/usr/share/X11`
- `/usr/share/Kvantum` → `$SNAP/lxqt-support/usr/share/Kvantum`
- `/usr/share/libdrm` (bind) and `/usr/share/drirc.d` (symlink) → `$SNAP/gpu-2404/...`
- `/usr/lib/$ARCH/alsa-lib` → `$SNAP/usr/lib/$ARCH/alsa-lib`

The `lxqt-support-core24` and `gpu-2404` plugs in the same section follow the identical content-snap pattern as `kf6-core24`.

## Version drift and pinning

Because the provider refreshes on its own schedule, the Qt a user runs can change without any change to this repository and without rebuilding the snap. Two consequences:

- A Qt-version-dependent bug can appear or disappear purely from a content snap refresh. Check the installed revision before attributing a regression to MuseScore.
- To freeze the Qt version, hold the provider: `snap refresh --hold kf6-core24`.

To determine the Qt actually in use:

- Host side: `snap list kf6-core24` (revision and version string), `snap info kf6-core24` (available revisions).
- Inside the confinement: `snap run --shell musescore -c 'ldd $SNAP/usr/bin/mscore | grep libQt6Core'` resolves the soname to the winning path, which should be under `/snap/kf6-core24/current/`.

Successful builds record the SDK revisions they used in `parts/kde-neon-6/sdk/state/build` (e.g. `kde-qt6-core24-sdk=57`, `kf6-core24-sdk=47`, `kf6-core24=69`), which describes the build environment, not the runtime.

## Qt version ceiling and backports

`kf6-core24` currently ships Qt 6.11.2, one minor above MuseScore's `SUPPORTS_UP_TO 6.10`. The v4.7.x series consequently needs upstream's Qt 6.11 fixes backported. The first such fix was a preferences-page instantiation failure: on Qt 6.11, `PreferencesDialog.qml`'s `Qt.createComponent(...).createObject(stack, ...)` returned null because each page's `height: parent.height` binding was evaluated while `parent` was still null, so *every* preferences page failed to instantiate and the pane rendered blank. Upstream fixed it in musescore/MuseScore `b9cafb63` ("Fix Preferences apply silently discarding changes when a page fails to instantiate", fixes #33841), which is part of the port on `main` and absent from the v4.7.x branch.

Backports live in `snap/patches/` and are applied by the `musescore-app` part's `override-pull` with `git apply`. Regenerate a patch with `git format-patch -1 --stdout` from a temporary commit in a pristine checkout. When the base version is bumped, re-check whether each patch still applies and drop the ones upstream has since merged into that branch.