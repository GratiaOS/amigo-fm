# YOMAMA 🐯

![YOMAMA, East Coast and West Coast, with Amigo FM](cover.jpg)

A mixtape for Amigo FM. Two sides and a bonus: 12 tracks, 41:48 as YouTube counts it. The cover shows the first 11 (about 38 minutes).

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

**Side A: East Coast & Bridges**

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | God Bless The Dead | 2Pac | 4:23 |
| 2 | Sound The Horns | Wu-Tang Clan | 3:16 |
| 3 | Warning (2005 Remaster) | The Notorious B.I.G. | 3:41 |
| 4 | Double Down | The Sound Defects - Topic | 1:21 |
| 5 | Just Another Day | The Game | 2:22 |
| 6 | El Puente | Release - Topic | 2:28 |

**Side B: Air Raid & West Coast Cruise**

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 7 | Rollin' (Air Raid Vehicle) | limpbizkit | 3:34 |
| 8 | Fire Ina Hole (Album Version (Explicit)) | Method Man | 4:22 |
| 9 | Hit 'Em High | BREALTV | 4:18 |
| 10 | All Day Everyday (feat. Young Prodeje) | The Official South Central Cartel | 4:02 |
| 11 | West Coast Gangstas (feat. Evilside G'z) | The Official South Central Cartel | 4:31 |

**Side C: the bonus tiger cut** (the stamp on the cover, *SIDE C // BONUS TIGER CUT*; this track is not printed on it)

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 12 | Shadowboxin' | GZA | 3:30 |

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
