# actuar.group brand system

The signature of actuar.group, the group behind Actuar, Toletus, Ediz, Pague.lá, FácilFit and Tickou, with its usage rules and every file ready to download.

`index.html` is the brand system page (in Portuguese), live at https://actuar-group.github.io/brand-system/.

## The idea

The group is the frame, the brands are the color. The signature is letters only, with no symbol, always in black or white. The dot between "actuar" and "group" is the only place that may take a color, and only when the group signs one of its brands.

## Structure

```
.
├── index.html      Brand system page
├── signature/      The signature: horizontal and stacked, on light and on dark
├── endorsement/    The signature with the dot in a brand's color
├── original/       The original drawing, kept for reference
└── ref/            Logos of sister brands, used only by the examples on the page
```

### signature/ · the signature

| File | Use |
|---|---|
| `actuar-group-on-light` | Horizontal, black letters, on light backgrounds. **Default.** |
| `actuar-group-on-dark` | Horizontal, white letters, on dark backgrounds. |
| `actuar-group-stacked-on-light` | Stacked, black letters. For squares, avatars and narrow columns. |
| `actuar-group-stacked-on-dark` | Stacked, white letters. |

SVG, PNG (transparent background) and PDF (outlined).

### endorsement/ · the dot in a brand's color

For "uma empresa actuar.group" next to a brand's logo. One file per brand, on light and on dark, in SVG and PNG.

| File | Dot |
|---|---|
| `actuar-group-actuar-on-light` / `-on-dark` | Actuar orange `#FB5423` |
| `actuar-group-toletus-on-light` / `-on-dark` | Toletus orange `#F04C23` |
| `actuar-group-ediz-on-light` / `-on-dark` | Ediz blue `#0D7BFF` |

### original/ · reference

`actuar-group-original-white.svg` is the drawing as published at https://actuar.group. In every other file the stroke of "group" was thickened from 0.96 to 1.86 units (on a height of 40) so it holds at small sizes.

## Colors

| Name | Hex | Use |
|---|---|---|
| Black | `#000000` | Letters on light, official dark background |
| White | `#FFFFFF` | Letters on dark, official light background |
| Graphite | `#292929` | Cards and frames on black |
| Gray | `#A6A6A6` | Supporting text on black |
| Dark gray | `#5C5C5C` | Supporting text on white |
| Paper | `#F4F4F4` | Secondary light background |

The group has no color of its own. Any color near the signature belongs to a brand.

## Rules

- Letters are always black or white. Never colored, never with a gradient.
- Only the dot takes a color, one at a time, and only when signing that brand.
- Horizontal first. Use the stacked version when the available width is less than three times the height.
- Minimum size: 16 px tall on screen (30 px for the stacked version).
- Keep a clear space around the signature equal to the height of the letter "a".

## Download

The whole kit in one file: [actuar-group-brand-kit.zip](https://github.com/actuar-group/brand-system/releases/latest/download/actuar-group-brand-kit.zip). It is rebuilt on every change to `main`.

## Brand systems of the group

- Actuar: https://actuar.github.io/brand-system/
- Toletus: https://toletus.github.io/brand-system/
- Ediz: https://edizeducation.github.io/brand-system/
