# PULSE ⚡️

![PULSE, a mixtape by ES: Bootleg Selection, Vol. 1](cover.jpg)

A mixtape by ES, *Bootleg Selection*, Vol. 1. Single side, 66:09 as the cover counts it (C90, stereo).

This folder keeps the **recipe** and the cover, not the music. There is no audio in this repository, on purpose: the songs belong to their
artists, and the band forgets a tape after 24 hours. Anyone with the link below can make the tape again.

## On the tape

The cover names four artists: **Kerala Dust**, **Apollo Brown**, **Paax (Tulum)** and **Dolores Cannon**. The per-track list is not
written down yet; the playlist below is the source of truth.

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
