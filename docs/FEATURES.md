# Features

[Back to README](../README.md)

This page describes what is implemented today, what is still being tested, and what is only planned.

## Typical workflow

1. Load an audio file, or capture audio from the DAW.
2. Adjust the preparation controls while watching the waveform.
3. Compare the original and prepared versions.
4. Export the prepared copy and import it into the DAW.
5. Run hitpoint detection on the prepared copy and use the result to edit the original recording.

## Preparation controls

Each control runs from 0 to 100 percent and is named after what the user wants to achieve, not the signal processing behind it. With every control at zero, the prepared audio is identical to the original.

| Control | What it is for |
|---|---|
| Bass Reduction | Lowers low-frequency energy that hides or competes with attacks |
| Transient Focus | Emphasizes the frequency range where attacks are easiest to recognize |
| Attack Enhancement | Makes the start of each note more prominent |
| Quiet Attacks | Raises soft hits, such as snare ghost notes, without raising the loud ones |
| Sustain Reduction | Lowers the sound between attacks so that notes separate visually |
| Bleed Reduction | Lowers kick drum bleed in snare recordings |

### Bleed Reduction: current limits

Bleed Reduction is the newest control and is deliberately still open for changes.

- It is designed for snare tracks only.
- A soft snare hit played at the same moment as a kick can lose some of its body.
- Only the 0 and 100 percent settings have been validated so far.

## Waveform views

- **Original and Prepared:** switch between the two versions at the same position and zoom level.
- **Overlay:** both versions on top of each other.
- **Difference:** shows what the processing changed.
- **Hitpoints:** the application's own markers, as a visual aid. The DAW's detector remains the one that matters in the workflow.
- Horizontal and vertical zoom, scrolling, and playback of the loaded audio in the standalone version.

![Hitpoint markers on the prepared waveform](../screenshots/hitpoint-markers.png)

## Interactive preview

Exact processing of a long recording takes longer than a slider movement. While Bass Reduction, Transient Focus or Attack Enhancement is being dragged, the application shows a fast approximation, then replaces it with the exact result.

The preview is only a display aid and can never be exported. On very dense material it can differ visibly from the final result, which is a known limitation.

## Output Gain and Peak Protection

Enhancing attacks can push peaks above full scale. Peak Protection lowers only the short moments that exceed the limit and leaves the rest of the signal alone. The interface shows the resulting peak level and highlights the protected parts of the waveform.

![Protected peaks highlighted in the waveform](../screenshots/peak-protection.png)

## Presets

Different sources need different settings, so users can save, load and delete their own presets. Loading a preset changes the processing settings but does not switch the current view. That behavior was corrected after real use showed that an unexpected view change was confusing.

## Getting audio in and out

| Function | Status |
|---|---|
| Load by file dialog or drag and drop | Working |
| Export as mono or stereo 32-bit float WAV | Working |
| Auto Capture from the DAW | Working, with one verification round outstanding. Captures start on a bar line, which has been confirmed in Cubase |
| Drag prepared audio directly into the DAW | Early test version. Works in Cubase, but preparation in advance, file cleanup and a mono option are not built yet |

## Planned or under consideration

None of the following is implemented:

- a visual redesign of the interface;
- selectable waveform display styles;
- different settings for different sections of one recording, exported as a single file;
- starting points tailored to instrument types.

A real-time effect version was considered. It would be a separate product, because parts of this tool need to analyze the whole recording before processing it.
