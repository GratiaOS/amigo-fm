# GNOME DUB 🍄

![GNOME DUB mixtape, a gnome dub journey: a gnome in a hammock under a lantern, with the radio ON AIR](cover.jpg)

A mixtape for Amigo FM, *a gnome dub journey*. Two sides, 10 instrumentals, 39:23 as YouTube counts it.

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## Tracklist

**Side A**

| # | Title | Uploader (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 1 | Public Enemy - He Got Game (Instrumental) | dopewhiterapper_v2.0 | 5:00 |
| 2 | Nas - Hate Me Now (Instrumental) | Instru-MENTAL | 4:47 |
| 3 | Jay-Z - U Don't Know (Original Instrumental) | El Baúl Musical De Yair V. | 3:19 |
| 4 | Scary Movies (Instrumental) | Bad Meets Evil - Topic | 3:48 |
| 5 | Money, Power & Respect (Instrumental) | The LOX | 5:15 |

**Side B**

| # | Title | Uploader (as YouTube lists it) | Length |
| ---: | --- | --- | ---: |
| 6 | Jump Around (Instrumental) | HouseOfPainTV | 3:38 |
| 7 | 50 Cent - Back Down (Instrumental) [HQ] | BestBeatsVEVO | 3:41 |
| 8 | 50 Cent What Up Gangsta Instrumental | DUNCAN MAFIA (tdi DUNCAN FAN) | 3:27 |
| 9 | 50 Cent - Straight To The Bank (Instrumental) | Instru-MENTAL | 3:13 |
| 10 | Thug Life - Stay True Instrumental | Audio Isolation | 3:15 |

The cover prints the last track as 3:47; the playlist has it at 3:15.

## Make the tape again

The playlist: <https://www.youtube.com/playlist?list=PLRNNIdEWSKTo>

```bash
amigo-fm make "https://www.youtube.com/playlist?list=PLRNNIdEWSKTo" --mix -n GNOME-DUB
```

It needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`), and leaves `GNOME-DUB.mp3` in `~/Downloads`. The tape is made like every
tape here: the best audio YouTube has, leveled to -16 LUFS so no song jumps out, encoded to mp3 once (160k, stereo, 44.1 kHz, no
metadata). `--raw` keeps the volume as it came. To put it on the band: `amigo-fm rec ~/Downloads/GNOME-DUB.mp3`.

## Rights

The cover and these notes are © Gratia, all rights reserved ([mixtapes/LICENSE](../LICENSE)). The music is not ours: it belongs to its
artists and labels, and nothing here gives rights to it.
