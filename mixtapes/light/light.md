# LIGHT 🌬️

![LIGHT, a mixtape by ES](cover.jpg)

A mixtape by ES. Single side, 9 tracks, 55:38 as YouTube counts it.

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | Miniyamba | Orsso (fka Yeahman) | 4:11 |
| 2 | Agradezco | Xuqutopi | 7:18 |
| 3 | Cuatro Vientos (Rey & Kjavik Remix) | Danit | 6:53 |
| 4 | Naturaleza | Danit | 7:57 |
| 5 | Mama | Sam Garrett | 7:38 |
| 6 | La Dolores - Spain is pain | LaDolores | 2:12 |
| 7 | The World (Is Going Up In Flames), SXSW 2016 | Charles Bradley (NPR Music Front Row) | 3:21 |
| 8 | Trouble, Heartaches & Sadness | Ann Peebles | 2:42 |
| 9 | More Life More Blessings (Live) | Sam Garrett | 8:26 |

## Make the tape again

The playlist: <https://youtube.com/playlist?list=PLbBuNBZIluuA>

```bash
amigo-fm make "https://youtube.com/playlist?list=PLbBuNBZIluuA" --mix -n LIGHT
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `LIGHT.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata), about 64 MB. `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/LIGHT.mp3`.

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
