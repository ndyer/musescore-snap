# Preface

How this repository uses the Workshop environment: which action runs what, where the
SDK lives, and the `project-` prefix subtlety that trips up references. Read this
before adding an action or a connection.

IMPORTANT: Read the `.kb/agents.md` file.


# Concepts

## Running actions

All building happens in a [Workshop](https://ubuntu.com/workshop/docs/)
environment. Use `workshop run -- <action> [arguments...]`; the `--` disambiguates
the action from the workshop name when they overlap. `workshop --help` lists actions.
The local runner's header at `.workshop/musescore-snap-sdk/workshop` documents its
behavior and limitations.

There is no `setup` action: snapcraft, shellcheck, yamllint and the runner's Python
dependencies (PyYAML) are installed by the `setup-base` hook of the
`musescore-snap-sdk` SDK at launch and refresh (see
`.workshop/musescore-snap-sdk/hooks/setup-base`).

The `setup-project` hook (same directory) runs at every launch and applied refresh,
after `/project` is mounted, and installs the in-workshop `workshop` action runner at
`/usr/local/bin/workshop`.

## Definition, actions and SDK naming

The workshop definition is `.workshop/musescore-snap.yaml`; actions are plain bash
with `errexit`/`pipefail` set. The in-project SDK is listed with a `project-` prefix in
`sdks:` (`project-musescore-snap-sdk` for `.workshop/musescore-snap-sdk/sdk.yaml`), but
plug and slot references elsewhere (e.g. `connections:`) would use the bare name
(`musescore-snap-sdk`), because the `project-` prefix only selects the source and is
not part of the name. The SDK declares a single plug, `desktop` (`interface:
desktop`, named exactly `desktop` as the interface requires). It auto-connects to the
system SDK's `system:desktop` slot, so this workshop needs no `connections:` entries.
The plug exposes the host display server to the workshop, which lets the installed
snap reach X11/Wayland when launched with `snap run musescore` from inside it.

## The actions

- `build` — `sudo snapcraft pack --destructive-mode "$@"` in `/project`. The base
  (`ubuntu@24.04`) matches the snap's `core24` base, so it builds on the workshop host.
  The cmake part's `MUE_DOWNLOAD_SOUNDFONT=ON` makes the first build download a
  soundfont, and MuseScore's Qt build is heavy: expect a long, network-dependent first
  build.
- `clean` — `sudo snapcraft clean --destructive-mode`.
- `install` — installs the newest `./musescore_*_amd64.snap` by modification time with
  `sudo snap install --dangerous`.
- `stats` — reports what the last build produced: sizes under `parts/` and `prime/`, and
  the built snap.
- `lint` — shellcheck on the SDK hooks, `py_compile` on the runner, and yamllint on
  `snap/snapcraft.yaml`, the workshop definition and the SDK manifest.

## Destructive mode only (no LXD)

Every `snapcraft` invocation must pass `--destructive-mode`; the actions above already
do. The workshop host is the build host, which is the point of basing it on
`ubuntu@24.04`.

The `lxd` snap is deliberately **not** installed in this workshop. Without it,
snapcraft cannot fall back to building inside an LXD container, so a stray
`snapcraft`/`snapcraft clean` run that omits `--destructive-mode` errors out instead of
silently starting a nested LXD build environment. Running LXD inside the workshop is
undesirable: snapcraft implements non-destructive builds as an LXD "buildd" base
instance, and killing the client mid-build leaves that container running and burning
CPU until it is stopped by hand.

If a flagless `snapcraft` run ever appears to hang or to want LXD, do not reinstall it;
correct the command to use `--destructive-mode` instead.
