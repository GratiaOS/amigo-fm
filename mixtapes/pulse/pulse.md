# PULSE ⚡️

![PULSE, a mixtape by ES: Bootleg Selection, Vol. 1](cover.jpg)

A mixtape by ES, *Bootleg Selection*, Vol. 1. Single side, 11 videos in the playlist, 66:09 on the cover (C90, stereo).

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | Pulse VI | Kerala Dust | 5:28 |
| 2 | Soul unlimited | Eddy Mugre | 3:20 |
| 3 | Broken Language (Instrumental) | Smoothe Da Hustler - Topic | 3:54 |
| 4 | Butter | Apollo Brown - Topic | 3:24 |
| 5 | Eternal Now | Night Caravan | 2:50 |
| 6 | (FREE) PAPER CHASE - 90s Old School Boom Bap type beat | Fat Cat Beats | 2:58 |
| 7 | "VERSO VANO" Boom Bap Blues Type SWING Beat | Harold Beats | 2:50 |
| 8 | Prendela // Reggae Boom Bap Beat | Chivo Producciones | 2:03 |
| 9 | Cuidate De La Envidia | Under Vato | 2:20 |
| 10 | Epico (Extended Mix) | PAAX (Tulum) - Topic | 10:44 |

These ten add up to 39:51. The eleventh video is **Dolores Cannon, talking about time**, about 26 minutes (the 26:18 that are missing from the
cover's 66:09). It has since expired on YouTube: the playlist hides it ("1 unavailable video is hidden"), so the tape made today is the
ten tracks above, about 40 minutes, not 66. The video's exact title was not kept, so it is not written here.

## Make the tape again

The playlist: <https://www.youtube.com/playlist?list=PLXslSy8ueeTk>

```bash
amigo-fm make "https://www.youtube.com/playlist?list=PLXslSy8ueeTk" --mix -n PULSE
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `PULSE.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata). `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/PULSE.mp3`.

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
