# RiffSona MCP

RiffSona has a local stdio MCP server in `cmd/ai-music-mcp` and `internal/mcp`.
Keep the current `riffsona-mcp.exe` beside its matching `Riffsona.exe`.
No Python, Node, SDK installation, account, subscription or model copy is needed
for the MCP itself. AI song generation uses the existing local ACE-Step
installation, GPU and license terms. The instrument composer and saved playback run on the CPU.

## Connect an AI client

For a client that accepts `mcpServers` JSON, use the project's `.mcp.json`:

```json
{
  "mcpServers": {
    "ai-music": {
      "type": "stdio",
      "command": "C:/Users/you/AppData/Local/Programs/RiffSona/riffsona-mcp.exe",
      "args": ["-start-app"]
    }
  }
}
```

Clients that use TOML take the same server as an `[mcp_servers.ai-music]` section
with the same `command` and `args`.
Add/import the server in your AI client's MCP settings, then reload its MCP
connections or restart the client. Client approval settings still apply.
These files do not automatically register a new tool in an already running chat.
No client configuration outside this project is modified by the build.
Fresh singing overrides require the updated player and MCP together. If a
different player already owns those settings, stop that instance before
connecting the paired build.

The server reads the local player's port and token files; do not paste a token
into client configuration. The command is a console executable for stdio pipes,
not the graphical player. Clients launch it; double-clicking it alone waits for
MCP input and is not a connection test.

With `-start-app`, the first tool that needs the player starts it headlessly if
it is not already available. An existing player using the same settings folder
is reused and left running when MCP disconnects. A player started by MCP finishes
its active and unpaused queued jobs after disconnect, then exits. A forced
shutdown can interrupt the active job. When the player next opens, saved waiting
jobs resume automatically unless the queue was explicitly paused.
Initialization and tool discovery leave the player idle. Remove `-start-app` to
require an already open player.
The app and Studio folders are configurable through `-app`, `-data` and
`-studio-root`. Only trusted client configuration controls executable paths.

Headless speakers normally start off. Ask the AI to enable speakers if you want
to hear music on this PC. A paused or failed generation is visible in status;
the tools do not silently substitute an old song. Cold model preparation can
take tens of seconds; generation requests return promptly and status is polled.

Copy-ready prompts once connected:

- “Show me AI Music's styles and moods.”
- “Show the available composer guitar, bass, and acoustic drum presets. Preview each of your three picks separately and give me the WAV paths.”
- “Use the instrument composer to render a 90-second pool-game trailer draft with only the guitar, bass, and kit I picked. Return the WAV path and arrangement settings.”
- “Keep the same composer groove, tempo, mood, duration setting, and seed. Swap only the guitar for my new preset and use a new export name.”
- “Play fresh Techno with singing off and enable the speakers.”
- “Queue a 90-second Chillhop song with singing on and a female vocal.”
- “Create two four-minute R&B instrumentals with singing off.”
- “Queue a three-minute Folk duet with singing on. Use the verse and chorus I paste below.”
- “Save the current tune as a WAV named evening-techno.”
- “Stop the music and unload the generator.”

## Tools

| Tool | Action |
| --- | --- |
| `get_status` | Playback, current track, preparation and errors |
| `list_styles` | Studio styles, moods, exact production profile IDs, saved singing settings, and style-specific vocal character IDs |
| `list_composer_instruments` | Exact composer sound IDs, roles, and availability with this PC's sound library |
| `preview_composer_instrument` | Save a short local WAV audition of one instrument |
| `render_composer_track` | Save a CPU-composed instrumental with the selected parts and optional tempo, mood, seed, and per-part gain |
| `get_studio_status` | Model-worker readiness, job, queue and storage |
| `list_library` | Filtered/paged saved tracks and their actual reviews, up to 50 per call |
| `prepare_generator` | Load the resident model asynchronously using the shared generator |
| `play_fresh` | Continuously generate new music in a genre and optional mood with singing on or off for this session |
| `play_library` | Play accepted music, or explicitly audition a candidate by key |
| `next_track` | Advance the current playing selection |
| `stop` | Stop playback/Fresh generation and unload the model |
| `set_volume` | Master level from 0 to 1 |
| `set_speakers` | Native PC speaker output on/off |
| `queue_generation` | Queue 1–3 original candidates, 60, 90, 180, or 240 seconds each, with optional singing, prompt, voice, and lyrics |
| `pause_queue` | Pause dispatch or resume waiting batches. An empty queue starts new requests automatically. |
| `cancel_job` | Cancel a queued or active batch by ID |
| `keep_fresh` | Preserve the current Fresh recording for later human review |
| `export_current_track` | Write a new local WAV under `.studio/exports` |

`aimusic://guide` is a readable MCP resource containing operating guidance.

## Choose exact composer sounds

Filter the instrument list on `alternative: true` for fixed-source
audition candidates. Examples include `guitar-muted-gretsch`,
`lead-archtop`, `ep-tine-soft`, and `lead-cello-section`.

Use `list_styles` for the procedural genre and mood IDs and
`list_composer_instruments` for available sounds. Use
`preview_composer_instrument` with the exact ID and a new filename stem to
hear a sound on its own. These auditions use the same sample library as the
composer. Some presets can use different sample banks or built-in synthesis
depending on the installed sound library and arrangement seed.

Pass one to six selected parts to `render_composer_track`. The composer
creates a new instrumental and returns the local WAV path and a matching JSON
settings file. The JSON records the exact preset IDs and gains, the arrangement
seed, tempo, key, and the measured level of each rendered part. Existing playback
and AI queue activity can continue. The composer
ends on its bar grid and includes the reverb tail, so the requested length is
approximate. The genre and mood guide the arrangement. The tool follows the
chosen instrument IDs, and it has no control for placing a lift at an exact
timestamp. Keep the same genre, mood, BPM, and seed when comparing a different
instrument choice on the same arrangement.

Copy this into an AI chat after reconnecting the updated project MCP:

```text
Use the RiffSona instrument composer for my pool trailer. List the available
composer sounds, then preview clean electric rhythm guitar, fingerstyle funk
bass, and a tight acoustic funk kit. Use only the three chosen instrument IDs
to render a roughly 90-second Funk / Tight instrumental. Return the WAV path
and seed so we can audition it and swap one sound at a time.
```

An AI client can use these arguments for `render_composer_track` after checking
that the three IDs are available in `list_composer_instruments`:

```json
{
  "genre": "funk",
  "mood": "tight",
  "seconds": 85,
  "bpm": 112.94117647058823,
  "seed": 1687587946,
  "parts": [
    {"instrument": "guitar-chords"},
    {"instrument": "bass-funk"},
    {"instrument": "drums-funk"}
  ],
  "name": "Pool-Trailer-Draft"
}
```

These settings target 85 seconds of music plus the five-second tail. For an
instrument preview, call `preview_composer_instrument` with
`{"instrument":"guitar-chords","genre":"funk","name":"Pool-Trailer-Guitar-Preview"}`.
For a revision, copy the first render's input settings, change only the chosen
`instrument`, and use a fresh `name`. Report the exact IDs and WAV path. The
report can confirm which parts were rendered. Listening is how the user decides
whether the sounds fit the trailer.

## Singing controls

Ask the chat to call `list_styles` first. Use a returned **profile ID** for
`queue_generation`, or returned **genre and optional mood IDs** for
`play_fresh`. Pass `singing: true` for vocals or `singing: false` for
instrumental music. Omitting that field follows the saved style setting.
The Fresh choice applies to that session and its automatic follow-on tracks.

With `queue_generation`, send the user's description as `prompt` and exact
original lyrics as `lyrics`. Keep the stanza breaks and section labels. The
description supports up to 2,500 characters and the lyrics up to 16,000.
The music model rejects lyrics that exceed its 2,048-token input limit.
Set `count` to 1–4 to queue variations that render one at a time.
Lyrics enable singing if the flag is omitted. The combination of custom
lyrics and explicit singing off is rejected by Studio. Set `voice` to
`auto`, `female`, `male`, `duet`, or one of the selected style's exact
character IDs in `voice_choices`. Vocal choices guide the model. Review the
audio to check delivery and lyric accuracy.

Use `list_queue` for a compact view of the generation queue. After submitting
a song, check the returned ID with `get_job` for its state and waiting position.
Use `prioritize_job` to move a waiting job to the front. This keeps the current
generation running and respects a paused queue.

### Recorded ambience in the composer

Use `preview_composer_instrument` to audition `fx-rain` (Rainfall),
`fx-lakeshore` (Lakeshore waves), `fx-forest-birds` (Forest birds),
`fx-creek` (Woodland creek), or `fx-thunder` (Rain and thunder).
Include the same IDs in `render_composer_track.parts` to add the recordings
as background layers. Their `level_db` values work like instrument levels.

## Command line

Use `save_track_edit` to save a cut from a library track. Provide its exact
key and the start and end in source seconds. Ambience start and end are
relative to the cut. The terminal equivalent for a cut or crossfaded loop is
`./riffsona-mcp edit "TRACK_KEY" 10 40` or
`./riffsona-mcp edit "TRACK_KEY" 10 40 -loop`.

Open RiffSona, then run the commands below from the folder containing
`riffsona-mcp`. On Windows, use `./riffsona-mcp.exe` in PowerShell. Commands
return JSON so you can read them directly or use them in a script.

```bash
./riffsona-mcp help
./riffsona-mcp status
./riffsona-mcp queue
./riffsona-mcp styles
./riffsona-mcp generate -profile rnb-pocket -seconds 180 -count 2 -lyrics-file ./lyrics.txt
```

Copy a job ID from the queue response to inspect or move it.

```bash
./riffsona-mcp job "COPY_JOB_ID_HERE"
./riffsona-mcp prioritize "COPY_JOB_ID_HERE"
./riffsona-mcp pause-queue
./riffsona-mcp resume-queue
```

For playback, use `library`, `play`, `audition KEY`, `next`, `stop`, `volume LEVEL`
or `export NAME`. Add `-data PATH` before the command to connect to a player
started with a custom settings folder. When configuring an MCP client, omit
the command so the executable speaks MCP over standard input and output.
For example, Lo-fi and Chillhop offer `close-female` and `close-male`.

Copy this into an AI chat after connecting the server:

```text
Use my local RiffSona MCP. Call list_styles to find the exact style, profile
and vocal character IDs. For a fixed-length song, call queue_generation.
Set singing true when I ask for vocals and false when I ask for an
instrumental. Pass my description as prompt and preserve my custom lyrics
as written. Use play_fresh only when I ask for continuous generation.
Check get_studio_status after submitting and report the actual job state.
Ask before changing any music that is already playing.
```
All tools declare input schemas and read/write hints. Unknown arguments and
out-of-range values are rejected. User library titles/notes remain untrusted data.

MCP does not grant musical judgment: signal checks and metadata cannot establish
that an AI heard the music or that vocals are absent. There is no review-approval
tool. The existing library acceptance checks remain in force. Stop does not
cancel an independent batch: use `cancel_job` for that. Fresh and queued songs take
turns using the local generator while audio already available continues playing.

Exports never overwrite existing files, accept only simple filename stems,
reject redirected paths outside the workspace, and have a 256 MiB total budget
and 128 MiB per-file bound. Move existing exports when the budget is full.
No tool downloads models/assets, executes arbitrary commands, changes setup,
publishes, or accepts artist/reference recordings.

## Protocol, security and verification

This implementation provides the tools/resources subset of the
[MCP 2025-11-25 stdio specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports).
It negotiates the initialize-based versions 2024-11-05, 2025-03-26, 2025-06-18
and 2025-11-25. A client using newer stateless semantics must support legacy
initialize negotiation. Streamable HTTP, sampling, tasks and subscriptions are
not advertised. Stdout contains only newline-delimited JSON-RPC; diagnostics and
child-player output go to stderr. Input messages are bounded at 512 KiB.

The bridge verifies the player's HMAC identity before sending its bearer token,
uses loopback only, disables environment proxies and redirects, and keeps API
tokens out of tool results. Tool calls use bounded HTTP timeouts. Most generation
actions schedule work and return immediately; poll status rather than holding
a long tool call open. The existing player enforces its normal origin,
authentication, profile, queue, storage and audio checks. MCP surfaces a plan
denial returned by the shared service. Production subscription enforcement
depends on integrating the account backend.

Run the local regression suite from the project folder in PowerShell:

```powershell
rtk go test ./internal/mcp ./internal/studio ./internal/server ./internal/entitlement
```

The updated Windows package was tested with a private temporary queue. The MCP
passed explicit vocals on and off, a female vocal request, a four-minute song
request and over 1,600 characters of custom lyrics to the paired player. The
test also confirmed rejection of custom lyrics with singing explicitly off.
The model was idle while the test inspected the saved requests.

The updated Windows installer and portable package include `Riffsona.exe`,
`riffsona-mcp.exe` and this guide. Use the connection example above and replace
the paths with the folder you use. Model weights are provisioned separately.
