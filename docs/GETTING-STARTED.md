# RiffSona 0.6.0 preview for Windows x64

See [System requirements](SYSTEM-REQUIREMENTS.md) for the Windows, GPU, memory,
disk, and optional lyric timing requirements by feature.

## Easy install (recommended)

Open PowerShell (no administrator rights needed) and paste:

```powershell
irm https://github.com/support-leagueorbit/RiffSona/releases/latest/download/install-riffsona.ps1 | iex
```

It downloads the latest release, checks every file against the release's
checksums, installs RiffSona for your Windows account and, on a PC with an
NVIDIA GPU, sets up the RiffSona AI model (about 10 GB download, 12 GB on disk; it
installs Python 3.12 for your account with winget if it is missing). The model
needs an NVIDIA GPU with 8 GB of video memory and about 2.5 GB of available
system memory when it loads (a 16 GB PC is enough). It also sets up lyric
timing (about 290 MB) for follow-along lyrics. Run the same line again to
update (instrument packs are skipped when unchanged), or to resume if the download was interrupted. On a PC without an NVIDIA
GPU you get RiffSona Compact, which runs on the CPU.

Already installed? Open the RiffSona folder
(`%LOCALAPPDATA%\Programs\RiffSona`) and run **Set up RiffSona model** to add
the AI model.

## Manual install

Download the Windows setup executable and the nine sound-pack ZIPs plus
`manifest.json` from the same release. Put the ZIPs and manifest in a folder
named `sound-packs` beside the setup executable. Run
`Riffsona-Setup-0.6.0-windows-x64.exe` to install for your Windows account.
The 0.6.0 sound packs are the same files as 0.5.9 and 0.5.10, with the same
checksums; setup reuses instruments you already installed.
Setup starts with a pre-release notice. Choose **OK** to continue or
**Cancel** to exit. Setup checks that all required downloads are present
before it changes the installed program.
No administrator rights are required. Open Riffsona from the Start menu.
The program installs to `%LOCALAPPDATA%\Programs\RiffSona`. Setup updates the
Start menu and Windows Apps registration to the new location. Existing songs
and settings are read from the same user-data folder.
The instruments, the AI model and lyric timing install once per PC in
`%ProgramData%\RiffSona`, shared by every Windows user: another user installs
only the small program and reuses them. Installs from before 0.6.5 move this
user's copies there.
Setup shows the install location and startup option on one screen. Finish
any running installed session before updating. Use the tray's Quit command
or disconnect the MCP client that owns the session. A progress window shows archive checks, extraction and Windows
registration; extracting all instruments may take several minutes. Above the
text, a staff fills with notes: one flies in and lands for each step, and the
welcome screen's notes lift when you point at or tab to Install. The step text
stays in the window for screen readers. With Windows' **Animation effects** off
(Settings > Accessibility > Visual effects) the notes are drawn still, and with
a high-contrast theme they use its colours. A second
setup is blocked while one is running. Setup opens the app after completion.
Installation errors are saved to %APPDATA%/ai-music/install.log, and startup
output is saved to startup.log in that same folder.
RiffSona opens in its own WebView2 desktop window. If Windows cannot start
that window, RiffSona explains the issue. To hear local playback, use
**Play on this PC** in Now Playing and select a saved track or start a style.
To use the portable zip, extract the whole folder and open Riffsona.exe.
Keep the complete sound-packs folder beside setup. All nine archive parts and
manifest.json are required. Setup verifies the archives and compares their
contents with your installed instruments. Updates extract only new, changed
or missing files, and the install log reports how many files setup reused.
The recorded instrument download is about 8.6 GiB compressed, separate from the
small app setup. Allow room for the unpacked library as well as the downloads.
For the portable app, run Install instruments.cmd from the release folder first.

Listen offers style selection, Fresh playback, and vertical stereo peak
meters in dBFS (decibels relative to digital full scale). With the local lyric
timing tool installed, Now Playing follows complete written lines matched to
the mastered audio. Pause scroll and Resume scroll control automatic following.
Lines the timing tool cannot match remain available as written lyrics.
When the sung wording differs, Now Playing can follow **Lyrics from the
recording**. Use **Show written lyrics** to switch to the submitted or
automatically written sheet. The recorded view is an automatic transcript.
The developer workspace provisions the local timing tool with
`scripts/install-lyric-sync.ps1`. The `-VocalIsolation` and `-HigherAccuracy`
options add optional local models. These analyze song audio on the PC.
The Now Playing visualizer shows activity from bass through treble on its own
relative scale. The left and right peak meters retain their dBFS readings.
Create music offers song generation and its queue. Use Listen & review on a
finished queue entry to find the recording in My library.
Use Queue from any workspace to check progress. Listen, Download WAV, and Make
another like this are available on each library card.
Use the compact player across Create, My library and Settings to stop or skip
the current track. Select its title to open the full player. Open Queue to see
the waiting order and move a song to the front while the current render continues.
RiffSona opens in **Playground**: a living backdrop, cover art for each track
(also on its My library card),
the styles as a constellation, a lit path on each queued song, and eight jam
pads in the track's key (click, tap, or press 1 to 8). The pads sound only in
the app window and are never recorded or exported, and they pause while you
review a new track. **Studio** is the audio-only view, with no art, pads or
motion. Switch with the Playground | Studio switch at the top or Shift+P; the
change is immediate and remembered. Settings > Experience turns animations or
interactive play off and sets a calm or lively motion level. With reduced
motion turned on in Windows, animations stay off.
In Now Playing, **Expand visualizer** fills the app window. Click,
tap, or drag to make ripples. Use **Pattern** to change the shape, or
**Palette** to choose independent colors. Bass, mids, and treble shape its
movement. The visualizer
adapts its colors to the light or dark theme. **Beat visuals** shows a
full-width animation in Now Playing that responds to the music. The stereo
meters continue to show peak levels in dBFS. In Studio, **Singing: On** requests vocals
for new Fresh tracks in every style. **Off** requests instrumentals, and
**By style** uses your saved individual switches. A completed recording
keeps its original vocals.
**Repeat track** loops the current recording. **New song every 2 min** lets
Fresh playback keep the current track going while a new one renders. Both
playback options start off.

Fresh songs rotate through different verse and chorus structures and choose
lyric themes outside the last eight generated themes
when the style and description allow. In Fresh playback, the Lyrics panel
prefers the audio transcript when available. Use **Show written lyrics** to
compare it with the lyric plan. The transcript view shortens sustained
sounds such as “mmmm” to “Mm” and hides instrumental markers.
Fresh recordings can start after mastering while lyric timing finishes in
the background. RiffSona first transcribes the mastered mix, then checks it
again with the full lyric-timing pipeline when the first transcript differs.
The **Lyrics** button in Now Playing shows whether timing is pending,
synced, or available as text, and opens the current lyric panel.
Use the Voice dropdown in Now Playing to change how the
current style will sing on its next recording.

Automatic lyrics currently use an original English vocabulary. ACE-Step
accepts vocal-language codes for languages including Spanish, French, and
Portuguese. RiffSona currently requests English in generation and transcript
checking. Adding a language requires passing its code through both stages
and verifying pronunciation, word order, and repeated choruses on real audio.
[ACE-Step vocal languages](https://github.com/ace-step/ACE-Step-1.5/blob/main/docs/en/ace_step_musicians_guide.md)
The background follows audible bass and percussion attacks. System reduced
motion keeps the background still. Stereo peak meters continue to show dBFS.
To layer field recordings, select **Instrument composer**, start a style,
and open its **Instrument mixer**. Select **Add ambience**, then choose
**Rainfall**, **Lakeshore waves**, or **Forest birds**. Use **Try** to audition
the sound. Woodland creek and Rain and thunder are also included. Each layer
has its own level and on/off controls in the mixer.

From **My library**, open **Edit & finish** on a track. Click the waveform
to choose a listening position. Set the start and end of the cut, optionally
add fades and one ambience layer, and use **Loop preview** to review the cut.
For a repeating background track, **Crossfade loop seam** blends the ends
of the selection. This shortens the cut by up to 0.12 seconds.
Choose **Play original cut** or **Preview edit** to compare the same interval.
**Match preview levels** adjusts audition gain within peak headroom. It
applies only to the preview.
**Save as new version** adds a separate candidate to the library. It needs its
own listening review. Existing lyric timing is available on the source track.
Describe your song, pick a vocal character, and optionally enter exact lyrics.
Choose a length from one minute up to four minutes. Enter the words you want
sung in the Lyrics field, which accepts up to 16,000 characters. Dense lyric
sheets still need to fit the music model’s 2,048-token limit. The optional
song description accepts up to 2,500 characters. Choose up to four variations
per request. Songs render one at a time.
Put a section label on its own line and include the full chorus every time
you want it sung. Riffsona converts headings such as (Chorus) or Chorus: to
[Chorus] while preserving the sung lines. ACE-Step produces the singing.
Lyric timing checks the resulting audio and may find only part of the lyric sheet.

The native preview checks whether the lyrics fit the selected length before it
starts rendering. If the queue shows **Lyrics need more time**, select **Use
the length these lyrics need** to keep the original words and settings and
queue the suggested length. If the sheet needs more than four minutes, shorten
it. If a single line cannot fit the phrasing at the selected tempo, split or
shorten that line.

Use `riffsona-mcp job JOB_ID` to read the suggestion from the CLI, then
`riffsona-mcp retry-lyrics-length JOB_ID` to queue the saved request at the
suggested length. MCP exposes `needed_seconds` and `requested_seconds` in
`get_job` and accepts the original job ID in `retry_lyrics_length`.

For native singing, choose **Lyric accuracy** in Create. **Fast** records
each phrase once and still checks the lyrics. **Check once** is the default
and allows one re-sing per phrase. **Until accurate** allows up to 12 takes
per phrase and stops after three attempts without an improvement or when its
repair time runs out. The queue result shows the takes and matched word
counts for the isolated vocal and the full mix. Actual render time varies
with song length and the number of repairs.

In the CLI, use `generate -engine native -singing on -lyric-accuracy fast`
with your profile. In MCP, pass `lyric_accuracy_mode` to `queue_generation`
with `fast`, `check_once`, or `until_accurate`. Use `job JOB_ID` in the CLI
or `get_job` in MCP to read the results.

Open **Saved lyric corrections** in Studio settings to add or edit a word
and optional pronunciation guidance. RiffSona applies the guidance when the
word appears in future native songs. The saved store stays on your PC. You
can remove a word, export the JSON file, or clear all saved entries.

While auditioning a saved native vocal, open Lyrics and select **Mark a lyric
issue**. Pick the line, optionally pick a word, then choose Wrong word,
Mispronounced, or Unclear. For a word, you can add **Say it like** guidance.
**Fix now** sends the selection to Queue and saves a new version for your
review. **Remember word** saves the guidance for future songs. If the
pronunciation changes the timing, save the guidance and generate a new song.

```bash
./riffsona-mcp.exe save-lyric-correction en RiffSona mispronounced "riff SOH nah"
./riffsona-mcp.exe lyric-corrections
./riffsona-mcp.exe export-lyric-corrections > lyric-corrections.json
./riffsona-mcp.exe lyric-phrases TRACK_KEY
./riffsona-mcp.exe repair-lyrics TRACK_KEY chorus-2/l1 unclear
```

MCP tools are `save_lyric_correction`, `list_lyric_corrections`,
`delete_lyric_correction`, `export_lyric_corrections`, and
`clear_lyric_corrections`.
Use `list_lyric_correction_phrases` and `repair_lyrics` for phrase selection
and repair. Read the returned repair job with `get_job`.

Supply `-seed 7421` on a CLI generate request or `"seed": 7421` in MCP
`queue_generation` to repeat the seed with the same engine and settings.
Accepted seeds are integers from 1 through 2147483644. When requesting
several candidates, RiffSona assigns consecutive seeds, wrapping back to 1
at the upper limit. Job status and the saved request record the requested
and effective seeds. For a reproducible comparison, use the same model,
voice, assets, and settings. Hardware, engine revisions, and time-limited
repair can still change the resulting audio.
Every style offers its own named vocal characters, from a catalog of 23 presets,
plus female, male, duet and automatic choices. Make another like this on a
library track carries its brief into Create so you can generate more versions.
My library also has Delete track in the Manage track menu for recordings
created or kept in this workspace. Deletion permanently removes the generated
files. Listen keeps the transport, volume, stereo peaks, and Save to library
visible. Use Style settings to change the voice or mood.
Playback shows elapsed time and track length. Short transitions mark workspace
and queue changes, and an active queue item has a running indicator. These
effects follow the system's reduced-motion setting.
Automatic model preparation is off until enabled in Playback options.
Settings: connect the AI engine and check GPU readiness. Playback options also
offer Instrument composer, which works immediately without an AI runtime.

Singing and AI instrumental generation use the RiffSona model (ACE-Step 1.5
turbo with RiffSona's adapter) and need an NVIDIA CUDA GPU with at least 7 GiB
free GPU memory and 8 GiB free system RAM. The setup download includes the
player, the RiffSona adapter and all generation scripts, but not Python, Torch
or the base weights. The easy installer, or **Set up RiffSona model** in the
RiffSona folder, downloads and verifies those into
%ProgramData%\RiffSona\models\ace-step, where RiffSona finds them without any
settings. Voice Studio is not required. See AI-ENGINE.md.

The program and setup have an original Riffsona icon. This development build is
unsigned. Check SHA256SUMS against your download. A fresh PC install, actual
speaker/OBS playback and human review of the new songs are still acceptance
checks; passing signal tests alone does not establish musical quality.

Installed settings and songs are in the per-user ai-music data folder. Updating
the app preserves them. Uninstall from Windows Settings > Apps > Riffsona;
choose to keep saved data if you want your library for a later reinstall.

Copyright 2026 LeagueOrbit. All rights reserved.

# AI engine setup

Riffsona uses the existing ACE-Step 1.5 turbo backend for songs and
instrumentals. Supported ACE-Step code revision:
ca1e85fe9430179831e6bc6be790c332190a3866. Model snapshot:
19671f406d603126926c1b7e2adc169acbcade22.

Upstream code: https://github.com/ace-step/ACE-Step-1.5
Model: https://huggingface.co/ACE-Step/Ace-Step1.5

The supported installation has code/, venv/Scripts/python.exe and weights/.
weights/ contains acestep-v15-turbo, vae, and Qwen3-Embedding-0.6B. The runtime
uses a safetensors copy of silence_latent.pt as silence_latent.safetensors;
the player does not permit pickle loading. Keep the supported installation
together and select its root in Riffsona Settings. Select its venv Python for
the Python executable field, save paths, then run Check GPU & readiness.

This installer does not provision a new AI engine. On a PC without one, use
Instrument composer or provision the supported engine before enabling Fresh
generation. Do not copy a Windows Python venv from another PC and assume it is
portable. No claim of clean-machine AI setup validation is made for this build.

The optional engine has MIT code/model notices included under licenses/.
Do not call model weights public-domain instrument recordings.
