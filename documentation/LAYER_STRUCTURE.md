# Layer structure

Both pieces were built as layered files: one element per layer, grouped and named. The PSD source files are not part of this repository. Their structure is documented here.

## Ugly Christmas sweater

2000 × 2500 px, RGB, 8-bit. 10 pixel layers in 8 top-level items (first line = bottom of the stack).

```
01_BACKGROUND
02_SWEATER_BASE
03_KNITTED_TEXTURE
04_REINDEER_GROUP          REINDEER_LEFT, REINDEER_CENTER, REINDEER_RIGHT
05_CHRISTMAS_LIGHTS        one tangled wire, 81 bulbs
06_DECORATIONS
07_PATTERN_DETAILS
08_SHADOWS_AND_HIGHLIGHTS
```

![Sweater layers](../portfolio/assets/phase2_layers_overview.png)

## Holiday card

2000 × 2500 px, RGB, 8-bit. The layers that make up the published card, in 12 top-level items (first line = bottom of the stack):

```
01_NIGHT_SKY                   SKY, AURORA, MOON_AND_STARS, MOUNTAINS
02_SNOWY_VILLAGE               VILLAGE_FAR, SNOW_GROUND, VILLAGE_NEAR
03_FESTIVE_GLOW
04_PORTRAIT_AREA               PORTRAIT_BACKDROP, SNOWFLAKE_EMBLEM
05_PORTRAIT_FRAME
06_FLYING_GIFTS_AND_ORNAMENTS  OVERSIZED_ORNAMENTS, FLYING_PRESENTS
07_REINDEER_GROUP              REINDEER_LEFT, REINDEER_CENTER, REINDEER_RIGHT
08_TANGLED_LIGHTS              LIGHTS_TOP_GARLAND, LIGHTS_FRAME_WRAP, LIGHTS_ANTLERS
09_FOREGROUND_SNOWDRIFT
10_TYPOGRAPHY                  TITLE, TAGLINE, GREETING_RIBBON, GREETING_TEXT
11_FALLING_SNOW
12_VIGNETTE
```

`SNOWFLAKE_EMBLEM` was drawn last and composited into the finished card. The other names are the layer names of the source file.

![Card layers](../portfolio/assets/card_layers_sheet.png)

## Notes

- psd-tools cannot create live type layers, so all lettering is rendered into its own pixel layers (`TITLE`, `TAGLINE`, `GREETING_TEXT`).
- Lettering uses Impact (title and greeting), Arial Black (tagline), and Arial Bold and Consolas Bold (labels and the gift bill). The fonts themselves are not included.
