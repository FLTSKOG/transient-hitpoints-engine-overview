# Technical Overview

[Back to README](../README.md)

This is a high-level description. Algorithms, tuning values and implementation details are intentionally left out.

## System structure

```mermaid
flowchart TB
    subgraph Input
        A1[File loading]
        A2[DAW capture]
    end
    subgraph Processing
        B[Original audio, read only]
        C[Exact preparation pipeline]
        D[Interactive preview]
    end
    subgraph Presentation
        E[Waveform data and drawing]
        F[Controls and presets]
    end
    G[Output gain, peak protection, export]

    A1 --> B
    A2 --> B
    B --> C
    B --> D
    F --> C
    F --> D
    C --> E
    D -. display only .-> E
    C --> G
```

The main design rule is a strict separation between what is *shown* and what is *exported*. The preview has no path to the export function, and export is only possible once a complete, exact result exists.

## Offline processing inside a plugin

Most audio plugins process sound in real time, one small block at a time. This one analyzes and prepares a whole recording on background threads, because decisions such as "is this a soft hit or a decaying tail?" depend on context before and after each moment.

The plugin passes live audio through unchanged. The real-time audio thread only has to hand captured audio to a background worker, without waiting on memory allocation, locks or files.

## Engineering challenges

### Keeping a long waveform responsive

**Problem:** On recordings several minutes long, moving a slider produced a display that lagged and mixed old and new results.

**Solution:** The work was split into two paths. A lightweight preview follows the slider, and the exact pipeline catches up afterward. The display also tracks which result each region came from, so a newer region is never overwritten by an older one. For two of the controls, the preview was later limited to the visible part of the waveform.

**Trade-off:** The preview is less accurate on dense material and less responsive when fully zoomed out.

### Avoiding repeated work

**Problem:** A small change to one control took several seconds. Profiling showed that the individual processing steps were mostly fast. The delay came from repeating unchanged work, and from using a single thread.

**Solution:** The pipeline now stores results between stages and reruns only what a change affects. Stereo channels are processed in parallel.

| Test on multi-minute stereo recordings | Before | After |
|---|---|---|
| Full recalculation | about 4.6 s | about 2.5 to 2.8 s |
| Moving one control | about 4.6 s | about 0.5 to 1.5 s |

These figures were measured on one development computer in September 2026, before the two newest controls were added.

**Verification:** A cache error in audio software may not crash. It can quietly produce the wrong sound. Cached results were therefore compared with fresh calculations and had to match exactly, bit for bit. Those checks caught a real error in which one analysis step was reading already processed audio.

**Trade-off:** Caching used roughly 280 to 390 MB on the long test files. The memory is released when the audio is cleared or replaced.

### Controlling peaks without flattening attacks

**Problem:** Emphasized attacks could exceed full scale, but a conventional limiter would have weakened the attacks the tool is meant to preserve.

**Solution:** Several methods were compared on real recordings. The chosen approach adjusts only the brief moments that exceed the limit and treats both stereo channels equally, with a final safety stage.

### Reducing bleed from a single microphone

**Problem:** Kick bleed and the body of a snare drum share some of the same frequency range. In a single recording, a soft snare hit played together with a kick can be almost indistinguishable from bleed.

**Solution:** The final design is conservative. It protects hits that are not classified as bleed and accepts that some bleed will remain. The first design was more aggressive and was rejected after listening tests, as described in [Development Approach](DEVELOPMENT_APPROACH.md#case-study-when-passing-tests-was-not-enough).

## Technology

| Purpose | Tools |
|---|---|
| Application, interface and audio processing | C++20, JUCE 9 |
| Build | Projucer, Visual Studio and MSBuild |
| Plugin format | VST3 |
| Prototypes, reference models and analysis | Python, NumPy, SciPy |
| Version control | Git |

## Known limitations

- Windows is the only platform that has been built and tested.
- Cubase is the only DAW used for validation.
- Quiet Attacks can take much longer on recordings containing long stretches of digital silence. The cause has been identified, but the fix is not yet implemented.
- The interface still contains diagnostic controls, and some elements overlap at small window sizes.
