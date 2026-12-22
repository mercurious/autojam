# Decisions

- 2026-10-17 — Native C++17 + SDL2 linking only SDL2, SDL2_ttf, libpulse-simple, m and pthread; JSON, HTTP and FFT are hand-rolled — the device ships those libraries, and no third-party code to vendor (AGENTS.md)
- 2026-10-17 — Gemma never plays notes: the band follows the room on its own and Gemma writes phrase-level plans applied on the next bar — E4B makes ~6 tok/s on the Flip 2's CPU (README "How Gemma takes part")
- 2026-10-17 — Bundle the published llamatalk `v0.1.0` tarball (`LT_VER`) instead of building llama.cpp here; models come from llamatalk's shared directory (build/build.sh)
- 2026-10-17 — Capture is pinned to S16LE/48 kHz/2ch — PipeWire's S24 is garbage on the SM8250 headset mic (extras/51-autojam-capture-s16.conf)
- 2026-10-17 — Build in an Ubuntu 24.04 container on the etk-cloud node (docker), never on the laptop — glibc 2.39 < ROCKNIX 2.41, and the laptop is the 8 GB daily driver (build/remote.sh)
- 2026-10-18 — Plans are sent as a compact GBNF grammar with no whitespace, not a JSON schema — with Gemma's ears the plans overran the token limit (7d23ca6)
- 2026-10-18 — Sung lines are rendered offline: syllables found from pitch and level, vowel onsets on the beat, TD-PSOLA at the melody's pitch, played without the live autotune — autotuned TTS still sounded spoken (4a178f9)
- 2026-10-18 — Gemma's ears only when the E4B audio projector is present and the device has ≥ 10 GB (`AJ_EARS` overrides) — memory cost on the 8 GB unit (flip2/launch.sh)
- 2026-10-18 — Follow Rap Machine through its own read-only JSON beacon on UDP 47800 (separate from HI5S tempo sync on 5150), with link data overriding the listener while fresh and a 3 s fallback to listening — through the air the listener got 0/16 s of tempo right (6b021c7)
- 2026-10-18 — Both handhelds (8 GB car8 and 12 GB car12) are test devices for autojam; deploys and releases happen only when the maintainer asks (0807f9a)
