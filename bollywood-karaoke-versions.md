# Bollywood कराओके Player: version history

Each player file shows its version in tiny text at the bottom-left of the screen.

| Version | Date | File | What changed |
|---|---|---|---|
| v0.1 | 2026-11-20 | dream_girl_karaoke_v0.1.html | First player. Used the "Dream Girl" poster as the background, with lyrics scrolling on the right. |
| v0.2 | 2026-11-20 | (replaced by v1.0) | Generic animated Bollywood background (mandalas, stage lights, petals). Lyrics fill the screen. Background fade slider. Heading reads बॉलीवुड कराओके / Bollywood Karaoke Night. |
| v1.0 | 2026-11-20 | bollywood_karaoke.html | 9 party themes: Classic, Diwali, Holi, Retro 70s, Sangeet, Monsoon, Neon Club, Garba, New Year. Press T to switch themes. 🖼 loads a custom background image. Editable headings and tagline. Still PNG of each theme. |
| v1.1 | 2026-11-20 | bollywood_karaoke_v1.1.html | Same as v1.0, plus the tiny version label on screen. |
| v1.2 | 2026-11-20 | bollywood_karaoke_v1.2.html | Cue lines: a line starting with a music or party icon (🎵 ♪ ♫ 🎶 🎸 🥁 🎻 🎺 🎹 🎷 🪘 💃 🕺 ✨ 👏 🌟 ⭐ 🎬) shows as a bouncing gold cue, followed by a 3-2-1 countdown before the next lyric. Singer icons (👨 👩 👫) stay in color on the highlighted line. Lines starting with # are notes and stay hidden. |
| v1.3 | 2026-11-28 | bollywood_karaoke_v1.3.html | Play mode: while the track plays, only Play/Pause, ⟲ 5s, the seek bar, the time and Full screen are shown. Load track, Lyrics, Tap-sync, Theme, Image, ✕ and Background fade return when you pause. The control bar fades out after 3 seconds without mouse movement and comes back when you move the mouse or press a key. The T key doesn't switch themes while playing. **Current single-lyrics version.** |
| v2.0 | 2026-11-20 | bollywood_karaoke_dual_v2.0.html | Two lyric areas: English at top left, Hindi at bottom right. Lines pair up by position. Timings from one language carry over to the other. Tap-sync times both at once. Saves two .lrc files. All v1.x themes included. |
| v2.1 | 2026-11-20 | bollywood_karaoke_dual_v2.1.html | Same cue-line, singer-icon and # note changes as v1.2. |
| v2.2 | 2026-11-28 | bollywood_karaoke_dual_v2.2.html | Same play-mode controls as v1.3. **Current dual-lyrics version.** |

## Sample templates
- sample-5min-english.lrc and sample-5min-hindi.lrc: a 5:00 song layout with matching times and 46 lines each, including placeholder lines and cues.
- Song structure: intro music, mukhda (chorus) with a repeat, three antaras (verses) separated by music and dance breaks, grand-finale mukhda, hum-along, outro, and a "Thank you" card at the end.

## Conventions
- Spell karaoke in Hindi as **कराओके**.
- Version numbers: change the first number for a new layout or mode (v2 = dual), the second for changes within it (v1.1, v1.2).
- Every change increases the version number and updates the label at the bottom-left of the screen.
