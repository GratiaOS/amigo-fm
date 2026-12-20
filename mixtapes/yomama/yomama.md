# YOMAMA 🐯

![YOMAMA, East Coast and West Coast, with Amigo FM](cover.jpg)

A mixtape for Amigo FM. Two sides, 11 tracks, about 38 minutes (the cover says 38:00; the tracklist below adds up to 38:19).

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

**Side A: East Coast & Bridges** (17:31)

| # | Title | Artist | Length |
| ---: | --- | --- | ---: |
| 1 | God Bless The Dead | 2Pac | 4:23 |
| 2 | Sound The Horns | Wu-Tang | 3:16 |
| 3 | Warning | Notorious B.I.G. | 3:41 |
| 4 | Double Down | The Sound Defects | 1:21 |
| 5 | Just Another Day | The Game | 2:22 |
| 6 | El Puente | Eric Vasquez | 2:28 |

**Side B: Air Raid & West Coast Cruise** (20:48)

| # | Title | Artist | Length |
| ---: | --- | --- | ---: |
| 7 | Rollin' (Air Raid Vehicle) | Limp Bizkit | ~3:35 |
| 8 | Fire Ina Hole | Method Man & Redman | 4:22 |
| 9 | Hit 'Em High | B-Real | 4:18 |
| 10 | All Day Everyday | South Central Cartel | 4:02 |
| 11 | West Coast Gangstas | South Central Cartel | 4:31 |

The cover also carries a small stamp, *SIDE C // BONUS TIGER CUT*: the edit with the embers and the amber sunset is the surprise.

## Make the tape again

The playlist: <https://www.youtube.com/playlist?list=PLexD_YHgrAnQ>

```bash
amigo-fm make "https://www.youtube.com/playlist?list=PLexD_YHgrAnQ" --mix -n YOMAMA
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `YOMAMA.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata). `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/YOMAMA.mp3`.

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
