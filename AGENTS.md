# AudioForge SoundEngine (canonical)

The canonical, license-free audio engine. Repo: `stephenwhite688/AudioForge-SoundEngine`.
This is the ONLY tree where engine code is edited.

## Consumers (keep in sync after every engine change)

| Consumer | Mechanism |
|---|---|
| MusicForge (`H:\MusicForge\src\Sound Engine`) | Vendored copy — run `tools\Sync-SoundEngine.ps1` there, commit, push |
| ClarityForge (`H:\ClarityForge\src\AudioForge.SoundEngine`) | Git submodule — fetch, checkout new sha, commit gitlink |
| `H:\Helix Bass Audio...`, winforms-embedded legacy trees | Marked legacy (`LEGACY-ORIGINAL-DESIGN.md`) — do not update |

## Layout

- `src\Sound Engine\AudioForge.*` — engine projects (net10.0)
- `AudioForge.IO.Codecs` — codec layer; native binaries in `native\win-x64\`
  (libFLAC BSD, libfaad-2 GPL-2.0 — see `LICENSE-faad2.txt`)
- `AudioForge.Streaming` — radio/HLS: `IcyStream`, `RadioStream`, `FfmpegStream`

## Decode backends

- Engine-native: WAV, FLAC (PureFlac), OGG Vorbis (NVorbis), MP3 (NLayer,
  files + live via ChunkedMp3Decoder), AAC/HE-AAC/AAC+ ADTS (FAAD2 in-process)
- ffmpeg subprocess: Opus, WavPack, Musepack, TTA, APE, HLS, non-ADTS radio
- Media Foundation: .m4a/.mp4 AAC, WMA, ALAC (OS decoder — last resort)
- Not implemented: DSD (needs libdsd2pcm)

## Verify

- `dotnet build AudioForge.SoundEngine.slnx`
- Scratch harnesses in `C:\temp\` (radio-verify, faad-probe, etc.)
