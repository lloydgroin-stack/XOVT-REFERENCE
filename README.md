# XOVT // REFERENCE

**Precision reconstruction. Intelligent adaptation. Real-time tracker playback.**

XOVT REFERENCE is a browser-based audiophile MOD player that combines classic tracker playback with modern digital signal processing. Its goal is to reconstruct the original sample data and musical events as accurately as practical while maintaining uninterrupted real-time playback.

Built entirely in HTML and JavaScript, it runs offline in a single file with no external libraries, installation, or full-song pre-rendering.

**Current release:** v0.7 — Adaptive Audiophile Engine

## Features

- Adaptive Kaiser-windowed sinc reconstruction with up to 1,024 taps, 256 fractional phases, and up to 4,096 cutoff bins.
- Fractional tracker-event timing and selective BLEP/BLAMP correction of waveform and slope discontinuities.
- Float64 stereo mixing, native-rate Float32 output, and adjustable mix headroom.
- Automatic Audiophile quality selection with live buffer monitoring and smooth filter transitions.
- Paula-inspired Amiga playback with PAL/NTSC clock options and module-controlled LED filtering.
- Optional headphone crossfeed, stereo separation, three-band parametric EQ, and output trim.
- Estimated true-peak monitoring, clipping telemetry, and exportable JSON playback diagnostics.
- Multi-file playlist, automatic track advancement, scrolling tracker display, seeking, and pause/resume.
- Dedicated Web Worker rendering and bounded audio buffering.
- Built-in integrity and DSP tests, plus a synthetic test MOD.

## Playback presets

| Preset | Audio engine |
| --- | --- |
| **Amiga500** | Paula-inspired DAC, approximate A500 analog filtering, 4× oversampling. |
| **Amiga1200** | Paula-inspired DAC, approximate A1200 filtering, 4× oversampling. |
| **Normal** | 128-tap Kaiser reconstruction with ±64-frame BLEP/BLAMP correction. |
| **Audiophile** | Adaptive 64–1,024-tap precision reconstruction with ±96-frame BLEP/BLAMP correction. |

Audiophile mode monitors actual rendering speed and scheduled audio reserve. When necessary, it reduces filter length one step at a time (1,024 → 512 → 256 → 128 → 64 taps), reports the adjustment, and crossfades between filters over 5 ms without intentionally restarting the tracker sequencer. Automatic upward switching during playback is not enabled in v0.7.

## Getting started

**[Play the live demo](https://lloydgroin-stack.github.io/XOVT-REFERENCE/XOVT-REFERENCE-v0.7.html).** No MOD file needed: choose **Settings → Load synthetic test MOD**, select **Audiophile**, and press **Play**.

1. Download [XOVT-REFERENCE-v0.7.html](XOVT-REFERENCE-v0.7.html) and open it in a modern browser.
2. Select **Load MODs** and choose one or more local `.mod` files.
3. Select a playback preset and press **Play**.
4. For diagnostics or headphone processing, open **Settings**.

No build step or server is required. The player has been exercised on desktop Chromium and an iPhone 15 Pro. Browser and operating-system audio behavior may vary.

## Research and development

XOVT began as a conventional interpolated MOD player and evolved through a series of controlled DSP experiments:

| Release | Milestone |
| --- | --- |
| v0.1 | Streaming tracker playback and effect processing. |
| v0.2 | Adaptive Kaiser sinc reconstruction. |
| v0.3 | Oversampling and FIR decimation. |
| v0.4 | Paula-inspired hardware sound profiles. |
| v0.5 | Listening DSP and signal monitoring. |
| LAB v0.6–v0.6.4 | Mathematical reconstruction references, event correction, convergence tests, and quality selection research. |
| v0.7 | Integrated event-aware reconstruction and live adaptive playback. |

The laboratory experiments indicated that long native-rate reconstruction filters and selective event correction could offer a better accuracy/performance trade-off than brute-force oversampling on the tested signals. XOVT LAB remains a separate research application.

## Measured results

The first v0.7 iPhone playback report, using `industrial-music.mod` at 48 kHz, recorded:

| Metric | Result |
| --- | ---: |
| Active reconstruction | 1,024 taps |
| Audio generated | 32.94 seconds |
| Effective rendering throughput | 3.40× real time |
| Measured audio blocks | 193 |
| Recorded underruns | 0 |
| Clipped samples | 0 |
| Automatic quality reductions | 0 |
| Estimated true peak | −1.88 dBTP |

The v0.7 engine passed 112 integrity checks at each of 44.1, 48, and 96 kHz in development testing. These results describe specific test conditions, not a guarantee of performance on all devices or modules.

## Compatibility and limitations

- Supports tagged 31-sample MOD files, including common ProTracker and multichannel signatures (up to 32 channels recognized). Other tracker formats and untagged 15-sample MODs are not supported.
- Amiga presets are hardware-inspired approximations, not cycle-accurate emulations.
- Reconstruction does not recover information lost in the original 8-bit samples. Mathematical comparisons do not establish audible superiority.
- True peak is an estimate, not a certified BS.1770 measurement. No automatic limiter or dither is applied.
- Long-duration thermal stability, broader multichannel compatibility, and automatic quality reduction under real mobile load require further validation.

## Contributing

Bug reports, compatibility findings, DSP research, and playback diagnostics are welcome. Include the browser, device, preset, MOD signature, and reproduction steps when reporting an issue. Share module files only when you have permission to distribute them.

## License

A software license has not yet been specified.

---

**XOVT // REFERENCE — Classic tracker music, reconstructed with care.**
