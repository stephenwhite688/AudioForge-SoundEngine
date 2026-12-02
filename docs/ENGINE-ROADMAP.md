# AudioForge Engine — Forensic Roadmap

Consolidated work programme for taking the engine from "music-player grade"
to "forensic-court-grade". Sources: engine audit deferred items, ClarityForge
spec v2, and the exceed-CEDAR enhancement specifications.

Legend: **[DONE]** shipped · **[NOW]** active work · **[NEXT]** queued ·
**[LATER]** long-horizon

---

## Track A — Cryptographic Provenance & Audit Trail **[DONE]**

Bit-level integrity proof for court (UK FSR codes, SWGDE, ISO 17025).

- SHA-3 / BLAKE3 frame-hashing pipeline at WASAPI/HLS ingestion boundary
- Append-only, hash-chained parameter mutation log: every node add, param
  change, bypass event — timestamped and hashed
- Prove raw capture was never altered; reproduce processed output bit-for-bit
- Deterministic seeds captured (incl. TPDF dither RNG state)

## Track B — Structural Debt Paydown **[PARTIAL — benchmarks done; consolidation pending]**

Race conditions and dropouts under multi-operator live monitoring.

- Unify processor abstractions: collapse `EffectBase`, `FilterBase`,
  `DSPNode`, `EngineNode` variants into one `IProcessorNode` contract with
  strict control-rate (UI/serialization) vs audio-rate (lock-free DSP)
  state separation
- Eliminate audio-thread locks & allocations: replace `AudioEngine.Process`
  global lock with RCU / double-buffered graph snapshots; SPSC/MPSC queues
  for `AudioDiagnostics` file I/O; pre-allocate scratch in graph compile
- Populate `AudioForge.Benchmarks`: block-time microbenchmarks, zero-alloc
  assertions on audio thread, worst-case latency spikes
- Resolve duplicate type names (`AudioBuffer`×2, `EngineNode`×2,
  `MixerNode`×2, `NodeGraph`×2, `AudioEngine`×2)

## Track C — Forensic Blockers **[DONE]**

The four gaps that block evidential work.

1. **N-channel bus** — `NChannelBusNode`, planar `float**` up to 64+ ch;
   forensic matrixing: N×M crosspoint routing with per-crosspoint
   gain/delay; delay-and-sum beamforming for surveillance arrays
2. **Pitch-locked time stretch** — WSOLA node first (preserves transients
   and formants at 0.5x–1.5x, superior for speech vs phase vocoder);
   multi-resolution phase vocoder later for 0.25x slowdown
3. **Deterministic state serialization** — versioned graph snapshots:
   topology + float params + seeds + CLAP/ONNX state chunks → canonical
   schema stamped with engine build hash; embed in export metadata so any
   exhibit reloads its exact chain
4. **File-format forensics + lossless encode** — `FileForensics` container
   inspector **[DONE — e618855]**; libFLAC chunked encoder for 16/24-bit
   archival; BWF `bext` writing; forensic XML/JSON chunks; extend
   inspection to AMR, G.711/G.729, CCTV MP4/MOV wrappers

## Track D — Beyond-CEDAR: Forensically Safe AI **[PARTIAL — residual bus + metrics done; heatmaps/enrolment pending]**

Counter the "black-box neural net invented words" courtroom attack.

- Confidence/hallucination heatmaps: residual analysis (input vs enhanced,
  frame-by-frame) rendered as spectrogram overlay — shows uncovered vs
  synthesized energy
- Residual/noise-only audition bus: solo `Input − Output` to catch
  over-processing (FSR/SWGDE requirement)
- Target speaker enrollment: analyst marks ~3 s → speaker embedding →
  real-time lock onto that voice only (beyond CEDAR's blind separation)

## Track E — Beyond-CEDAR: Tamper & Authenticity Forensics **[DONE]**

Prove authenticity *before* cleaning — CEDAR can't do this at all.

- **ENF grid timestamping**: PLL / chirp-Z around 50/60 Hz, match hum
  fluctuations against national grid logs → exact date/time/grid proof;
  phase discontinuity exposes splices (appears in two specs — merged here)
- Deepfake/voice-clone detection: sub-band phase coherence, vocoder
  artifacts, micro-breath patterns
- Double-compression forensics: MDCT coefficient histograms + frame-boundary
  alignment → detect decode→edit→re-encode even with wiped metadata
- Container/hex auditing: MP4 atoms, WAV chunks, CCTV headers — mismatched
  timestamps, "Lavf/Audacity" signatures in "raw" evidence, dropped frames
- Micro-edit/splice detection: sliding-window noise-floor variance + HF
  phase coherence → single-sample-level cut detection

## Track F — Advanced Deterministic DSP **[PARTIAL — MVDR/WPE/BWext/comb done; CQT retouching pending]**

Outclass CEDAR's core algorithms with modern math, zero GPU.

- **Multi-resolution / Constant-Q spectral retouching** — CQT analyzer **[DONE]** + CQT-guided tone-notch processor **[DONE]**; full multi-res STFT retouching pending — CQT or
  multi-res STFT: surgical transient clicks AND narrow LF hum in one view
  without smearing formants (beats Retouch's fixed-window trade-off)
- **Adaptive beamforming** — MVDR / GSC on the N-channel bus: steer a
  listening cone to a target, deep nulls on interferers (Eigen/MKL CPU)
- **WPE blind de-reverberation** — weighted prediction error, statistical
  linear prediction, realtime on one core, no neural net
- **Bandwidth extension** — spectral folding / harmonic generation to
  reconstruct missing fundamentals & consonants on telecom intercepts
  (<300 Hz, >3.4 kHz) — deterministic, no hallucination risk
- **Adaptive comb/harmonic tracking** — pitch-locked comb filter strips
  20+ harmonics of non-stationary hum (revving engines, generators,
  fluctuating mains) — upgrade over static notches

## Track G — Analyst Workflow & Court Compliance **[PARTIAL — event index/hypothesis runner/STOI/dossier done; phonetic search/redaction pending]**

- Phonetic & acoustic event indexing — search hours of audio for words,
  names, gunshots, glass, engines, sirens without transcription
- Multi-pass hypothesis forking — branch ProcessingGraph A/B/C, seamless
  toggle, no state loss (vs CEDAR's linear undo)
- Objective metrics — STOI / PESQ / SNR deltas auto-embedded in reports
- Lock-free multi-branch A/B/C — 4–6 chains simultaneously, instant
  switch, zero glitching (requires Track B + vectorized DSP)
- Whisper boost — multi-band upward compression + BS.1770 +
  Fletcher-Munson compensation for faint background voices
- One-click forensic dossier — tamper-evident PDF/HTML: BLAKE3/SHA-3
  hashes of exhibit + derivatives, signal-flow diagram with exact params
  and model hashes, before/after spectrograms, SNR/STOI deltas,
  plain-language methodology (ISO 17025 / UK FSR)
- Air-gapped operation + smartcard/YubiKey auth + role-based redaction
  (bystander voices muted/anonymised in court copies)

---

## Recommended sequence

1. **Track B** structural debt — everything else inherits its stability
2. **Track A** provenance — cheap to add early, compounds with every feature
3. **Track C** forensic blockers — N-channel, WSOLA, serialization,
   FLAC/BWF (FileForensics already done)
4. **Track E** file-level forensics — highest differentiation-per-effort
   (CPU-only, no ML needed)
5. **Track F** deterministic DSP — the algorithmic moat
6. **Track D/G** ML + UX + compliance — as models and UI mature
