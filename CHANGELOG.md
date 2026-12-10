# RiffSona 0.6.7 Windows preview

- The Studio randomizer plays all the styles you tick: each tune draws a style
  at random, every style equally likely and never the same style twice in a
  row. Before, a style with many saved tracks (synthwave, often) could play
  almost every time.
- Bells are out of every style. Synthwave now plays without a lead; Rock and
  Blues lead on electric guitar; Funk plays muted guitar with Rhodes; Reggae
  drops the marimba; Pop, Trap, Electronic, Hip Hop and Ambient lead on piano.

Already installed? Run the install line again: unchanged instruments and the
model are kept.

Earlier changes, from 0.6.6:

- Organs are out of the music rotation in every style.
- Instruments that did not sound right are out of the rotation: the synth,
  talk-box, g-funk and analog leads, saxophones, trumpet, flutes, harmonica,
  recorder, horn section, French horn and trombone chords, Wurlitzer, jazz and
  archtop guitar, lead and clean guitar melodies, violin and cello melodies,
  orchestral strings and hits, synth stabs, pluck and harp arpeggios, turntable
  scratches, and the rain, thunder and lakeshore sounds. Styles that used them
  now play piano, vibraphone, mallets or Rhodes instead (bells were removed
  in 0.6.7).

Earlier changes, from 0.6.5:

- One install per PC: the instruments, the AI model and lyric timing now go in
  %ProgramData%\RiffSona, shared by every Windows user of the PC. Another
  user runs the same install line and downloads only the small program. No
  administrator rights are needed. Running the install line on a PC that had
  an earlier version moves that user's copies there (no new download).
- Drums and bass: the orchestral bass drum and timpani are stronger, the
  chillhop and dusty breaks snares are louder, the growly bass guitar has more
  low end, and the acid (303) bass is softer and less harsh.

Earlier changes, from 0.6.4:

- Singing by style works on new installs: styles that are usually sung (pop,
  rock, R&B, hip hop, country, soul and others) now start with singing on, so
  "Singing: By style" no longer plays everything instrumental. Your own
  per-style choices are kept. "Singing: On" and "Off" still override every style.
- Windows file properties show the real version (they said 0.5.10).

Earlier changes, from 0.6.3:

- Follow-along lyrics: the one-line installer now also sets up lyric timing
  (about 290 MB), so Now Playing highlights the line being sung on new
  installs too. Before, this was a separate add-on most installs never got.
- Shuffle: every style can be ticked for shuffle again. 0.6.x stopped at 24
  styles; there are 28 now.
- Faster updates: the installer skips the 8.6 GB of instrument packs when the
  installed set is already current (from the next update after this one).

Already installed? Run the install line again: it updates the app and adds
lyric timing; the model download is kept.

Earlier changes, from 0.6.2:

Lets the RiffSona model run on a 16 GB laptop that is also running a
browser, OBS and OBS Companion.

- The model now starts with about 2.5 GiB of available system memory
  (0.6.1 asked for 4 GiB, so busy laptops fell back to RiffSona Compact).
  Windows pages out idle apps to make room while a song renders.
- A render stops for memory only when free RAM stays below 0.5 GiB for
  8 seconds, not on a brief dip while the model loads.

Already on 0.6.1? Run the install line again: it updates the app; the model
download is kept.

From 0.6.1:

Fixes the RiffSona model on new installs and makes it fit 16 GB laptops.

- Fixed: after the one-line install, Check GPU & readiness said the ACE-Step
  code revision was unsupported, so songs fell back to RiffSona Compact.
- Laptops: the model now runs on 8 GB laptop GPUs (for example an RTX 4070
  Laptop GPU) next to OBS and a browser. Below 8 GiB of free video memory its
  text encoder runs on the CPU (about 2 seconds more per song). It needs about
  4 GiB of available system memory to load instead of 8 GiB, and about 3 GiB
  while a song renders.
- Smaller model setup: only the Python packages RiffSona uses (about 10 GB
  download in all), and no leftover copy of them in the pip cache.

Already on 0.6.0 with the model? Run the install line again: it updates the
app and the model environment in place.

From 0.6.0:

New songs now come from the RiffSona model: ACE-Step 1.5 turbo with
RiffSona's own trained adapter. In blind tests against the base model it sings
more of the written words (median 70% vs 66%) and scores higher on singing
quality. It is the default for every style. RiffSona Compact, the CPU engine,
stays available under Create music > Generation engine for PCs without an
NVIDIA GPU.

Easy install: one PowerShell line downloads the release, checks every file,
installs, and sets up the model on NVIDIA PCs (see README). Already installed?
Run "Set up RiffSona model" from the RiffSona folder to add the model.

OBS Companion: Companion can list your kept Studio songs
(GET /api/studio/library), play one or a rotation into the same OBS stream, and
show "Now playing" from the track event, which now carries the song id, title
and artist.

Earlier changes, from 0.5.10:

RiffSona now opens in Playground, an interactive space that moves with the
music: a living backdrop that flows with the bass, mids and treble, cover art
drawn for each track (also on its My library card), the styles as a
constellation, a lit path showing each queued song's progress, and eight jam
pads in the key of the current track. The pads sound only in the app window,
are never recorded into a song or export, and pause while you review a new
track. Studio is the professional, audio-only view. Switch with the
Playground | Studio switch at the top or Shift+P; the change is immediate and
remembered. Settings > Experience turns animations or interactive play off and
sets a calm or lively motion level. Reduced motion in Windows keeps animations
off. Keyboard and screen-reader use is unchanged.

Setup's welcome and progress windows show a staff of music notes: each setup
step flies a note onto the staff, and a short closing run plays when setup
finishes. With Windows animation effects off the notes stay still. The install
steps, folders and checks are unchanged.

Some outside voice models are used only to teach RiffSona's own singer during
development. Audio from them never reaches you: the app checks every vocal and
refuses teaching audio before it can be mixed, played or exported.

The instrument sound packs are unchanged from 0.5.9 (same files and
checksums).

Earlier changes, from 0.5.9:

Setup presents the install location and startup option in one RiffSona window.
Program files install in %LOCALAPPDATA%/Programs/RiffSona. Updates keep the
existing per-user Studio workspace and repoint Windows shortcuts.
It asks you to finish any active installed session before replacing program files.
Opening an updated desktop session from Start uses its native window. On Windows,
an older background session or a WebView2 error now shows an explanation.

The included MCP can preview individual composer instruments and render an
instrumental from an explicit list of sounds. The bundled player and MCP are
matched to each other.

Create Music offers one-minute to four-minute songs, a visible Lyrics field,
character counts, and direct access to completed recordings from the queue.
Fresh playback and queued songs take turns using the local generator. The
player can keep using audio it already has while the generator works.

Now Playing follows ACE-Step lyric timestamps when available and displays
vertical stereo peak meters in dBFS.
My library puts recent generated tracks first, with listening, WAV download,
variations, and individual track deletion. The Queue shortcut works across
the workspace, and advanced playback and style settings are less prominent.
The player shows elapsed time with smooth progress, and brief workspace and
queue animations respect reduced motion.
Now Playing shows a bass-to-treble visualizer and separate stereo peak meters.
Choose Instrument composer in Now Playing to open the live instrument mixer.
Composer style parts can be switched on or off while playback continues.
The built-in Deep House arrangement drops the organ chords and pluck
melody. Synth stabs use a dedicated sound wherever they are selected.
Cinematic omits the strings melody from its default arrangement.
Funk omits clavinet and clean electric guitar from its default arrangement.
Electro Hip Hop omits the analog brass chords and pluck melody.
R&B also omits the same clean electric guitar part.
Composer style cards offer Mood, and Now Playing opens AI Studio's
singing, voice and mood controls directly.
Open Instrument library from Now Playing to search available sounds and
audition them solo, with optional style-specific instrument routing.
Filter to Replacement candidates to audition six fixed-source sounds
from the existing sound packs. Now Playing identifies its rendering engine.
Eight vocal characters are available on eligible styles in the desktop
picker and MCP. Their delivery cues also reach custom-lyric generations.
Lyrics playback can show transcript matches for separate verses and
choruses, including each occurrence of a repeated chorus.
The model input numbers repeated unlabeled verses and choruses while
preserving the supplied lyric lines.
Vinyl crackle is absent from the built-in styles. Existing mixes that
use it play sparse clicks and pops with silence between them.
Fresh Deep House, Electro Hip Hop, Synthwave, Drum and Bass, and Funk
use rhythm-led defaults. Automatic singing palettes omit organ stabs,
FM keys, clavinet, detuned leads and vinyl textures.
Fresh playback starts preparing its next track when the current one begins.
Now Playing shows a waiting state between tracks if preparation runs long.
Fresh playback retries its selected style after a generation error.
The current song can finish if its replacement fails. On Windows the
generator releases resident CPU pages under memory pressure before
deciding whether to unload.
MCP-started players finish accepted batch jobs after disconnect. Waiting
jobs resume on startup unless explicitly paused. Failed technical checks
are shown as failures in the queue.
Custom-lyric jobs prioritize the lead vocal, and playback flags partial timing.
Loading the music generator on startup is opt-in.

Setup now blocks overlapping attempts and extracts instruments into a unique
staging folder. The earlier shared staging folder could be deleted by another
setup, causing extraction failures. A native progress window shows archive
checks, extraction counts and Windows registration instead of appearing idle.

Install errors are retained in %APPDATA%/ai-music/install.log. The app launches
from its permanent program folder, captures startup errors in startup.log and
checks for an immediate launch failure. Setup reports the actual child error.
Start-menu creation treats PowerShell errors as failures and checks its result.

The nine instrument archives contain 30 libraries, 9,405 files and
159 instrument banks. This refresh restores all 618 Green guitar samples
from the publisher's original WAVs. Setup replaces the changed samples
and reuses matching files. AI instrumental mastering attenuates brief
midrange peaks. Keep sound-packs beside setup and run setup once.
Existing saved songs and settings are retained. This build keeps
the song descriptions, custom/generated lyrics and vocal character choices.
Singing uses ACE-Step, with audio-matched lyric timing when available.

Tests cover overlapping sound extraction, duplicate setup protection, the native
progress window, installed-child lifetime and file-layout/GPU checks. Actual
Windows registration and interactive use on the user's account remain separate
acceptance checks. ACE-Step remains required for AI instrumental generation.
No runtime or model downloads occur automatically.
