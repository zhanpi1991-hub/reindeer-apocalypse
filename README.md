# REINDEER APOCALYPSE

**Santa lost control. The reindeer took over.**

An ugly Christmas sweater and a holiday card, drawn entirely in code with Python, Pillow and psd-tools, and built as layered PSD files.

Author: [zhanpi1991-hub](https://github.com/zhanpi1991-hub)

| Ugly Christmas sweater | Holiday card |
|---|---|
| ![Ugly Christmas sweater](artwork/01_Ugly_Sweater.png) | ![Holiday card](artwork/02_Holiday_Card_Public.png) |

📄 **[Read the full case study (PDF, 14 pages)](portfolio/REINDEER_APOCALYPSE_Case_Study.pdf)**, also available as [Markdown](portfolio/REINDEER_APOCALYPSE_Case_Study.md).

## About the project

REINDEER APOCALYPSE is a self-initiated holiday design project. Three googly-eyed reindeer have taken over Christmas. They star on a deliberately over-the-top ugly Christmas sweater, and again on a holiday card built around an ornate gold frame with a snowflake emblem.

## Creative concept and visual direction

- **Story:** Santa has lost control, and the reindeer are running Christmas. It is a cheerful disaster, not a dark one.
- **Characters:** The Maniac, The One Who Saw the Bill, and The Hat Thief, each with a distinct face and attitude.
- **Running jokes:** Santa's gift bill ("TOTAL DUE: $9,999,999,999.99", stamped PAST DUE), a stolen Santa hat, and one strand of lights tangled around every antler.
- **Style:** "Maximum Chaos" in Christmas red, neon green, white and gold, held together by one rendering language: felt-appliqué characters with thick outlines, knitted texture, glossy ornaments and warm glows.

| | | |
|---|---|---|
| ![The Maniac](portfolio/assets/character_reindeer_left.png) | ![The One Who Saw the Bill](portfolio/assets/character_reindeer_center.png) | ![The Hat Thief](portfolio/assets/character_reindeer_right.png) |

## Design and production process

The work ran in gated phases, and each one ended with a written report and an approval step:

1. **Set-up:** a tool audit and a project-local Python environment.
2. **The sweater:** 10 pixel layers, with 81 bulbs on one tangled wire.
3. **The card draft:** a written self-audit scored it 5/10 and listed 16 issues.
4. **Revision 01:** a full re-layout, with the frame opening enlarged 18 %. It scored 7/10 and was approved.
5. **Final:** a gold snowflake emblem in the frame, then export and verification.

| Draft | Revision 01 | Final |
|---|---|---|
| ![Draft](portfolio/assets/02_Holiday_Card_Draft.png) | ![Revision 01](portfolio/assets/02_Holiday_Card_Revision_01.png) | ![Final](artwork/02_Holiday_Card_Public.png) |

More detail: [documentation/PROCESS.md](documentation/PROCESS.md) and [documentation/LAYER_STRUCTURE.md](documentation/LAYER_STRUCTURE.md).

## Technical workflow

- **Draw:** every element is drawn procedurally with **Python**, **Pillow** and **numpy**, at twice the size and scaled down for clean edges.
- **Layer:** each element is saved as its own transparent, full-canvas PNG.
- **Assemble:** **psd-tools** writes named groups and pixel layers into an RGB 8-bit PSD.
- **Verify:** each PSD is reopened and compared with the exported PNG (within 2/255 per channel). File hashes confirm that approved work never changed.
- **AI assistance:** the scripts were written with **Claude**, an AI coding assistant, under the author's art direction and phase-by-phase approvals.

### What was not used

The artwork was produced programmatically. It was **not** drawn in Adobe Photoshop, and it was **not** generated with Nano Banana or any other image-generation model. The layered PSD files were written by psd-tools and have not been opened in Adobe Photoshop itself.

Versions used: Python 3.15.2, Pillow 13.0.0, numpy 2.5.5, psd-tools 1.27.0.

## Repository contents

```
artwork/        final sweater and card PNGs (2000 × 2500 px)
portfolio/      case study (PDF and Markdown) and the images it uses
documentation/  process and layer-structure notes
```

The generator scripts and the layered PSD source files are not included.

## Limitations

- **Text layers:** psd-tools cannot create live type layers, so all lettering is rendered as pixels.
- **PDF text:** the case study PDF is made of full-page images, so its text cannot be selected. The Markdown version has the same text.
- **Resolution:** the artwork is 2000 × 2500 px, about 6.7 × 8.3 in at 300 dpi.
- **Photoshop:** the PSD files have only been checked with psd-tools, not in Adobe Photoshop itself.

## Lessons learned

- Code can carry a whole illustration pipeline, but only with strict naming and one element per layer.
- An honest written self-audit is the fastest route to a better revision.
- Measuring overlaps, colour casts and stray pixels catches problems the eye misses.
- Fix the layout before the details: moving one ribbon solved several problems at once.
- Saying exactly which tools were and were not used makes the work easier to trust.

## License

All rights reserved. See [LICENSE](LICENSE).
