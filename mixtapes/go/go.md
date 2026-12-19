# 🟢 GO

![GO, a mixtape: the whole forest looking at the sunrise](cover.jpg)

A mixtape. Single side, 17 tracks, 56:43 as YouTube counts it.

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | Favelas | DEGIHEUGI | 3:43 |
| 2 | JIM - People in love | JIM BEATMAKER | 2:20 |
| 3 | Sweat | BadBoysOfReggae | 3:04 |
| 4 | Bam Bam | Sister Nancy - Topic | 3:17 |
| 5 | Ante Up Remix | M.O.P. - Topic | 4:08 |
| 6 | La Primavera | Manu Chao | 1:53 |
| 7 | No Good (Start the Dance) | Global Deejays | 2:03 |
| 8 | Madan | SOLTO (FR) | 2:32 |
| 9 | Makeba (Ian Asher Remix) | JAIN | 2:06 |
| 10 | I Feel Love | Mr. Belt & Wezol | 2:41 |
| 11 | To The Moon And Back (Edit) | Boris Brejcha | 3:57 |
| 12 | Take It Smart | Boris Brejcha | 7:18 |
| 13 | Smalltown Boy | ONEIL | 2:46 |
| 14 | Keep Movin | DJZR - Topic | 4:10 |
| 15 | Baianá | Bakermat | 3:01 |
| 16 | Sambei | Release - Topic | 3:22 |
| 17 | After Laughter | ARGATU’ | 4:22 |

## Make the tape again

The playlist: <https://www.youtube.com/playlist?list=PLNRrz9KHo4EU>

```bash
amigo-fm make "https://www.youtube.com/playlist?list=PLNRrz9KHo4EU" --mix -n GO
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `GO.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata). `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/GO.mp3`.

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
