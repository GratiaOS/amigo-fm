# INSTINCT 🫕

![INSTINCT, For ALL the kids, a mixtape by ES](cover.jpg)

A mixtape by ES, Vol. 4: *For ALL the kids*. Single side, 14 tracks, 53:33 as YouTube counts it.

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

| # | Title | Artist (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | Song For the Earth | Jonna Jinton - Topic | 1:06 |
| 2 | Monkey Business | Nomadic | 3:41 |
| 3 | Sound of Home | Sterling Grove | 4:56 |
| 4 | Hymn To The Soul | laormusic | 5:40 |
| 5 | Sevana - Mango (Official Video) | Sevana | 3:31 |
| 6 | Grand Theft Auto: San Andreas (Official Theme Song) | Michael Hunter - Topic | 1:29 |
| 7 | Stand by Me | 4 The Cause - Topic | 3:47 |
| 8 | Wind Of Change | Scorpions | 5:13 |
| 9 | Metallica - Nothing Else Matters (Official Music Video) | Warner Records Vault | 6:26 |
| 10 | Fleetwood Mac - Everywhere (Official Music Video) [HD] | Fleetwood Mac | 3:43 |
| 11 | Shaman Voices | Enchanted Mirage - Topic | 1:02 |
| 12 | El Bandido | Nicolas Jaar - Topic | 6:38 |
| 13 | Fallin' | Alicia Keys | 3:31 |
| 14 | PWA :: apps with attitude - Midnight Steeple | Gratia | 2:50 |

## Make the tape again

The playlist: <https://www.youtube.com/playlist?list=PLEYm3sXMeun8>

```bash
amigo-fm make "https://www.youtube.com/playlist?list=PLEYm3sXMeun8" --mix -n INSTINCT
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `INSTINCT.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata). `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/INSTINCT.mp3`.

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
