# Boring EKS — brand bundle

## Contents

```
website/
  index.html               Coming-soon landing page (plain HTML/CSS/JS, no build step)
  assets/favicon.svg       Favicon (simplified mark)
  assets/favicon-32.png    PNG favicon fallback
  assets/apple-touch-icon.png
logo/
  svg/boring-eks-mark.svg          Mark for light backgrounds
  svg/boring-eks-mark-dark.svg     Mark for dark backgrounds
  svg/boring-eks-favicon.svg       Simplified mark for 16–64 px
  png/boring-eks-mark-paper.png        256×256, on paper
  png/boring-eks-mark-ink.png          256×256, on ink
  png/boring-eks-mark-level-green.png  256×256, on level green
  png/boring-eks-mark-transparent.png       512×512, transparent, light backgrounds
  png/boring-eks-mark-dark-transparent.png  512×512, transparent, dark backgrounds
```

## Website

Open `website/index.html` in a browser, or upload the `website/` folder to any
static host (S3 + CloudFront, GitHub Pages, Netlify, …).

Before going live, replace `[YOUR SUPPORT EMAIL]` in `index.html`.
The "Talk to us about support" button opens a native `<dialog>` modal;
it closes with "Got it", the Esc key, or a click on the backdrop.

## Colours

| Name            | Hex       | Use                          |
|-----------------|-----------|------------------------------|
| Ink             | `#15171C` | Mark and text on light       |
| Paper           | `#F2F1EC` | Background; mark on dark     |
| Level green     | `#2F7D6D` | Accent, bubble, buttons      |
| Mint            | `#5FC4A8` | Accent on dark backgrounds   |

## Type

- Wordmark: **Space Grotesk** — "boring" 400, "EKS" 700, tight tracking (−0.04em)
- Tagline / labels: **IBM Plex Mono**

Both are free on Google Fonts.

## Usage

- Use the simplified favicon mark (no tick marks) below about 64 px.
- Keep the two breaks in the hexagon; don't close the outline.
- Leave clear space around the mark of at least the bubble's diameter.
