# Process

REINDEER APOCALYPSE was made over 6–7 December 2026 in gated phases. Each phase ended with a written report and an approval step before the next one started.

| Stage | Work | Result |
|---|---|---|
| Set-up | Audit of the tools; project-local Python environment; a test PSD with groups | A code-drawn pipeline: psd-tools can write grouped pixel layers |
| Sweater | The ugly Christmas sweater | 10 pixel layers in 8 items; 81-bulb light strand; approved |
| Card draft | First full card, then a written self-audit | Scored 5/10 with 16 issues listed |
| Revision 01 | Full re-layout of the card | Frame opening +18 %, ribbon moved to the bottom; scored 7/10; approved |
| Final | Snowflake emblem in the frame; export and verification | PSD composites within 2/255 of the PNGs; earlier files unchanged |

## Working rules

- Nothing was overwritten. Each revision got a new file name, and replaced versions were kept as rollback copies.
- Every phase hashed the existing files (SHA-256) before and after, to prove that approved work did not change.
- Layouts were checked by measurement: overlaps, positions, colour differences and text strings, not by eye alone.

## Pipeline

1. **Draw.** Each element is drawn with Python, Pillow and numpy at twice the final size and scaled down for clean edges.
2. **Layer.** Every element is saved as its own full-canvas transparent PNG with a descriptive name.
3. **Assemble.** psd-tools writes the layers into named groups in an RGB, 8-bit PSD.
4. **Verify.** The PSD is reopened. Its composite, layer list, positions and visibility are compared with the PNG and the brief.
5. **Export.** Approved files are copied byte for byte to the export folders.

## The snowflake emblem

The gold snowflake in the card's frame is drawn in code:

- six arms with three pairs of branches each, and diamond tips;
- a gold gradient with a light bevel, a thin dark outline and a soft warm glow;
- the card's own falling-snow layer laid back over it.

Pixels changed only within the gold frame. Every pixel outside it matches the approved card exactly.

## Tools

- Python 3.15.2, Pillow 13.0.0, numpy 2.5.5, psd-tools 1.27.0.
- Claude, an AI coding assistant, wrote the scripts under the author's art direction and approvals.
- Not used: Adobe Photoshop, Nano Banana, or any image-generation model.
