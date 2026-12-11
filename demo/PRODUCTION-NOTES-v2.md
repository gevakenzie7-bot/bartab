# BarTab demo video v2 — production notes

**File:** `bartab-demo-v2.mp4` — 92.33 s, 1280x720, H.264 + AAC stereo 44.1 kHz, 5,336,374 bytes (~5.1 MiB)
**Status:** in review by the user; v1 (`bartab-demo.mp4`, 89.5 s) remains the video in the submitted DoraHacks Build (Build ID 54171, Under Review). Do NOT swap v2 into the Build until the user approves.
**Built:** 2026-12-11 ~16:47–17:00 WIB, because v1 felt boring — user asked for more animation, more slides, and a human touch.

## What changed vs v1

- 9 narration slides (v1: 5), plus 3 b-roll interstitials = 12 segments.
- Animated transitions: 0.8 s crossfades throughout; Ken Burns zoom (1.00→1.08) on every static slide.
- Animated escrow progress bar: fills gold as Bob → Carol → Alice each pay 300,000 ugnot; animated counter counts up to 900,000 ugnot; green checkmarks pop in per payer ("PAID ✓"); "ALL PAID IN FULL" badge.
- Animated settle: escrow bar drains to 0, "SETTLED ✓" stamp pops, "900,000 ugnot → Alice", "RealmBalance: 0".
- Human touch: real photos (Pexels, free to use) on hook + closing slides, with speech bubbles — Bob: "I already paid!", Carol: "Wait, how much do I owe?".
- Warmer, faster narration: AI voice Aria at 108% speed (v1: 100%).
- Light generated music bed (plucked pentatonic arpeggio, C–Am–F–G, 96 BPM) at 14% volume, ducked under narration; payment chimes on each PayShare; settle arpeggio chime.
- Closing invitation: "Split the bill, not the friendship. Try BarTab: open a tab, settle it on-chain, and never chase a friend for money again."

## Segment timeline (seconds)

| # | Segment | Start | Dur |
|---|---------|-------|-----|
| 1 | S1 hook — photo + speech bubbles | 0.00 | 8.81 |
| 2 | S2 problem — paying the bill photo | 8.01 | 7.62 |
| 3 | B1 b-roll — friends celebrating (park) | 14.83 | 3.00 |
| 4 | S3 BarTab intro — what it does | 17.03 | 10.10 |
| 5 | S4 CreateTab + AddMember | 26.33 | 9.07 |
| 6 | S5 AddExpense — 900,000 bill | 34.60 | 10.47 |
| 7 | B2 b-roll — stacked hands | 44.27 | 3.00 |
| 8 | S6 PayShare — escrow bar fills, counter, checkmarks | 46.47 | 15.77 |
| 9 | S7 Settle — bar drains, SETTLED stamp | 61.44 | 10.03 |
| 10 | B3 b-roll — woman laughing | 70.67 | 3.00 |
| 11 | S8 live proof — Render card, Settled, RealmBalance 0 | 72.87 | 10.84 |
| 12 | S9 close — toast photo, invitation, repo + realm links | 82.91 | 9.40 |

## Audio

- Narration: 9 segments, AI TTS voice Aria, speed 108, total ~78.7 s. Measured final mix: mean −19.6 dB, max −0.7 dB (no clipping).
- Music: generated (numpy) plucked pentatonic arpeggio, 93 s, peak-normalized, volume 0.14 with 1 s fades.
- Chimes: G5+E6 on each payment (S6 +4.0/7.0/10.0 s), C6+E6+G6 arpeggio on settle (S7 +4.5 s).

## Sources (see also CREDITS-v2.md)

- Photos: Pexels (Pexels License, free to use) — Taha Samet Arslan (friends eating, hook), Kampus Production (paying bill, problem), Monstera Production (friends toasting, close).
- B-roll: Pexels Videos (free to use) — RDNE Stock project (happy people at a park), Pavel Danilyuk (stacked hands), RDNE Stock project (woman laughing).
- **Pixabay Videos was requested but pixabay.com is blocked by policy in this environment** (`browser.open` failed); Pexels Videos was used instead under the same free-to-use terms. Flagged to the user.
- Stock people are not BarTab users and do not endorse it; the video is a narrated walkthrough of real live realm state (tab #2 "Bukber"), not a screen recording.

## Build details

- Scripts in `/tmp/bartab-v2/` (`build_slides.py`, `make_music.py`, `assemble.py`) — /tmp is ephemeral; only the final mp4 in this repo dir is durable.
- Slides: PIL, 1382x778 rendered (zoompan-safe), dark navy #0e1626, gold #f2b544, green #3ecf8e, DejaVu Sans Bold.
- Final encode: libx264 crf 30, preset medium, faststart. (First pass crf 23 = 9.7 MB; crf 27 = 6.8 MB; crf 30 = 5.3 MB, visually verified — b-roll and text slides still crisp.)

## Verification done

- ffprobe: 92.33 s, 1280x720, H.264 video + AAC stereo audio present.
- Frames visually inspected at ~2 s (hook), ~16 s (b-roll), ~35 s (bill), ~50 s (bar filling 264,865), ~55 s (Bob+Carol PAID ✓, 699,873), ~63 s (settle draining 508,188), ~71 s (laugh b-roll), ~74 s (proof card), ~85 s (close). All correct and legible.
