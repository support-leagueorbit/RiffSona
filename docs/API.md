# Riffsona local API (v1.3)

Studio singing additions (25 November 2026): `GET /api/studio` includes
`singing: {provider: "ace-step", styles: {<style-id>: <boolean>}}`.
`POST /api/studio/singing` accepts `{style, enabled}` and persists that style's
preference. Singing is off by default; Fresh playback and new queued jobs honor
it. Existing queued jobs capture their preference when created. Songs carry
`singing_requested`, `vocal_provider`, `vocal_plan` and original `lyrics`.
Song acceptance requires vocals `present`; instrumental acceptance requires
`absent`. `GET /api/studio/voice-studio` checks localhost:3900 health and
reports `singing_available: false` for the current speech-only integration.
See [Riffsona singing](RIFFSONA-SINGING.md).

Development addition: Play/style JSON accepts optional `texture: "clean" |
"character"`. Empty/omitted means clean production, bypassing added tape/wow
and sampler bit reduction; Character enables those effects. Status exposes
`texture`, and style/session/export metadata preserve it. Invalid values return
400. Musical/tempo/instrument controls apply to the procedural source.
The integrated development build also supports Studio recordings on the same
native output and `/stream.wav` path. See [Studio player setup](STUDIO-PLAYER-20261124.md).

Studio development additions (same authentication and Origin rules as other APIs):

| Method and path | Body | Result |
| --- | --- | --- |
| `GET /api/studio` | | Availability, candidates with saved listening verdicts, production profiles, generation job, managed storage usage/limit |
| `POST /api/studio/warm` | `{}` | Starts asynchronous local model preparation using the shared generator. Returns radio status. `radio.worker` reports starting/loading_runtime/loading_model/ready/generating/idle, PID and model startup seconds. Stop unloads the worker; idle expiry is 180 seconds. |
| `POST /api/studio/play` | `{genre?: "all"}` or `{key, audition?: true, genre?}` | Main-player status; automatic selection uses accepted tracks only. Audition plays one technically passing candidate and stops. `key` is the returned library identity, not a musical key. |
| `POST /api/studio/generate` | `{profile, seconds: 60, 90, 180, or 240}` | One supervised local job; 409 if busy or arguments invalid. Completion requires a listening review before automatic playback. |
| `POST /api/studio/cancel` | `{}` | Current job state; requests termination of the model worker |
| `GET /api/studio/log` | | `{log}` containing up to 8000 bytes of the current/last generation log |
| `POST /api/studio/review` | `{key, ratings: {musicality,instruments,mix,style,variation}, vocals, notes}` | `{saved:true}`; ratings are integers 0–5; vocals is `unreviewed`, `absent` or `present`. All scores must be 4–5 and vocals absent for acceptance, plus passing technical checks and matching file hashes. |

Complete local-workflow additions (see [current guide](STUDIO-COMPLETE-20261124.md)):

| Method and path | Body | Result |
| --- | --- | --- |
| `POST /api/studio/queue` | `{profile, seconds:60, 90, 180, or 240, count:1..3}` | `{jobs}`; at most eight active/waiting requests, one model worker |
| `GET /api/studio/playing-lyrics` | — | `{track, lyrics, source, duration_s, cues}`. Each aligned cue has a zero-based `line` and `start_s` / `end_s` playback times. Older or unaligned recordings have no cues. |
| `POST /api/studio/track/delete` | `{key}` | Deletes an individual generated or kept track owned by this workspace. Stop that track first if it is playing. |
| `POST /api/studio/queue/pause` | `{paused:true or false}` | Queue snapshot; pausing leaves current generation running |
| `POST /api/studio/queue/cancel` | `{id}` | Cancels a waiting/active request, then returns queue snapshot |
| `POST /api/studio/track` | `{key,title,favorite,archived}` | Saves organization separately from the listening verdict. Archives invalidate automatic playback. |
| `POST /api/studio/playlists` | `{id?,name,tracks:[key or sha256]}` or `{id,delete:true}` | Creates/replaces/deletes a playlist; maximum 32 playlists with 250 unique recordings each. Deletion keeps music. |
| `GET /api/studio/track.wav?key=...` | | Exact verified master, without starting playback |
| `POST /api/studio/release-raw` | `{key}` | `{released_bytes}`; explicitly deletes only a verified managed raw copy while retaining the master/review. Refuses older comparison folders and active generation. |
| `POST /api/studio/setup` | `{python,model_home}` | Saves existing local runtime paths, returns static setup status |
| `POST /api/studio/setup/check` | `{}` | GPU/runtime readiness report; no model-weight loading/download. Returns 409 during active generation. |

`GET /api/studio` also returns `queue`, `playlists`, `setup`; track records add
`title`, `favorite`, `archived`, `raw_available`. Playback `genre` accepts
`all`, an available Studio family, `favorites` or `playlist:ID`. All automatic
selections still enforce the listening/technical/hash gates. Empty selections
return 409 before replacing the active source. Queued work persists paused after
restart; direct legacy generation cannot jump ahead of waiting jobs.

The restored classic UI also uses `genre: "mix:techno,rnb,rap"` for its Studio
randomizer. This selects accepted, unarchived tracks from those families and
keeps the normal hash/acceptance/repeat checks. It does not invoke the procedural
shuffle endpoints.

Fresh playback additions: `POST /api/studio/play {"genre":"fresh:lofi@mellow"}`
generates a new 90-second instrumental and continues generating successors.
Omit `@mood` for varied directions; `fresh:mix:jazz@bossa,dnb@liquid` selects
among the specified families/moods. These paths validate profiles, pause batch
dispatch and use the bounded temporary cache. They never claim listener approval.
`POST /api/studio/keep-fresh {}` saves the playing fresh master/provenance as a
pending library entry. Status adds `studio_fresh` and `background_preparing`.
`GET /api/studio` returns the full `styles` catalog and `radio` generation state.
Stop cancels fresh generation. Resume of batch dispatch is rejected while fresh
music is actively playing. See [Fresh music](FRESH-MUSIC-20261124.md).

Status adds `source: "procedural" | "studio"`, `studio_track`, `studio_filter`
and `studio_audition`. `POST /api/next` advances within the active source.
Studio WAV export works; stem/MIDI exports return 409 and part editing is rejected.
Studio BPM/key remain unknown rather than presenting the generation brief as a
measurement. A selection with no different accepted successor ends without
switching to procedural music. Revoking a verdict through the main app cancels
queued playback and fades out that track if it was playing automatically.

v1.2 is backwards compatible with v1.0 and v1.1: everything added is optional. There is no WebSocket endpoint (`/ws/control` is not provided); use the HTTP API above and `GET /api/events` (SSE) for updates.

AI Music listens on `127.0.0.1` only. The default port is 8770; if it is busy the next free port is used, and the real port is written to `%APPDATA%\ai-music\port` (macOS/Linux: the user config folder, `ai-music/port`).

## Authentication and safety

- **Host allowlist:** requests must use `127.0.0.1:<port>`, `localhost:<port>` or `[::1]:<port>` as the Host (blocks DNS rebinding).
- **Token:** `%APPDATA%\ai-music\api-token`. Send `Authorization: Bearer <token>`. Reads and writes both need it, except `/stream.wav` and `/player` (loopback only, no headers, so OBS can use them).
- **Identity proof:** `POST /api/hello {"nonce": "..."}` returns `{"proof": hex(HMAC-SHA256(token, "ai-music:" + nonce)), "version": "..."}`. Check the proof before sending the token, so a program squatting on the port cannot collect it.
- **Writes and Origin:** a write (anything but GET/HEAD) that carries an `Origin` header must be same-origin, with the bearer token or with the cookie. Programs that send no `Origin` (OBS Companion) are unaffected; cookie writes must send a same-origin `Origin`.
- **Browser sign-in:** `POST /api/signin-code` (Bearer only) returns a single-use code valid for 60 seconds. Open `/?code=...` or `/embed?code=...`; the server sets the `aimusic_session` cookie (HttpOnly, SameSite=Strict) and redirects without the code. Browser writes with the cookie must be same-origin.
- **Framing:** only `/embed` may be framed, by `http://127.0.0.1:*` and `http://localhost:*`. Every other page sends `frame-ancestors 'none'`. `/embed?theme=dark|light` sets the theme; the page posts `{type: "ai-music:height", px}` to its parent's exact origin.
- Request bodies are limited to 512 KB (413 beyond that).
- Errors are `400/404/409/413` with `{"error": "plain-English message"}`.

## Endpoints

| Method and path | Body | Result |
|---|---|---|
| `GET /api/status` | | status object (below) |
| `GET /api/genres` | | `[{id,name,moods[],bpm_lo,bpm_hi}]` |
| `GET /api/instruments` | | `[{id,name,role,available,note,style_names?,style_notes?}]`; `role` is drums, bass, chords, lead, pad or fx. Notes describe recordings or modeled fallbacks; style maps override the generic description. |
| `GET /api/styles` | | `[{id,name,builtin,genre,mood,bpm,energy,parts[]}]` |
| `POST /api/styles` | `{name, from?, genre?, mood?, bpm?, energy?, parts?, ...effects}` | `{id, style}`. With no genre or parts it saves the current sound. |
| `PUT /api/styles/{id}` | any of the fields above | the style. Built-in styles return 409. |
| `DELETE /api/styles/{id}` | | `{ok:true}`. Built-in styles return 409. |
| `POST /api/play` | `{style}` or `{genre, mood?, bpm?, energy?, seed?, parts?, ...effects}` (see Effects) | status. Crossfades at the next bar when something is already playing. |
| `POST /api/next` | | status; new tune in the same style |
| `POST /api/stop` | | status |
| `POST /api/parts` | `{instrument, on?, level_db?, remove?, automation?}` (see Automation) | status. Re-mixes in about 2-3 s and crossfades in at the next bar. |
| `POST /api/volume` | `{level}` (0-1) or `{db}` (-80 to 0) | status |
| `POST /api/duck` | `{on, by, level_db?, ramp_ms?}` | status. Per-requester, 30 s lease; the deepest level wins. Resend to renew. |
| `GET /api/speaker` | | `{available, on, error, underruns}`: playing on this PC's speakers (Windows; v1.3) |
| `POST /api/speaker` | `{on}` | same object. The choice is saved; default on for the app, off for `-headless`. Independent of `/stream.wav` (OBS). |
| `GET /api/preview.wav?instrument=ID` | | 24-bit WAV, about 20 s. Pads sustain chords, leads play single-note phrases, and stabs play chord accents. Optional `genre=ID` resolves the same source used in that style; omitting it keeps a neutral audition. Repeat `instrument` (up to 6) to hear several together. Effects or unknown genres return 400. One renders at a time; the live stream is not touched. |
| `GET /api/events` | | SSE: `status` and `track` events with incrementing ids; `Last-Event-ID` resumes. |
| `GET /api/export.wav` | | the playing tune as a 24-bit 48 kHz WAV download |
| `GET /api/export/stems.zip` | | **v1.2.** ZIP with `meta.json` (genre, mood, key, bpm, seed, parts), `mix.wav` and one `stem-<instrument>.wav` per active part (24-bit 48 kHz). |
| `GET /api/export/midi` | | **v1.2.** Standard MIDI file (format 1) of the playing tune's active parts. |
| `GET /api/styles/{id}/export` | | **v1.2.** `{"version":1,"style":{...}}` as a JSON download |
| `POST /api/styles/import` | the JSON from the export above | **v1.2.** `{id, style}`; a new id is always assigned. The same name, tempo, instrument and effect limits apply as when saving a style. |
| `GET /api/sounds` | | `{packs[{name,present}], state, message, folder, url, sha256}` |
| `POST /api/sounds/settings` | `{sounds_url, sounds_sha256}` | save the download address and checksum |
| `POST /api/sounds/install` | `{url or file, sha256}` | starts an install. `url` is an https address and `file` a path on this computer; either may be a single `.zip` or a `manifest.json` (a pack of several zip parts). For a manifest, `sha256` is the checksum of `manifest.json`, which vouches for every part. Parts are downloaded from the folder of the manifest URL (or each part's own `url`). |
| `POST /api/shutdown` | | Bearer only; exits with code 0 |
| `GET /stream.wav` | | endless 48 kHz stereo WAV; 24-bit by default, `?bits=16` for 16-bit. Loopback only. |
| `GET /player` | | tiny page that plays the stream (for an OBS Browser Source). Loopback only. |

Exports use the tune that is playing. If a new tune is still being prepared, the export waits up to 10 seconds for it; after that it returns `409` ("still being prepared", try again). `404` means nothing is playing.

## Effects (v1.2)

Optional on `/api/play` and `/api/styles` (and returned in styles). Out-of-range numbers are clamped; `0` or leaving a field out means the genre's default.

| Field | Values |
|---|---|
| `delay_note` | note denominator: 1, 2, 4, 8, 16 or 32 (anything else is a 400) |
| `delay_dotted`, `delay_triplet` | boolean |
| `delay_fb` | feedback, 0 to 0.9 |
| `delay_mix`, `delay_damp` | 0 to 1 |
| `reverb_bars` | reverb length in bars, 0.25 to 8 |
| `reverb_damp` | 0 to 1 |

## Automation (v1.2)

A part may carry `automation`: `{lane: [{"beat": b, "value": v}, ...]}`, on `/api/parts` or inside `parts[]` of a play or style. Lanes: `cutoff`, `reverb_send`, `delay_send` (0 to 1), `pan` (-1 to 1) and `level` (0 to 1.5); values are clamped to those ranges. An unknown lane is a 400. At most 256 points per lane; `beat` must be finite and 0 or more (4 beats per bar), `value` finite.

Limits: style names up to 40 characters, up to 16 parts per style, `level_db` from -24 to +6.

## Status object

```json
{
  "playing": true, "preparing": false,
  "style": "lofi", "style_name": "Lo-fi", "genre": "lofi", "mood": "", "energy": 0.6,
  "bpm": 83, "key": "D minor", "seed": 1234567,
  "volume": 1, "volume_db": 0, "ducked": false,
  "title": "Lo-fi · D minor · 83 bpm", "version": "0.1.0",
  "parts": [{"instrument": "piano", "on": true, "level_db": 0}],
  "position_s": 12.4, "duration_s": 76.5, "next_in_s": 62.1, "sound_library": true,
  "beats_per_bar": 4, "bars": 32, "mem_mb": 96.5, "cpu_percent": 3.2
}
```

`beats_per_bar` and `bars` describe the playing tune (0 before anything has played). `mem_mb` and `cpu_percent` (this process, percent of one core) are sampled every 5 seconds.

## Running headless (for OBS Companion or scripts)

```
ai-music serve -headless
```

No window, tray or browser. It writes the port file once it is listening, is safe to start twice (the second copy exits), exits on `POST /api/shutdown`, and exits when its stdin pipe closes (only when started with a pipe). Use `-port N`, `-data DIR` and `-sounds DIR` to change the defaults. `-memory-limit-mb N` (or the `AI_MUSIC_MEMORY_LIMIT_MB` environment variable; the flag wins; 0 = no limit; default 230) sets the soft memory limit.

The app starts silent: the last style, parts and volume are restored as the selection, but music plays only after `POST /api/play`.

## Studio songs for stream tools (v1.4)

Same authentication as every other endpoint.

- `GET /api/studio/library` returns kept Studio songs only (accepted, not
  archived): `[{id, title, genre, profile, duration_s, has_vocals, favorite}]`.
  `id` is the library key.
- `POST /api/studio/play` with `{"key": "<id>"}` plays one kept song (409 if it
  is not kept). With `{"genre": "all" | "<genre>" | "favorites" |
  "playlist:<id>"}` it plays a rotation of kept songs without repeats. Audio goes
  to the same `/stream.wav`. `POST /api/stop` stops it.
- The `track` event on `/api/events` now also carries `artist` ("RiffSona") and
  `source` ("procedural" or "studio"). Studio songs add `id` and `song_title`.
- `GET /api/status` adds `song_title` and `song_id` while a Studio song plays
  (`source` is already "studio" then).
- Studio songs are one mixed file: there is no vocal-only control. Use
  `/api/duck` for talk-over.
