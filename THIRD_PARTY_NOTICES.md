# Third-party notices

## Bundled field recordings

The app includes edited loops of five public-domain recordings.
The original recording pages carry the authors’ permissions.

- Rainfall by ezwa. [Recording and terms](https://commons.wikimedia.org/wiki/File:Rain_(1).ogg)
- Lakeshore waves by Dsw4. [Recording and terms](https://commons.wikimedia.org/wiki/File:Waves.ogg)
- Forest birds by Barracuda1983. [Recording and terms](https://commons.wikimedia.org/wiki/File:Birds_forest.ogg)
- Woodland creek by Dsw4. [Recording and terms](https://commons.wikimedia.org/wiki/File:Forest_lawn_creek.ogg)
- Rain and thunder by Caesar. [Recording and terms](https://commons.wikimedia.org/wiki/File:Rain_and_thunder.ogg)

Source checksums and audio edits are documented in
`docs/LICENSES/field-recordings.md`.

## Optional local Studio generation

ACE-Step 1.5 turbo is used by the separate local Studio candidate workflow.
Code copyright 2026 ACEStep, MIT; model card declares MIT. No runtime or weights
are bundled in the Go player or sound packs. Source, local revisions and exact
license notice: `docs/LICENSES/ace-step-studio.txt` and
`docs/LICENSES/ace-step-code-MIT.txt`.

Optional local lyric timing uses Whisper.cpp and the quantized English Whisper
small and multilingual large-v3-turbo models, with optional local HTDemucs
vocal isolation. The release does not bundle the recognizer or weights.
Sources: https://github.com/ggml-org/whisper.cpp and
https://huggingface.co/ggerganov/whisper.cpp and
https://github.com/facebookresearch/demucs

## Pronunciation dictionary

Native singing pronounces English words with the CMU Pronouncing Dictionary,
Copyright (C) 1993-2015 Carnegie Mellon University, under a BSD-2-Clause-style
licence. It is used as data only, from commit 74790861f652 of
https://github.com/cmusphinx/cmudict. The file `cmudict.dict` (3,618,488 bytes,
sha256 `81917843c7f44ce2b094ac63873c2c7a4cf802040792c455ba3ca406891c3d22`)
is pinned in `tools/native_model/lexicon/versions.json`.
Licence text: `docs/LICENSES/cmudict-BSD-2-Clause.txt`.

## Code and music sources

RiffSona uses the Go standard library (BSD-3-Clause, Copyright The Go Authors) and the Go modules listed below. The instrument composer uses original arrangement algorithms and can use samples from the optional library. The separate AI workflow uses ACE-Step model weights. Rights in a recording can depend on the material supplied to the app and the human contribution to the finished work.

## Sound library (optional download)
Recorded instrument sounds come from the Versilian Community Sample Library (VCSL) by Versilian Studios LLC.
Source: https://github.com/sgossner/VCSL. Licence: CC0 1.0 Universal (public domain dedication), commercial use and redistribution allowed.
Used: Kawai grand piano, concert harp, marimba, snare drum, hi-hat, claps, timpani, concert bass drum.
Also used (added 2026-11-14): Tenor Saxophone, Pipe Organ, Baroque Alto Recorder, Hohner Special 20 harmonica, Folk Harp, Vibraphone, Kenya kalimba, Tambourine 1, Cowbells, Claves, Cajon, Suspended Cymbal 1, Conga, Bongos.
Per-file checksums: docs/LICENSES/vcsl-wav.sha256. Credit is courteous, not required.

Orchestral strings come from VSCO 2 Community Edition by Versilian Studios LLC (https://github.com/sgossner/VSCO-2-CE), also CC0 1.0.
Used: violin, viola and cello sections, solo contrabass (sustained vibrato, pizzicato, arco), trumpet, tenor trombone, F horn, flute, clarinet, organ and upright piano. Per-file checksums: docs/LICENSES/vsco-wav.sha256.

Electric bass guitar (Growlybass) and electric guitar (Emilyguitar) come from Karoryfer Samples (https://github.com/sfzinstruments), both CC0 1.0.
Checksums: docs/LICENSES/growlybass-wav.sha256 and docs/LICENSES/emilyguitar-wav.sha256.

- Orchestral percussion (concert bass drum, timpani, clash cymbals, tam-tam, triangle, cymbal swells, field drum, sleigh bells) from VSCO 2 Community Edition by Versilian Studios LLC (https://github.com/sgossner/VSCO-2-CE), CC0 1.0: vsco-percussion-wav.sha256.
- Steel-string acoustic guitar: Meta Steel Guitar from Meta Open Sound by Meta's Creative Audio team (https://github.com/facebookincubator/Meta-open-sound), CC0 1.0: meta-steel-guitar-wav.sha256, meta-steel-guitar-CC0-1.0.txt.
- Hip-hop breaks kit: Unruly Drums by Karoryfer Samples (https://github.com/sfzinstruments/karoryfer.unruly-drums), CC0 1.0, kick (outside mic), 14" snare (top mic) and hi-hats (close mic) converted from FLAC to WAV: unruly-drums-wav.sha256, unruly-drums-CC0-1.0.txt. Claps: the "xtra_claps" of Frankensnare by Karoryfer Samples (https://github.com/sfzinstruments/karoryfer.frankensnare), CC0 1.0, converted to WAV: frankensnare-claps-wav.sha256, frankensnare-CC0-1.0.txt.
- Funk bass: Fashionbass by Karoryfer Samples (https://github.com/sfzinstruments/karoryfer.fashionbass), CC0 1.0, a bass guitar played by D. Smolken; the "clean" SFZ map and its WAV notes, unchanged: fashionbass-wav.sha256, fashionbass-CC0-1.0.txt.
- Nylon-string (classical) guitar: Meta Nylon Guitar from Meta Open Sound by Meta's Creative Audio team (https://github.com/facebookincubator/Meta-open-sound), CC0 1.0: meta-nylon-guitar-wav.sha256, meta-nylon-guitar-CC0-1.0.txt.
- Upright piano: Meta Piano from Meta Open Sound by Meta's Creative Audio team (https://github.com/facebookincubator/Meta-open-sound, release meta-piano-v1.0.0), CC0 1.0, every key at four dynamics, unchanged recordings: meta-piano-wav.sha256, meta-piano-CC0-1.0.txt.
- Synth instruments rendered from Surge XT 1.3.4: electric pianos, synth brass, string machine, pads, choir, leads, analog bass, house organ and chord stabs. The Surge Synth Team expressly permits commercial distribution of samples rendered from its factory presets. This library contains the rendered WAVs and RiffSona's SFZ maps. Details: surge-xt-renders.txt, surge-xt-renders-wav.sha256. Source: https://surge-synth-team.org/surge-xt/faq/

## Go modules (compiled into the app)
- github.com/jchv/go-webview2 (MIT), github.com/jchv/go-winloader (MIT): native window on Windows.
- fyne.io/systray (BSD-3-Clause): tray icon. github.com/godbus/dbus/v5 (BSD-2-Clause): Linux tray support.
- golang.org/x/sys (BSD-3-Clause).

Drum kit (kick, snare incl. rimshot/cross-stick/muted, hi-hat, ride, flat ride, crash, toms) comes from Virtuosity Drums by Versilian Studios and Karoryfer Samples (https://github.com/sfzinstruments/virtuosity_drums), CC0 1.0, converted from FLAC to WAV with the tool in tools/flac2wav. Checksums: docs/LICENSES/virtuosity-wav.sha256.
The converter tool (not part of the app) builds with github.com/mewkiz/flac (Unlicense) and its dependencies; see docs/LICENSES/README.md.

More recordings (added 2026-11-14), all CC0 1.0 Universal, redistribution and commercial use allowed. Per-file checksums and licence copies are in docs/LICENSES:
- Weresax (alto saxophone), Black and Green Guitars (electric guitar, "green" guitar ordinary and staccato articulations), Shinyguitar (archtop jazz guitar, pickup) and Swirly (rock/pop drum kit, brush-like snare stir, djembe, darbouka, cajon kick) by Karoryfer Samples (https://github.com/sfzinstruments): weresax-wav-sfz.sha256, black-and-green-guitars-wav-sfz.sha256, shinyguitar-wav-sfz.sha256, swirly-wav.sha256 and the matching *-CC0-1.0.txt files.
- FreePats (https://freepats.zenvoid.org/): Spanish classical guitar, electric bass YR (finger and picked), electric guitar FSBS clean and dist1, converted from FLAC to WAV with tools/flac2wav. freepats-sfz.sha256 (instrument maps), freepats-wav.sha256 (audio), freepats-*-CC0-1.0.txt.
