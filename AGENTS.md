# Repository Guidelines

Memory: read HANDOFF.md first; record decisions in DECISIONS.md; update both and commit before ending a session (see ~/AGENTS.md § MEMORY).

## Git identity firewall

The maintainer has two GitHub identities that must never cross. Each repo belongs to exactly
one of them, and the owner of its `origin` remote decides which. Every commit, push, issue,
PR and doc in this repo uses this repo's identity only.

**Lane: `mercurious` (pseudonymous).** This repo is `mercurious/autojam` (public, sister of
llamatalk, retro-voice-chat, autogamer, ug-rap-machine and fliptribe).

- Commit as `mercurious <dutch.money@gmail.com>`. That is already this repo's `user.email`.
- Keep the maintainer's real name, institution and other accounts out of everything here:
  code, docs, commit messages, issues and PRs. Nothing in this repo may link this identity to
  the other one.
- `gh` usually has the other account active. Before pushing, or if a push fails with
  "Repository not found" or 403, run `gh auth switch --user mercurious`. When you're done,
  switch back to the account that `gh auth status` showed as active before.

On the maintainer's machines, a Claude Code `PreToolUse` hook enforces this:
`~/.claude/hooks/git-identity-firewall.py`, registered on `Bash` in `~/.claude/settings.json`.
It runs before `git commit|merge|rebase|cherry-pick|am|revert|push`, including inside
`ssh HOST '...'`, and before `gh repo create --push` and `gh pr create`. It denies the command
when the identity doesn't belong to the owner's lane. A repo with no remote is allowed.

A second firewall runs inside git itself (`core.hooksPath` = `~/.config/git/identity-firewall/hooks`):
`pre-commit` and `commit-msg` block the other lane's names and addresses in staged changes, paths
and messages; `pre-push` checks every outgoing commit. Never pass `--no-verify` or change
`core.hooksPath`; only the maintainer may bypass a block.

## Project Overview

autojam: a C++17 jam-band app for aarch64 ROCKNIX handhelds. It listens to a mic (key, chords,
tempo), plays a synthesized band that follows, and uses a local LLM (Gemma via llama.cpp) to plan
lyrics/style, voiced by a local TTS (Pocket TTS) and resynthesized onto the melody. Runs
fully offline; `--no-llm` degrades to band-only. Version in `VERSION`.

## Architecture & Data Flow

```
MicCapture ─┬─> Analysis.feed ──> Hearing snapshot ─┐
 (or WAV)   ├─> Engine.micIn (autotune/monitor)     ├─> Brain (LLM) ─> Plan
            └─> Brain.hear                          │        │
JamLink (UDP) / MidiIn / tap ──overrides──> Analysis │        v
                                    Engine (band, SDL audio callback) <─ applyPlan
                                       └─> BandState snapshot ─> ui / MidiOut
```

- `src/main.cpp`: entry, CLI modes (`--window`, `--wav`, `--no-llm`, `--analyze`, `--render`),
  env vars, SDL audio callback (SCHED_RR prio 5, pinned to CPU 7), thread wiring.
- `mic`: `MicCapture` over PulseAudio simple API (48 kHz S16 stereo) plus watchdog and WAV replay.
- `analysis`: HOP 512, YIN pitch, chroma, chord/key/tempo. Publishes under a mutex.
- `player`: `Engine` = the band. DSP runs in the audio callback; `applyPlan` heap-allocates a
  `Plan*` that `handle` deletes.
- `brain`: planner + speaker threads; SSE chat to llama-server (port 8103) with GBNF grammar;
  `parsePlan` clamps values 0..3. TTS server on 8104.
- `singer`/`autotune`: offline TD-PSOLA-style syllable-to-melody; live YIN pitch glide.
- `link` (UDP 47800, JSON `app=="rap-machine"`), `midi`, `sysaudio` (`pactl` via `popen`, sysfs), `ui`/`gfx` (SDL2, 1920x1080 layout).
- Header-only helpers: `synth.h` (`dsp::` Osc/SVF/ADSR/Drums/Reverb), `plan.h`, `theory.h`, `json.h`, `http.h`, `fft.h`.

**Threads:** capture (+watchdog), SDL audio callback, Brain planner/speaker, JamLink receiver,
MidiIn reader, SDL main/UI loop. Cross-thread state is exchanged through snapshot getters
(`get()`, `state()`).

## Key Directories

- `src/` all C++ (flat; `file(GLOB src/*.cpp)` picks up new files automatically).
- `build/` container build (`build.sh`, `remote.sh`, `Containerfile`); `build/work` is scratch.
- `flip2/` device `launch.sh` (starts servers + app) and `install.sh` (rsync deploy).
- `tools/` test script, test-jam generator, USB gadget script.
- `extras/` WirePlumber S16 capture pin. `assets/fonts/` Liberation Sans. `docs/USB.md` kernel/USB notes.
- `dist/` generated release output (gitignored).

## Development Commands

```sh
build/build.sh                    # container build (podman; ENGINE=docker, JOBS=4) -> dist/autojam-<ver>-aarch64.tar.gz
build/remote.sh etk-cloud         # same, built on the docker node, dist/ pulled back
tools/test_analysis.sh [binary]   # ground-truth test (uses build/work/autojam, else dist/autojam/autojam)
autojam --window --wav jam.wav --no-llm        # desktop run
autojam --analyze jam.wav ; autojam --wav jam.wav --render band.wav --seconds 30
flip2/install.sh flip2-12g [--jack-mic|--no-models]   # deploy: operator only
```

No linter/formatter is configured. Runtime env: `AUTOJAM_ASSETS|DATA|LLM|TTS|SOURCE|EARS|MIDI|AUTO|LINK|VOICE`;
launcher env: `AJ_NO_AI=1`, `AJ_MODEL=e2b`, `AJ_EARS`, `AJ_LLM_PORT`, `AJ_TTS_PORT`, `AJ_MIDI`, `AJ_LINK`.

## Code Conventions & Common Patterns

- `#pragma once`; each header opens with `// autojam: <purpose>`.
- Types PascalCase; namespaces lowercase (`dsp`, `theory`, `json`, `http`, `sysaudio`);
  functions/members camelCase; constants `static constexpr` or UPPER_CASE; globals prefixed `g`.
- **No exceptions.** Return `bool` with a `std::string& error` out-param, or set a state `error`
  field; log with `fprintf(stderr, ...)`. Features degrade rather than fail (no LLM, no TTS ->
  `upsample2x`).
- **Audio-thread rules:** no allocation after construction; `try_lock` on shared state; lock-free
  SPSC ring for mic input; lock order cmdMu -> lineMu -> stateMu. Don't add blocking calls there.
- Warnings are on (`-Wall -Wextra`); keep the build clean. Link deps are only SDL2, SDL2_ttf, libpulse-simple, m, pthread.
- Hand-rolled JSON/HTTP/FFT: don't pull in third-party libs.

## Important Files

`CMakeLists.txt`, `src/main.cpp`, `src/player.cpp`, `src/analysis.cpp`, `src/brain.cpp`, `src/plan.h`,
`flip2/launch.sh`, `build/build.sh`, `tools/test_analysis.sh`, `THIRD_PARTY.md` (update when adding deps/assets).

## Runtime/Tooling Preferences

- Target: aarch64 Linux (ROCKNIX 2.41), glibc 2.39 / GLIBCXX_3.4.33, hence the `ubuntu:24.04` build image.
- Build with CMake + Ninja inside the container; no cross toolchain file. Don't build on the laptop host.
- Tests need `python3` (stdlib only). Bundled llamatalk kit is pinned (`llamatalk v0.1.0`).
- Capture must be S16LE/48 kHz/2ch (S24 is garbage on the SM8250 headset mic).
- Deploying (`flip2/install.sh`) and releasing are the operator's actions: prepare the command, hand it over.
- `etk-rig` (`SM8250.local`) is the 8GB version; `flip2-12g` is the 12GB visionox version.

## Testing & QA

- `tools/test_analysis.sh` is the only test (shell e2e, not wired to CMake/ctest). It generates a
  deterministic C-major 100 BPM jam with `tools/make_test_jam.py`, runs `--analyze`, renders the
  band offline, then analyzes the render. Passes only if key = C major, tempo within +-3 of
  100/200/50, and chords C, F, G, Am are present, and the render is not silent.
- It **must pass before a change to `src/analysis.cpp` is done**. Run it after any change to
  analysis, tempo, chord or band rendering.
- Minor keys and other tempos are not covered; use `make_test_jam.py out.wav --key A --minor --bpm 90` ad hoc.
- UI/audio/device behavior can't be tested here; state that limit rather than claiming verification.
