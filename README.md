# Torah audio, verse by verse

Short audio clips of the Torah, one per verse, used by the Listen button on [Gematria.Life](https://gematria.life).
All five books are here (Genesis since 2026-11-27, the other four since 2026-11-30).

## What is here

- `chanted/<book>/<chapter>/<verse>.mp3`: the verse chanted with the Ashkenazic Torah trope.
- `spoken/<book>/<chapter>/<verse>.mp3`: the verse read aloud in the Sephardic (modern Israeli) pronunciation.
- `<voice>/<book>/<chapter>/t.json`: for each verse of the chapter, the time in seconds (from the start of
  the clip) at which each word begins. Since 2026-11-30 these times come from a forced alignment of each
  verse's letters to its sound by a speech model (Meta's Omnilingual ASR, 300M CTC), in both voices; for about
  a hundred chanted verses where the model was unsure, PocketTorah's own times are kept. Since 2026-12-01 every chanted clip opens at its
  first word (about a tenth of a second before it), and a long silence at a clip's end is trimmed. A verse that has no clip in a voice is absent from that file
  (chanted Genesis 28:4 is absent: the source recording ends before it).

`gen` is Genesis, `exo` Exodus, `lev` Leviticus, `num` Numbers, `deu` Deuteronomy.

Two things to know. The verses are numbered as on Gematria.Life: Numbers 25 has 18 verses, and what some
editions count as 25:19 is the opening of 26:1. And the Name is matched to its sound as it is read aloud
(Adonai), so the times of the Name and of the word after it follow what is said, not the letters written.
In three chanted readings (Exodus 1:1-17 and 28:31-43, Leviticus 11:1-32) PocketTorah's word count did not
fit the text, so those verses were cut by aligning the whole reading to the text.

## Where the recordings come from

Both recordings were made by others and are shared under a Creative Commons Attribution-ShareAlike licence.
The clips here are cut from them (one clip per verse, converted to mono MP3 with a short fade at each end),
and are shared under the same terms.

1. **Chanted: PocketTorah**, by Russel Neiss and Rabbi Charlie Schwartz, made possible by the Jewish New Media
   Innovation Fund. Source: https://github.com/rneiss/PocketTorah. The audio files and their word timings were
   released under a Creative Commons Attribution-ShareAlike licence. The clips are cut by their word timings.
   Since 2026-12-01 the chanted clips are also cleaned: the low hum and the highest band are filtered out and the
   background noise between the words is turned down (ffmpeg: two high-passes at 120 Hz, a low-pass at 5 kHz,
   `afftdn`). The singing itself is unchanged; the recordings were made by several readers in several rooms.
2. **Spoken: Rabbi Dan Be'eri**, "Tanakh audio recording by Rabbi Dan Be'eri, book by book".
   Source: https://archive.org/details/TanakhAudioRecordingByRabbiDanBeeri-BookByBook.
   Licence: Creative Commons Attribution-ShareAlike 3.0 (https://creativecommons.org/licenses/by-sa/3.0/).
   That recording has no word timings of its own.

## Licence

Everything in this repository is shared under the Creative Commons Attribution-ShareAlike licence
(CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/). You may copy and adapt it, including
commercially, if you credit the two sources above and share what you make under the same licence.
See `LICENSE.md`.
