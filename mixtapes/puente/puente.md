# PUENTE

![PUENTE, a mixtape by ES](cover.jpg)

A mixtape by ES. Single side, 9 tracks, 50:47 as YouTube counts it (the files measure 50:43; see [the QA note](../../docs/qa/level-the-volume.md)).

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | Return Of The Tres | Delinquent Habits | 4:15 |
| 2 | Regulate | Warren G, Nate Dogg | 4:09 |
| 3 | Bongo Bong | Manu Chao | 2:39 |
| 4 | Breathe | The Prodigy | 5:35 |
| 5 | Devil Eyes | Hippie Sabotage | 2:12 |
| 6 | Smoking Weed Alone | Cartoons & Weed | 4:19 |
| 7 | Make It Bun Dem | Skrillex, Damian "Jr. Gong" Marley | 3:34 |
| 8 | Stonecutters | Dope Lemon | 4:31 |
| 9 | Om Ganesha | Sam Garrett, Mollie Mendoza | 19:33 |

## Make the tape again

The playlist: <https://www.youtube.com/watch?v=x4D3fY6Pb0k&list=PLWS9kdI8zQls>

```bash
amigo-fm make "https://www.youtube.com/watch?v=x4D3fY6Pb0k&list=PLWS9kdI8zQls" --mix -n PUENTE
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `PUENTE.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata), about 61 MB. `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/PUENTE.mp3`.

How the leveling was checked: [docs/qa/level-the-volume.md](../../docs/qa/level-the-volume.md).

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
