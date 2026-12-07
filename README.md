# RiffSona

An original local music studio for Windows. Pick a style and mood and RiffSona
writes and sings new songs on your own PC, plays them, and streams them to OBS.
New songs come from the RiffSona model (ACE-Step 1.5 turbo with RiffSona's own
trained adapter) on an NVIDIA GPU; RiffSona Compact runs on any PC's CPU.

## Install (Windows 10/11 x64)

Open PowerShell (no administrator rights needed) and paste:

```powershell
irm https://github.com/support-leagueorbit/RiffSona/releases/latest/download/install-riffsona.ps1 | iex
```

That downloads the latest release, checks every file against the release's
checksums, installs RiffSona for your Windows account and, on a PC with an
NVIDIA GPU, sets up the AI model (about 10 GB; 8 GB laptop GPUs work). Run it again to update or to
resume. Manual steps and requirements: [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md).

## OBS

RiffSona streams to `http://127.0.0.1:8770/stream.wav`; add it as a Media
Source in OBS. OBS Companion controls it through the local API
([docs/API.md](docs/API.md)).

## Documentation

- [Install and requirements](docs/GETTING-STARTED.md)
- [System requirements](docs/SYSTEM-REQUIREMENTS.md)
- [AI model setup](docs/AI-ENGINE.md)
- [Local API for OBS Companion and scripts](docs/API.md)
- [MCP server](docs/MCP.md)
- [Changes](CHANGELOG.md)

Downloads are on the [releases page](../../releases). This repository holds the
documentation and licences; the program is distributed as release files.

Copyright 2026 LeagueOrbit. All rights reserved. See LICENSE.
