# actuar.group brand system

The signature and the symbol of actuar.group, the group behind Actuar, Toletus, Ediz, Pague.lá, FácilFit, trei.no and Tickou, with their usage rules and every file ready to download.

`index.html` is the brand system page (in Portuguese), live at https://actuar-group.github.io/brand-system/.

## The idea

The group is the frame, the brands are the color. The signature is the full name in letters, always in black or white. The dot between "actuar" and "group" is the only place that may take a color, and only when the group signs one of its brands.

Where the name does not fit (avatar, favicon, app icon) the group uses the Actuar symbol, alone and in a single color. Symbol and full name never appear together: the logo that joins both belongs to Actuar, the product.

## Structure

```
.
├── index.html      Brand system page
├── signature/      The signature: horizontal and stacked, on light and on dark
├── symbol/         The symbol in a single color, and the favicon
├── endorsement/    The signature with the dot in a brand's color
├── social/         Ready-to-upload images for social networks
├── wallpaper/      Wallpapers for desktop and phone
├── original/       The original drawing, kept for reference
└── ref/            Logos of sister brands and small previews, used only by the page
```

### signature/ · the signature

| File | Use |
|---|---|
| `actuar-group-on-light` | Horizontal, black letters, on light backgrounds. **Default.** |
| `actuar-group-on-dark` | Horizontal, white letters, on dark backgrounds. |
| `actuar-group-stacked-on-light` | Stacked, black letters. For squares, avatars and narrow columns. |
| `actuar-group-stacked-on-dark` | Stacked, white letters. |

SVG, PNG (transparent background) and PDF (outlined).

### symbol/ · the symbol, alone and in one color

| File | Use |
|---|---|
| `actuar-group-symbol-on-dark` | White symbol, on dark backgrounds. **Default** for avatars and icons. |
| `actuar-group-symbol-on-light` | Black symbol, on light backgrounds. |
| `favicon.ico` | White symbol on a black square, 16 to 64 px. |

SVG and PNG. It is the official Actuar symbol in a single color; the three colors stay with Actuar, the product.

### endorsement/ · the dot in a brand's color

For "uma empresa actuar.group" next to a brand's logo. One file per brand, on light and on dark, in SVG and PNG.

| File | Dot |
|---|---|
| `actuar-group-actuar-on-light` / `-on-dark` | Actuar orange `#FB5423` |
| `actuar-group-toletus-on-light` / `-on-dark` | Toletus orange `#F04C23` |
| `actuar-group-ediz-on-light` / `-on-dark` | Ediz blue `#0D7BFF` |
| `actuar-group-facilfit-on-light` / `-on-dark` | FácilFit coral `#FD4B69` |
| `actuar-group-paguela-on-light` / `-on-dark` | Pague.lá violet `#8E42FF` |
| `actuar-group-treino-on-light` / `-on-dark` | trei.no green: `#2FBF4A` on light, `#4CE364` on dark |
| `actuar-group-afig-on-light` / `-on-dark` | Afig red `#DF231A` |
| `actuar-group-tickou-on-light` / `-on-dark` | Tickou magenta `#F41E6B` |

### social/ · social networks

| File | Use |
|---|---|
| `actuar-group-linkedin-avatar-on-dark` | LinkedIn page logo, 800 × 800. |
| `actuar-group-linkedin-avatar-on-light` | Same, on a light background. |
| `actuar-group-linkedin-cover` | LinkedIn page cover, 2256 × 382 (twice 1128 × 191). "actuar." with "group" enlarged on the same baseline. |
| `actuar-group-linkedin-cover-dot` | Alternative cover, with the dot enlarged. |
| `actuar-group-linkedin-cover-personal` | LinkedIn personal profile cover, 1584 × 396. Same drawing as the page cover, placed to the right so the profile photo does not cover "actuar.". |

The avatar carries the symbol and the cover carries the letters, so the two never repeat each other.

### wallpaper/ · desktop and phone

Every drawing comes in `-desktop` (5120 × 2880) and `-phone` (1440 × 3120), each `-on-dark` and `-on-light`. On the phone the top stays free for the clock.

| File | Use |
|---|---|
| `actuar-group-wallpaper-brands` | The signature and the eight brand logos, all in one color. |
| `actuar-group-wallpaper-group` | "actuar." with "group" enlarged in gray on the same baseline. |
| `actuar-group-wallpaper-symbol` | The symbol enlarged and cropped, in graphite on black or gray on white. |

The logos are the official one-color versions of each brand, set in plain white or black. A new brand in the group means a new `brands` wallpaper.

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
- The symbol is always alone and in one color, black or white. Never next to the full name, never in the three Actuar colors. Only exception: the gray, cropped symbol of the wallpapers.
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
- FácilFit: https://facilfit.github.io/brand-system/
- Pague.lá: https://paguela.github.io/brand-system/
- trei.no: https://trei-no.github.io/brand-system/
- Afig: https://afig-app.github.io/brand-system/
- Tickou: https://tickou-app.github.io/brand-system/
