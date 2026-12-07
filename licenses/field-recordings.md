# Bundled ambience field recordings

The source pages identify each recording as released into the public domain
by its copyright holder. The pages for lakeshore waves and forest birds state
the author’s worldwide dedication. They also grant unrestricted use where a
dedication is unavailable, subject to applicable law. The rainfall page
attributes the public-domain dedication and the equivalent fallback grant to
ezwa. Credits below are retained for provenance.

| App sound | Author and source | Original SHA-256 |
|---|---|---|
| Rainfall | ezwa, originally submitted to PDSounds and transferred by Fæ. [Commons record and permission](https://commons.wikimedia.org/w/index.php?title=File:Rain_(1).ogg&oldid=899302123) | `31efcbe952a3989a9276774e2d7be61a2dc98fdd785a94d1435fc19cda9a84d1` |
| Lakeshore waves | Dsw4, recorded on Lake Ontario in Webster, New York. [Commons record and permission](https://commons.wikimedia.org/wiki/File:Waves.ogg) | `8015cbcf2e8016ccdcaab103342cc53c105f2592e29c0fa754285c9b54bfaaba` |
| Forest birds | Barracuda1983, recorded in the forest of Fontainebleau, France. [Commons record and permission](https://commons.wikimedia.org/w/index.php?title=File:Birds_forest.ogg&oldid=824593483) | `60d77abf548030e85abec22053a6392df91320718e26b93180f562b1bf7989ac` |
| Woodland creek | Dsw4, recorded in Webster, New York. [Commons record and permission](https://commons.wikimedia.org/wiki/File:Forest_lawn_creek.ogg) | `11d0a515c2eb636a6492cf5571a7f6898f892feb11752e82a384a6f75c492f70` |
| Rain and thunder | Caesar, recorded in Sundbyberg, Sweden. [Commons record and permission](https://commons.wikimedia.org/wiki/File:Rain_and_thunder.ogg) | `cbfd7b7504bc4e53d6e56ac8d933ba56f97cc28f15a46800c74c2d8eccb3fa89` |

The author-dedication notice for the lakeshore and forest recordings begins
“I, the copyright holder of this work, release this work into the public domain.
This applies worldwide.” The linked source pages retain the full grants.
Source files were retrieved on 2026-11-28. Published SHA-1 checksums were
verified for rain and birds.

The bundled clips were excerpted, high-passed at 70 Hz, resampled to 24 kHz,
edited with a 0.8-second loop crossfade, and attenuated to at most −38 dBFS RMS
and a −17.7 dBFS sample peak. The files are signed 16-bit little-endian PCM
under `internal/music/ambience/`.

| File | Source excerpt | Loop | Channels | Edited SHA-256 |
|---|---|---:|---:|---|
| `rain.pcm` | 8–38 s | 29.2 s | 1 | `001744a49f5c480620894f31185e3967b19a67d320f613bda5e76591538338e5` |
| `waves.pcm` | 36–70 s | 33.2 s | 2 | `d346a2113c96e659490329439eefb2d31223b27939496e0caaa717001cc821cf` |
| `birds.pcm` | 0.55–14.05 s | 12.7 s | 2 | `75e5d5c6389756c62e6f2ce4257743559a27eb1bfed9a67de597ee1c024882ad` |
| `creek.pcm` | 12–about 40 s | 27.19 s | 2 | `b0ae6ff37e04749214fbb7bd762667781a81d5c5304c9f70cf8369f1ea18c74b` |
| `thunder.pcm` | 0.4–18.4 s | 17.2 s | 1 | `5cf94605576d344721c2f08b748e62a8dc4da1ee10360752e9a1946eee3c6df1` |
