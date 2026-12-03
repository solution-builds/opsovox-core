# opsovox-core

Format-agnostic media primitives for Opsovox: decoding, loudness measurement,
noise profiling, filters, STFT, resampling and WAV output.

```rust
use opsovox_core::loudness::LoudnessMeter;
use opsovox_core::test_signals::{sine, SPEC_MONO_48K};

let tone = sine(SPEC_MONO_48K, 1_000.0, 0.5, 2.0);
let summary = LoudnessMeter::measure(&tone)?;
println!("{:?} LUFS", summary.integrated_lufs);
# Ok::<(), opsovox_core::CoreError>(())
```

This crate holds the parts that are not specific to any one Opsovox product,
and not specific to audio where being general costs nothing. Its types speak of
*media*, *samples* and *specs*, not of podcasts or voice: the audio track of an
MP4 goes through the same `Decoder`, the same `LoudnessMeter` and the same
filters as a WAV of a podcast.

It is consumed by:

- [`opsovox-audio`](https://github.com/solution-builds/opsovox-audio) — one-pass
  audio clean-up and format conversion.
- `opsovox-video` — in progress.

Both depend on it by relative path while the three repositories are co-developed
locally; that becomes a version dependency once the API is stable and this crate
is published.

## Modules

| Module | What it is |
| --- | --- |
| `buffer` | `AudioSpec` and `SampleBuffer`: interleaved f32 PCM and the rate, channel count and duration that describe it. |
| `decode` | The `Decoder` trait and `SymphoniaDecoder`: a container on disk to a `SampleBuffer`. WAV, MP3, AAC/MP4, FLAC, Ogg Vorbis. |
| `encode` | WAV reading and writing, in 16-bit, 24-bit and 32-bit float. |
| `loudness` | `LoudnessMeter`: integrated and momentary loudness to ITU-R BS.1770. |
| `noise` | `NoiseProfileBuilder`: a recording's noise floor, per bin, or nothing if it never reaches one. |
| `filter` | `Biquad` and `FilterChain`, with Butterworth Q values. |
| `stft` | `Stft`: Hann-window analysis and weighted overlap-add synthesis. |
| `resample` | Rate conversion, and `resample_if_needed` for when it may be a no-op. |
| `test_signals` | Synthetic sines, white noise and clipped tones, so tests and examples need no fixture files. |
| `error` | `CoreError` and the crate's `Result`. |

## What is actually implemented

Written from the specifications rather than wrapped around a crate:

- **ITU-R BS.1770 loudness.** K-weighting as two biquad sections — the
  head-shadow high shelf and the RLB high-pass — reproducing the
  recommendation's published 48 kHz coefficients exactly, mean square over
  400 ms blocks at 75% overlap, and the two-stage gate: a −70 LUFS absolute
  floor then a −10 LU relative gate.
- **Noise profiling.** Short windows ranked by energy, the quietest fraction
  kept as noise, adjacent keepers merged. Material that never drops to its floor
  yields no profile and says so, instead of inventing one.
- **STFT.** A Hann window at 75% overlap with weighted overlap-add, so a
  round trip through the frequency domain and back is transparent.

### Limits, stated plainly

- **WAV is the only output format.** Input decoding is as wide as symphonia.
- **Loudness is integrated and momentary only.** Short-term (3 s) loudness,
  loudness range (LRA) and oversampled true peak are not implemented; the peak
  this crate reports is a sample peak.
- **No conformance suite.** The BS.1770 implementation is checked against the
  published coefficients and the 1 kHz anchor tone, not against the EBU
  compliance vectors.

## Build and test

```bash
cargo build            # or --release
cargo test             # no fixture files needed
cargo clippy --all-targets
cargo fmt
```

To write a deliberately messy WAV to work on:

```bash
cargo run --example make_test_wav -- /tmp/messy.wav
```

## Licence

Dual-licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option.
