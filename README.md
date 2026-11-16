# Fearless Coherence

A music site that is a room, not a page.

Every visit, and every shift, the room assembles itself anew: it calls one of
five zones, lays down a background from that zone, places a song or video
somewhere in the space, and lets fragments of text drift into whatever space
is left. Nothing is pinned. Nothing repeats on purpose. The one fixed place is
**Sanctuary**, which holds a grounding mantra and waits behind its button.

The music is from the Cryptic Syndicate. The words come from the Syndicate's
writings and the frameworks around them (OPTE, the Inversion Field Notes,
Relational Linguistics, the Dripfesto, and more).

---

## The shape of it

There are only two files that make the room:

| File | What it holds |
|---|---|
| `index.html` | The whole room: layout, look, the engines, the player, Sanctuary. |
| `corpus.js` | The text body: 2,233 passages the words are cut from. |

Everything heavy (songs, videos, backgrounds) lives outside the repo, in a
Cloudflare R2 bucket, and the room reaches for it by address. One line in
`index.html` says where:

```js
const MEDIA_BASE = 'https://pub-45b15e8b59ce401d9afcf278b7b0285e.r2.dev/';
```

Inside that bucket: `audio/`, `video/`, `bg/`. If the media ever moves house,
that line is the only thing that changes.

---

## The engines

Each room is composed by a small chain of engines, each doing one job and
handing what it made to the next. `ROOM_SOURCE_MAP.md` says where each one
lives in the code.

1. **Paradox Zone Navigator** (`callZone`): calls the zone: water 🜄, air 🜁,
   fire 🜂, earth ♁ or meta 🜃. It remembers the last two, so the same zone
   doesn't keep returning. The zone tints everything that follows.
2. **Visualized Manifestation Placer** (`placeBackground`): chooses a
   background from that zone and fades it in, dimmed so words can sit on it.
   Original backgrounds wander between zones each visit; the generated ones
   (`Gen-<zone>-<n>.jpg`) always stay home in their own zone.
3. **Tonal Trinity Tradition** (`tonalTrinityTradition`): places the song or
   video, shaped to its real proportions (tall videos get tall frames), nudged
   clear of the buttons, then measures the open space left around it.
4. **Text Fragment Actuator** (`actuateFragments`): cuts words from the corpus
   using five operations:
   - **shard**: 3–9 words cut loose from anywhere in a sentence, left open (most common)
   - **select**: a passage lifted whole
   - **recombine**: two distant pieces set one above the other, unsmoothed
   - **mutate**: one small change (a clause dropped, a phrase flipped, a word swapped)
   - **generate**: reserved for a future agent pass; for now it falls back to select
5. **Coherence Clearance Crystallizer**: decides where each fragment lives,
   keeping them apart from each other and away from the controls.
6. **Morphological Artifact Assigner** (`targetTactile`) and **text shaping**
   (`shapeRoomText`): dress the words: font, size, colour, alignment, tilt,
   and the room's text mode:
   - **scatter**: 3–5 presences in the open space
   - **whisper**: one fragment, large and quiet
   - **stanza**: broken at its pauses into short lines
   - **cascade**: stepping down the room phrase by phrase
   - **echo**: repeating behind itself, fainter, like reverb

   Now and then a short line runs vertically down a margin, or arrives word by
   word after the song begins. Words that can't fit their space legibly sit
   that room out rather than spill.

The weights for all of this are near the engines in `index.html`
(`OPERATION_WEIGHTS`, `ROOM_MODE_WEIGHTS`) and are meant to be turned like dials.

---

## The look

- Dark glass, zone-coloured corner marks, film grain, a soft vignette, and a
  slow drift on the background (still for anyone whose device asks for reduced
  motion).
- Fonts: Cormorant Garamond, JetBrains Mono, Space Grotesk.
- Songs play in a custom **transmission** card with a live waveform drawn from
  the music itself (after the visitor's first touch, as browsers require).
- Phones get full-width text bands and smaller controls.

---

## Adding things

**A song.** Upload it to the bucket, then add its filename to `audioTracks` in
`index.html`:

```bash
npx wrangler r2 object put fearless-coherence-media/audio/Song-Name.mp3 --file "Song Name.mp3" --content-type audio/mpeg --remote
```

**A background.** Upload to `bg/` (JPEG, about 2560px wide is plenty) and add
it to `bgFiles`, or name it `Gen-<zone>-<n>.jpg` and raise that zone's count in
`zoneBgCounts` to tie it to a zone.

**A video.** Compress to web size first (they arrive huge), upload to `video/`,
then add it to `videoCatalog` with its title and real width and height, so the
room can frame it properly. Working names for the newest batch are in
`video-names.md`.

**Words.** Add passages to `corpus.js`. Long or short is fine; the engines do
the cutting.

---

## Seeing it locally

Any static server works from the repo folder:

```bash
npx http-server -p 8080 -c-1
```

Then open http://localhost:8080.

---

## Publishing

The room is two files. Publish **only** `index.html` and `corpus.js`, never the
whole folder: the repo also holds working notes and personal documents that
are not for the public.

The safe way is to copy those two files into an empty folder and deploy from
there:

```bash
npx wrangler deploy --assets . --name <worker-name> --compatibility-date 2026-10-01
```

If deploying straight from this repo (for example through Cloudflare's GitHub
connection, which reads `wrangler.jsonc`), make sure `.assetsignore` lists every
file that is not part of the room before the site is made public.

---

## Folder map

| Path | What it is |
|---|---|
| `index.html`, `corpus.js` | The room itself |
| `ORIENTATION.md`, `ROOM_SOURCE_MAP.md`, `BuildTech.md` | How the room is meant to think, and where each engine lives in the code |
| `Paradox Zone Navigator.md`, `Visualized Manifestation Placer.md`, `Tonal Trinity Tradition.md`, `The Threshold of Understanding.md` | The original design writings behind the engines |
| `corpus-*.txt`, `*.pdf` | Source material the first corpus was drawn from |
| `compost-session-01.md` | Notes carried between working sessions |
| `video-names.md` | Working names for the newest videos |
| `media/` (not in git) | Local staging copies of everything in the bucket |
