# amigo-fm 📻

![Heartware: states first, silence allowed](docs/heartware-badge.svg)

A single-tape radio protocol.

1 Worker. 1 R2 bucket. 2 routes. 24h TTL.

> The garden doesn't remember what you played.
> It only lets you hear what's playing.

## Band

One URL is the band: `https://amigo-fm.<you>.workers.dev/tape`

| Request                             | Who      | Answer                                      |
| ----------------------------------- | -------- | ------------------------------------------- |
| `PUT /tape` + `X-Tape-Key: <secret>` | emitter  | `204`. The tape is flowing.                 |
| `GET /tape`                         | anyone   | `200` / `206` audio stream, or `404`.       |

- A new `PUT` replaces the tape. There is only ever one.
- 24 hours after the `PUT`, `GET` answers `404`. The bytes go with the lifecycle rule below (the Worker also deletes them on the first request after).
- `GET` honours `Range`, so `<audio>` can seek. `HEAD` works too.
- `PUT` needs `Content-Type: audio/*` and a `Content-Length` (max 100 MB).
- Wrong or missing key: `401`. Not audio: `415`. Too big: `413`.
- CORS is open for reading. Nothing is cached, and the answer carries the tape's type and size and no hash of it (no `ETag`).

## Receptor

Zero infra. One tag:

```html
<audio src="https://amigo-fm.<you>.workers.dev/tape" controls></audio>
```

When the band is silent (`404`), the receptor does not show an error.
It breathes: a 528 Hz sine, swelling at 8 breaths per minute, peak gain 0.03.

```html
<audio id="tape" src="https://amigo-fm.<you>.workers.dev/tape" controls></audio>
<script>
  const tape = document.getElementById('tape');
  let silent = false;
  let breath;

  tape.addEventListener('error', () => { silent = true; });

  // Browsers only allow sound after a gesture.
  addEventListener('pointerdown', () => {
    if (!silent || breath) return;
    breath = new AudioContext();
    const sine = new OscillatorNode(breath, { frequency: 528 });
    const gain = new GainNode(breath, { gain: 0.015 });
    const lfo = new OscillatorNode(breath, { frequency: 8 / 60 });
    const depth = new GainNode(breath, { gain: 0.015 });
    lfo.connect(depth).connect(gain.gain);
    sine.connect(gain).connect(breath.destination);
    sine.start();
    lfo.start();
  });
</script>
```

## Emitter

Deploy (3 minutes, free tier):

```bash
git clone https://github.com/GratiaOS/amigo-fm && cd amigo-fm
wrangler r2 bucket create tapes
wrangler secret put TAPE_KEY
wrangler r2 bucket lifecycle add tapes expire-tapes --expire-days 1
wrangler deploy
```

The Worker stops serving a tape after 24 hours; the lifecycle rule makes R2 delete its bytes by itself (rules count in days, so it is gone in the day that follows).

Put a tape:

```bash
curl -X PUT https://amigo-fm.<you>.workers.dev/tape \
  -H "X-Tape-Key: <secret>" \
  -H "Content-Type: audio/mpeg" \
  --data-binary @tape.mp3
```

`204`. It's flowing. 24h. Gone.

### The terminal

A cassette player for the band: **PLAY · REC · TUNE**. `bin/amigo-fm.mjs`, no dependencies, Node 20+. English, Spanish and Romanian: it follows your
system language, or `--lang en|es|ro` / `AMIGO_FM_LANG`. A link needs `yt-dlp` and `ffmpeg` (`brew install yt-dlp ffmpeg`).

```bash
npm link                          # once, from the clone: gives you `amigo-fm`

amigo-fm tune                     # your band URL and operator key. Typed once, kept only on this machine (0600)
amigo-fm rec "https://youtu.be/…" # a YouTube / YT Music link, or a file: amigo-fm rec song.mp3
amigo-fm play                     # listen to the band
amigo-fm                          # the main screen: is there a tape on the band?
```

Put a link in quotes: the shell reads `?` and `&` itself, and the link never reaches `amigo-fm` otherwise.
A link to one video inside a playlist leaves just that video; `--mix` is for the whole playlist.

`rec` finds the best audio there is, levels the volume (every song to -16 LUFS, so it doesn't jump from one to the next; `--raw` keeps it as it came) and encodes it once into a 160k mp3 with no metadata (nothing is made into mp3 before that), checks it, and puts it on air; from a link it never leaves files behind. A file can be mp3,
wav, flac, ogg, m4a or aac; the band is told what it really is, from its first bytes and not from its name. If a tape is already on the band, `rec`
asks before replacing it (default: No; `--yes` skips the question). The band takes up to 100 MB.

`play` joins the tape the way the receiver at [amigo.sh/fm](https://amigo.sh/fm) does: the tape plays round and round counted from the clock
(position = the time of day modulo the tape's length), so you hear the second everyone else hears, as close as your clock and your player's start
allow. The band tells nothing about when the tape was put: no start time, no header.

Playlists (`make --mix`) and cutting a long file (`split`) are the workshop: `amigo-fm help --advanced`, or `amigo-fm help --all` for the whole map. `split` sizes the parts from the file's own bitrate,
checks every part, and only then removes the original. The parts are separate tapes: the band holds one at a time and plays no queue.

Nothing here adds to the server: no account, no history, no analytics. The URL and the key never leave the machine except in the one request that
puts the tape on air. When a download stops working, YouTube changed something: `brew upgrade yt-dlp`. If YouTube asks to confirm you're not a bot,
try again in a while, or set `AMIGO_FM_COOKIES=chrome` (or `safari`, `firefox`) to let yt-dlp use your browser's session; nothing is read unless you set it.

## Rules

- No accounts. No dashboard. No catalog.
- No "now playing". No analytics. No history.
- No takedown interface. The operator is responsible for what they put on the tape.
- One tape. If you want two, deploy two.

## License

MIT, for the software. The artwork and notes in [`mixtapes/`](mixtapes/) are © Gratia, all rights reserved ([mixtapes/LICENSE](mixtapes/LICENSE)). There is no
music in this repository, and the `mixtapes/` recipes only say how to make a tape again.
