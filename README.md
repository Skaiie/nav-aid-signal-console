# NAV-AID · Signal Console

An interactive, single-file web console for the signal chain of a **Fourier-analysis-based multimodal navigation aid** (ESP32-P4 host + K230 vision module).

**Live page:** https://sun11111943.github.io/nav-aid-signal-console/

## What is inside

| Tab | Content |
| --- | --- |
| **Speech chain** | Waveform, magnitude and wrapped phase of one 25 ms vowel frame; pitch / formant / SNR / window / FFT-length sliders; window main-lobe vs sidelobe measurement; 20-channel mel filter bank; 13 MFCC; 60 ms utterance budget; accept-reject gate. |
| **Vision chain** | Corridor frame with paving-mask and obstacle heads; 64 × 64 2-D FFT of the paving pattern with the input thumbnail; offset tracking (raw vs EMA); three-level A/B/C fusion. |
| **Budget & ports** | Module/bus/parameter table, design budgets, failure drills, and an end-to-end two-lane signal-chain diagram. |

## Important

All waveforms, spectra and cepstra are **synthesised and computed live in the browser** (radix-2 FFT, resonator vowel model, mel filter bank, DCT-II). They demonstrate the *method* — why N = 512, why Hann, why 20 mel bands, why c1–c12, why three fusion levels. Timings are **design budgets, not bench measurements**; there is no field-trial accuracy claim here.

## Run locally

No build step, no dependencies, no network calls:

```bash
open docs/index.html      # macOS
xdg-open docs/index.html  # Linux
```

## GitHub Pages

Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/docs`.
