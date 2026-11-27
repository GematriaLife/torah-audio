# Torah audio, verse by verse

Short audio clips of the Torah, one per verse, used by the Listen button on [Gematria.Life](https://gematria.life).
Genesis is here now; the other books follow.

## What is here

- `chanted/<book>/<chapter>/<verse>.mp3`: the verse chanted with the Ashkenazic Torah trope.
- `spoken/<book>/<chapter>/<verse>.mp3`: the verse read aloud in the Sephardic (modern Israeli) pronunciation.
- `<voice>/<book>/<chapter>/t.json`: for each verse of the chapter, the time in seconds (from the start of
  the clip) at which each word begins. A verse that has no clip in a voice is absent from that file
  (chanted Genesis 28:4 is absent: the source recording ends before it).

`gen` is Genesis.

## Where the recordings come from

Both recordings were made by others and are shared under a Creative Commons Attribution-ShareAlike licence.
The clips here are cut from them (one clip per verse, converted to mono MP3 with a short fade at each end),
and are shared under the same terms.

1. **Chanted: PocketTorah**, by Russel Neiss and Rabbi Charlie Schwartz, made possible by the Jewish New Media
   Innovation Fund. Source: https://github.com/rneiss/PocketTorah. The audio files and their word timings were
   released under a Creative Commons Attribution-ShareAlike licence. The chanted word times here are theirs.
2. **Spoken: Rabbi Dan Be'eri**, "Tanakh audio recording by Rabbi Dan Be'eri, book by book".
   Source: https://archive.org/details/TanakhAudioRecordingByRabbiDanBeeri-BookByBook.
   Licence: Creative Commons Attribution-ShareAlike 3.0 (https://creativecommons.org/licenses/by-sa/3.0/).
   That recording has no word timings; the spoken word times here are estimates made from each word's length.

## Licence

Everything in this repository is shared under the Creative Commons Attribution-ShareAlike licence
(CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/). You may copy and adapt it, including
commercially, if you credit the two sources above and share what you make under the same licence.
See `LICENSE.md`.
