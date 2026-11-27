# Preface

This document explains how MIDI input reaches the MuseScore snap and why a `command-chain` shim must re-point `ALSA_CONFIG_PATH` after the `kde-neon-6` runtime launcher has run.

MuseScore does not use PortMidi on Linux. MIDI input goes through the native ALSA sequencer (`snd_seq_open`) provided by `libasound`, whose device definitions live in that library's base configuration `/usr/share/alsa/alsa.conf`. The `kde-neon-6` runtime launcher, however, overrides `ALSA_CONFIG_PATH` to point at a minimal `asound.conf` that defines only the PulseAudio playback default. Because setting `ALSA_CONFIG_PATH` replaces the whole configuration, `alsa.conf` is never read, the sequencer is never defined, and every `snd_seq_open()` fails with `Unknown SEQ hw`. The fix is a command-chain shim that re-points `ALSA_CONFIG_PATH` at a file including both `alsa.conf` and the runtime `asound.conf`.

IMPORTANT: Read the `.kb/agents.md` file.


# Laws

## §1 - MIDI input uses the ALSA sequencer, not PortMidi

On Linux, MuseScore opens the ALSA sequencer via `libasound` (`src/framework/midi/internal/platform/lin/alsamidiinport.cpp`). Enumeration opens `"hw"` with `SND_SEQ_OPEN_INPUT`; connection opens `"default"` with `SND_SEQ_OPEN_INPUT | SND_SEQ_NONBLOCK`. The link line has no PortMidi. Never add `libportmidi*` to appease a MIDI problem; it is unused and the linter flags it.

## §2 - The kde-neon-6 launcher overrides `ALSA_CONFIG_PATH`

The kf6 runtime launcher (`$SNAP/kf6/snap/command-chain/desktop-launch6`, sourced by the snap's `snap/command-chain/desktop-launch`) exports `ALSA_CONFIG_PATH="$SNAP_DESKTOP_RUNTIME/etc/asound.conf"`. That file defines only `pcm.!default` and `ctl.!default`. Setting `ALSA_CONFIG_PATH` makes libasound treat that one file as the *entire* configuration, so `/usr/share/alsa/alsa.conf` — where `seq.hw` and `seq.default` are defined — is never loaded and every `snd_seq_open()` fails with `Unknown SEQ hw`. The launcher `exec`s the app, and it does so *after* any `environment` block in `snapcraft.yaml` is applied, so the override cannot be undone declaratively.

## §3 - A command-chain shim must re-point `ALSA_CONFIG_PATH`

`apps.musescore.command-chain` adds `snap/command-chain/alsa-launch`. Snapcraft appends project-declared `command-chain` entries *after* the extension's, yielding `gpu-2404-wrapper -> desktop-launch -> alsa-launch -> usr/bin/mscore`. Because the kf6 launcher `exec`s the next chain element rather than the app, the shim runs after that launcher has exported its environment and before `mscore`; it rewrites `ALSA_CONFIG_PATH` to a generated file that includes both `alsa.conf` and the runtime `asound.conf`. Keep this shim: removing it silently returns MIDI to the `Unknown SEQ hw` failure.

## §4 - The `alsa` interface and the ALSA configuration are independent

Connecting `musescore:alsa` (a `deny-auto-connection` interface granting `/dev/snd/*`) only unblocks device access. It does not supply the configuration. A connected `alsa` plug with a sequencer-less configuration still fails, which is why "MIDI does not work even though `alsa` is connected" is expected without §3.

## §5 - Audio playback does not depend on the sequencer

Playback reaches the sound server through the `pcm.!default` PulseAudio entry, not through the sequencer. The shim includes `asound.conf` last so that entry wins, which is why "sound works but MIDI doesn't" is consistent with §2 before the shim is in place.


# Concepts

## Verification

Confirm the shim runs and rewrites the path, from inside the confinement:

```
snap run --shell musescore -c '"$SNAP/snap/command-chain/gpu-2404-wrapper" /usr/bin/env' | grep '^ALSA_CONFIG_PATH='
```

This must print a path under `$SNAP_USER_DATA` (the generated file), not `$SNAP/kf6/etc/asound.conf`. To exercise the sequencer lookup itself (the LXD-based workshop has no `/dev/snd`), call it directly:

```
snap run --shell musescore -c '"$SNAP/snap/command-chain/gpu-2404-wrapper" python3 - <<PY
import ctypes
h = ctypes.c_void_p()
print(ctypes.CDLL("libasound.so.2").snd_seq_open(ctypes.byref(h), b"hw", 1, 0))
PY'
```

With the shim, a host with `/dev/snd/seq` returns `0`, and a host without it reports `open /dev/snd/seq failed` — which still proves the configuration resolved. Without the shim the call reports `Unknown SEQ hw` first. Hardware MIDI verification (device enumeration, note input) requires `/dev/snd` and must run on the host; the workshop supports only the structural checks above.

## Relationship to the Qt runtime

The deduplication performed by `parts.cleanup` and the runtime wiring it feeds are documented in `qt-runtime-content-snap.md`; that document's §3 forbids weakening the cleanup step. The `layout` entry mapping `/usr/share/alsa` to `$SNAP/kf6/usr/share/alsa` is retained as a defensive measure so the absolute path exists, but it is *not* sufficient on its own: the operative fix for MIDI is the `ALSA_CONFIG_PATH` override described in §2 and §3.
