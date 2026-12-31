# Development Approach

[Back to README](../README.md)

## Who did what

| Role | Responsibility |
|---|---|
| Me, project lead and QA | Vision, ideas for tools and features, workflow and creative direction, testing in the application and in Cubase, issue documentation, final decisions |
| ChatGPT | Discussion of architecture, review of findings, planning |
| Claude Code | Source code, automated tests, technical investigations, engineering documentation |

## How a feature is developed

```mermaid
flowchart LR
    A[Observed problem] --> B[Investigate and measure]
    B --> C[Written proposal]
    C --> D{My review}
    D -- Revise --> B
    D -- Approve --> E[Implement]
    E --> F[Automated checks]
    F --> G[Listening and Cubase tests]
    G -- Problem found --> B
    G -- Accepted --> H[Document and close]
```

Three habits have shaped the project:

- **Agree on the design first.** Larger changes begin with a written proposal that covers alternatives, risks and how the result will be tested.
- **Measure before optimizing.** Several assumed causes turned out to be wrong once they were measured.
- **Write down what failed.** Rejected ideas are recorded with the reason, so they are not repeated by accident.

## Testing and validation

A clean build or a passing automated test is treated as necessary, not sufficient. Features are checked at several levels:

1. **Exactness.** Settings at zero must leave the audio unchanged. Repeated runs must give identical results.
2. **Regression.** New work must not change the output of existing stages.
3. **Reference comparison.** For the more complex features, the C++ output is compared with a separate Python model.
4. **Real use.** Prepared audio is tested with Cubase's own hitpoint detection and compared with markers I placed by hand.
5. **Listening.** I compare original and processed versions by ear.

### Selected results

| Feature | Result in Cubase |
|---|---|
| Quiet Attacks | On one snare recording, detected ghost notes rose from 44 to 49 of 54, with no previously detected hits lost |
| Bleed Reduction | On three snare recordings, unwanted markers fell by 23 to 27 percent. All strong hits were kept, and 5 of 148 ghost notes were lost |

These are small tests on a limited set of recordings, with each feature tested on its own. The Bleed Reduction recordings were also used during its development, so independent validation is still needed.

## Case study: when passing tests was not enough

The first version of Bleed Reduction lowered the whole signal whenever it recognized bleed. It performed well in offline measurements, including on a recording that had not been used during development.

It then failed in real use. At full strength it produced audible pumping, and several ghost notes became hard to hear. Cubase testing also confirmed that the processing created new false markers at the edges of its own volume changes.

I rejected that version. The investigation that followed found that it was cutting much deeper than the bleed actually stood out, which pulled down the background sound many times per second.

A series of prototypes was then tested by ear and in Cubase, with the expected results written down in advance for the later rounds. The selected version acts only on low frequencies and only on what rises above the surrounding sound. One alternative removed more unwanted markers but damaged real ghost notes, so the gentler option was chosen.

The lesson was that an offline score is useful for narrowing down ideas, but it cannot replace listening and testing in the actual workflow.

## Case study: a slowdown that was not a regression

In October 2026 the application suddenly felt much slower. An investigation found three genuine weaknesses, but none explained the delay on the files in question.

The actual cause was simple. I had been opening a debug build through a second taskbar shortcut. The optimized build performed normally.

The investigation was still useful. One of the three weaknesses, a misleading progress label, has been fixed. The other two are documented for later work.

## Milestones

| Period in 2026 | Work |
|---|---|
| July | Project foundation, waveform display, first three preparation controls, export |
| August | Progressive processing, interactive preview, DAW capture, diagnostic tools, interface restyling |
| September | Sustain Reduction, presets, caching and parallel processing, Peak Protection, Quiet Attacks |
| October | Bleed Reduction: first version rejected, redesigned version implemented and accepted in listening tests |
| November | Bar-aligned capture, first test version of drag to DAW |

## What I have learned

- A clear definition of the problem matters more than the number of features. This tool prepares audio for detection. It does not try to replace the DAW.
- Useful feedback is specific. "The waveform jumps back to an older state" leads to a solution much faster than "it feels wrong."
- When working with AI tools, the important questions are what evidence supports a claim and how it can be tested.
- Deciding not to use a result, even after significant work, is part of building something reliable.
