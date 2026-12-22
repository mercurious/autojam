# autojam — handoff

## Mission
A native C++17/SDL2 app for the Retroid Pocket Flip 2 on ROCKNIX: it listens to a live jam through the mic (key,
chord, tempo, energy), a synth band plays along in time, and Gemma 4 E4B (local, via llamatalk) steers the band with
phrase-level plans and sings lyrics through Pocket TTS. Next: a first release that installs without a dev host.

## State
- `main` at `5fe3a06` (2026-11-15, AGENTS.md rewrite), pushed. `VERSION` 0.1.0. **No GitHub release yet**: installs
  so far were `flip2/install.sh` rsync deploys from the laptop to both test handhelds (last: `6b021c7`, 2026-10-19).
- Works on the device: listener + band, Gemma plans (GBNF-constrained, always parse), sung lyrics (syllables on the
  beat, TD-PSOLA to the melody), Gemma's ears (8 s of audio with each full plan) on devices with ≥ 10 GB and the E4B
  audio projector, USB audio and raw USB MIDI in/out (host side).
- Jam link: follows Underground Rap Machine's JSON beacon on UDP 47800 (`src/link.cpp`; `AJ_LINK`/`--link`, off
  with `off`). While fresh it supplies tempo, downbeat, key, exact mode and per-bar chord; after 3 s without a beacon
  it listens again. Tested only with the laptop standing in for Rap Machine (124 BPM D Phrygian locked within 5 s).
- Bundles the llamatalk `v0.1.0` release tarball (`LT_VER=0.1.0` in `build/build.sh`); servers on 8103 (LLM) and
  8104 (TTS), models from llamatalk's shared directory.

## Open problems
1. Not releasable as is: no `build/release.sh`, no on-device installer. Portmart's catalog entry expects asset
   `autojam-aarch64.tar.gz` with an `install.sh` hook inside, but `build.sh` makes `autojam-<ver>-aarch64.tar.gz`
   and `flip2/install.sh` is a host-side rsync script, not an on-device hook.
2. Never played with a live band on the device (README disclosure); the real Rap Machine ↔ autojam pair over Wi-Fi
   is untested.
3. Through the air the listener cannot find a tempo: a car12 mic recording of Rap Machine on another Flip 2 scored
   0/16 s (the speaker loses the kick and the 808). The link solves this for Rap Machine only.
4. The sung voice since `4a178f9` has not been judged by ear by the maintainer.
5. `tools/test_analysis.sh` covers only C major at 100 BPM.
6. The Flip 2 as a USB audio/MIDI *device* needs a ROCKNIX-GTK kernel config delta (`docs/USB.md`); not built.

## Next steps
1. Release path: add `build/release.sh` (copy autogamer/llamatalk: draft release of `main`, `.sha256`, `PREBUILT=1`),
   an on-device `install.sh` usable as portmart's hook, and an unversioned asset name `autojam-aarch64.tar.gz`
   (or change portmart's entry — coordinate with the portmart repo).
2. Test the real pair: Rap Machine on car8, autojam on car12, same Wi-Fi; check "linked to Rap Machine", key, chords.
3. A live-band session on the device with the maintainer; record verdicts in this file.

## Environment
- Never build on the laptop (8 GB, no SDL2 dev headers). `build/remote.sh etk-cloud` builds in docker on the node
  (`~/autojam-build`) and pulls `dist/` back; the node's llamatalk kit is `~/llamatalk-builds/llamatalk/dist/llamatalk`.
  Headless runs on the node: models in `~/autojam-models`, start `llama-server` :8103 and `tts-server` :8104, then
  `build/work/autojam-docker.sh … --headless N --network host` (E4B there: ~7.6 tok/s, a full plan ~48 s).
- `tools/test_analysis.sh` must pass after any change to analysis, tempo, chords or band rendering.
- etk-cloud drops UDP broadcast, even locally: test the link from the laptop on the LAN (a beacon on another port,
  headless autojam on car12 with `--link <port>`).
- Devices (both are test devices for this repo): car8 = `etk-rig` (8 GB, no audio projector, so no ears), car12 =
  `flip2-12g` (12 GB, models incl. `gemma-4-E4B-it-mmproj.gguf` in `/storage/games-external/models`). Install path
  `/storage/apps/autojam` (data/, logs/). Deploy only when the maintainer asks:
  `flip2/install.sh <host> --no-models` with the app quit.
- Capture must be S16LE/48 kHz/2ch (S24 is garbage on the SM8250 headset mic); `--jack-mic` installs the pin on stock
  ROCKNIX. Start servers with `ulimit -c 0`.

## Pointers
- `AGENTS.md`: architecture, threads, audio-thread rules, conventions, commands. `README.md`: what the user sees,
  controls, how Gemma takes part. `docs/USB.md`: kernel facts and the gadget delta. `DECISIONS.md`.
- Rap Machine side of the link: `mercurious/ug-rap-machine` (`flip2/server.py`, `URM_LINK_PORT`).
