# Transient-Hitpoints Engine

A Windows audio tool that prepares difficult recordings so their attacks are easier to see, and easier for a digital audio workstation (DAW) to detect. It runs as a VST3 plugin and as a standalone application, and is built with C++20 and JUCE.

> This repository serves as a public overview of the project and its development. The application's source code and proprietary implementation are maintained privately.

![The editor in Overlay view, with the original signal in blue and the prepared signal in orange](screenshots/overlay-view.png)

*Overlay view on a synthetic drum demo. Blue is the original recording and orange is the prepared version. Low-frequency kick bleed between the snare hits is reduced, while the quiet snare hits stand out more clearly.*

## The problem

Audio editors such as Steinberg Cubase can place markers, called hitpoints, at the start of each note or drum hit. Those markers are used for slicing, timing correction and quantizing.

This works well on clean material. It is much less reliable on:

- distorted guitars, where sustain hides the start of each note;
- snare tracks with soft "ghost" notes that sit far below the main hits;
- drum microphones that also pick up the kick, toms and cymbals.

In those cases the software marks the wrong places or misses real notes, and the editor has to correct them by hand.

## Motivation

I started this project to reduce that manual correction. I did not want to replace the DAW's own detector. The idea was to give it, and the person editing, a clearer signal to work from.

The tool creates a separate *prepared* copy of the recording in which the attacks are more distinct. The copy is a guide for detection and editing. The original recording is never modified.

## Before and after in Cubase

These two images show the same guitar passage in Cubase's Sample Editor, taken with an early version of the tool in July 2026. The vertical lines are hitpoints placed by Cubase.

**Original recording**

![Original guitar waveform in Cubase with hitpoints that do not follow the visible note starts](screenshots/cubase-hitpoints-before.png)

**Prepared copy**

![Prepared guitar waveform in Cubase with clearly separated notes and hitpoints near their starts](screenshots/cubase-hitpoints-after.png)

This is one illustrative example, not a controlled measurement. Measured results are described in [Development Approach](docs/DEVELOPMENT_APPROACH.md#testing-and-validation).

## Key features

- **Six preparation controls named after intentions.** Bass Reduction, Transient Focus, Attack Enhancement, Quiet Attacks, Sustain Reduction and Bleed Reduction each address a specific reason that attacks get lost.
- **Direct comparison.** Original, Prepared, Overlay and Difference views show exactly what changed.
- **Responsive on long files.** An approximate preview follows the slider while the exact result is calculated in the background. Only the exact result can be exported.
- **Capture from the DAW.** Auto Capture records audio passing through the plugin and lines it up with the bar where playback started.
- **Safe output.** Output Gain and Peak Protection keep exported peaks under control and show where protection is active.
- **Presets and export.** Settings can be saved per type of source, and the prepared audio exported as a mono or stereo WAV file.

See [Features](docs/FEATURES.md) for details, including which parts are still being tested.

| Original view | Prepared view |
|---|---|
| ![Original view of the drum demo with visible kick bleed between snare hits](screenshots/original-view.png) | ![Prepared view of the same passage with the bleed reduced](screenshots/prepared-view.png) |

| Hitpoint markers | Peak Protection |
|---|---|
| ![Prepared view with markers at detected attacks](screenshots/hitpoint-markers.png) | ![Prepared view with protected peaks highlighted](screenshots/peak-protection.png) |

*Application images show the current development interface, rendered from the real editor with synthetic audio. The small buttons in the top right corner are temporary diagnostic tools.*

## Technical overview

| Area | Approach |
|---|---|
| Language and framework | C++20, JUCE 9 |
| Formats | VST3 plugin and standalone application, Windows x64 |
| Processing | Offline, non-destructive preparation on background threads |
| Performance | Staged caching, parallel channel processing, cancellable work |
| Research and analysis | Python (NumPy, SciPy) reference models and measurement scripts |
| Host used for validation | Steinberg Cubase |

```mermaid
flowchart LR
    A[Audio file or DAW capture] --> B[Original, never modified]
    B --> C[Preparation pipeline]
    C --> D[Prepared audio]
    B --> E[Waveform comparison]
    D --> E
    D --> F[Output gain and peak protection]
    F --> G[Export]
    G --> H[Hitpoint detection and editing in the DAW]
```

The [Technical Overview](docs/TECHNICAL_OVERVIEW.md) covers the architecture and the main engineering challenges.

## My role

I am the project lead. The vision for the application and the ideas behind its tools and features come from me, and I also handle quality assurance (QA).

**Project lead**

- Identified the problem and defined what the tool should and should not do.
- Came up with and shaped the tools, features and workflow.
- Set the creative and visual direction of the interface.
- Reviewed proposals, chose between approaches and directed the AI-assisted implementation.

**Quality assurance**

- Test the application and plugin extensively, both standalone and in Cubase, to find bugs and ways to improve the workflow.
- Document the issues I find, with screenshots and notes, so they can be investigated and followed up.
- Run listening tests and place manual reference markers to judge whether a feature really helps.
- Decide when a feature is ready, needs more work or should be rejected.

## AI-assisted development

This project was built in close collaboration with AI tools, and I want to be clear about how:

- **Claude Code** wrote the source code, the test tools and most of the engineering documentation, and ran technical investigations.
- **ChatGPT** acted as a sounding board for architecture, interpretation of results and planning.
- **I** led the project: the vision, the ideas for its tools and features, the product decisions, and the QA that determined whether each solution worked in practice.

The implementation was AI-assisted rather than hand-written by me. My primary contributions were domain expertise in audio engineering, product design, technical requirements, experimental validation, quality assurance and development direction. I remained responsible for evaluating the proposed solutions against real-world audio production requirements and determining which approaches were suitable for implementation. 

[Development Approach](docs/DEVELOPMENT_APPROACH.md) describes how we worked, including a feature that passed its automated tests but failed in real use.

## Development status

The application is functional and in active development (version 0.1.0). I use it privately, and it has already proven useful in my client work. It has not been publicly or commercially released.

- **Working:** all six preparation controls, comparison views, presets, output protection and export.
- **Still being tested or refined:** Bleed Reduction, Auto Capture and dragging audio directly into the DAW.
- **Planned, not implemented:** a visual redesign of the interface, alternative waveform views, and an investigation into processing separate sections with different settings.

## Documentation

- [Features](docs/FEATURES.md)
- [Technical Overview](docs/TECHNICAL_OVERVIEW.md)
- [Development Approach](docs/DEVELOPMENT_APPROACH.md)

## Source code availability

This is a documentation-only repository. It contains no source code, binaries or installers, and no license is granted to use or redistribute the application.

Cubase and VST are trademarks of Steinberg Media Technologies GmbH. JUCE is a trademark of its respective owner. This project is not affiliated with or endorsed by either company.
