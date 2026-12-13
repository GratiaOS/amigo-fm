# QA: leveling the volume

![PUENTE, a mixtape by ES](../../mixtapes/puente/cover.jpg)

`amigo-fm make "<link>" --mix` on the PUENTE playlist (9 tracks), once with `--raw` and once leveled (the default).
The pipeline keeps the source as YouTube gives it (best audio) until the end: leveling happens on the decoded audio and the song is
encoded into mp3 once, 160k stereo 44.1 kHz, no metadata. Loudness measured per track with ffmpeg `ebur128`
(integrated, the first and last few seconds of each track left out).

| track | raw LUFS | leveled LUFS | leveled peak dBFS |
| --- | ---: | ---: | ---: |
| Return Of The Tres | -10.9 | -16.4 | -4.3 |
| Regulate | -11.3 | -16.4 | -3.9 |
| Bongo Bong | -12.2 | -16.3 | -4.0 |
| Breathe | -7.5 | -16.4 | -6.5 |
| Devil Eyes | -11.2 | -16.3 | -4.5 |
| Smoking Weed Alone | -14.1 | -16.4 | -1.6 |
| Make It Bun Dem | -6.0 | -16.3 | -6.4 |
| Stonecutters | -7.9 | -16.3 | -7.2 |
| Om Ganesha | -12.9 | -16.5 | -1.6 |

Spread between the loudest and the quietest track: **8.1 LU raw, 0.2 LU leveled**; the highest leveled peak is -1.6 dBFS.

Also checked: `make <link>` for a single video, leveled (-5.5 dB moved) and `--raw`; a silent track stays silent; a mono source comes out stereo;
the work folder is gone afterwards; the mix is 61 MB at 160k (the band's 100 MB holds about 83 min; `split` cuts longer ones).

**Length.** The files measure 50:43 (3042.8 s), the cover says 50:47: YouTube rounds each track's length to whole seconds (the single track
is 254.64 s where YouTube says 255), and nine roundings add up to four seconds. Leveling does not change the length (raw and leveled are identical).
