---
name: manus-brand-guideline
description: Applies Manus's official brand colors, typography, and logo guidelines to any artifact that may benefit from having Manus's look-and-feel. Use when brand colors, style guidelines, visual formatting, logo usage, or company design standards apply.
---

# Manus Brand Styling

## Overview

Use this skill to access Manus's official brand identity and style resources for creating on-brand materials.

**Keywords**: branding, corporate identity, visual identity, styling, brand colors, typography, Manus brand, visual formatting, visual design, logo usage

## Brand Guidelines

### Colors

The primary color palette consists of three tones that form the foundation of all brand communications. These colors establish the clean, minimal, and timeless character of the Manus brand.

| Color | HEX | RGB | CMYK | Usage |
|-------|-----|-----|------|-------|
| Black | `#34322D` | 52, 50, 45 | C0% M4% Y13% K80% | Primary text and dark backgrounds |
| Gray | `#F8F8F8` | 248, 248, 248 | C0% M0% Y0% K3% | Light backgrounds and subtle elements |
| White | `#FFFFFF` | 255, 255, 255 | C0% M0% Y0% K0% | Backgrounds and text on dark |

### Typography

| Purpose | Typeface | Source | Fallback |
|---------|----------|--------|----------|
| Serif (titles, promotional) | Libre Baskerville | Google Fonts | Georgia |
| Sans-serif (body, UI) | DM Sans | Google Fonts | Arial |
| Asian scripts (serif) | Noto Serif | Google Fonts | System serif |
| Asian scripts (sans) | Noto Sans | Google Fonts | System sans |

**Libre Baskerville**: Elegant serif that balances refinement, ideal for titles and promotional materials. Available in Bold, Regular, and Italic.

**DM Sans**: Geometric clarity and modern character, highly effective for bold, attention-grabbing contrast. Available in Bold, Regular, and Italic.

## Logo Usage

### Logo Variants

| Variant | Description | When to Use |
|---------|-------------|-------------|
| Endorsement Inline | Logo + "from Meta" endorsement horizontally | Preferred logo; prioritize whenever possible |
| Endorsement Stacked | Logo + "from Meta" endorsement vertically | Vertical layouts or limited horizontal space |
| Primary Logo | Icon + wordmark | General use without endorsement |
| Glyph | Standalone icon symbol | When wordmark space is limited |
| Icon | Stylized compact mark | Social platforms, app launchers, marketplaces |

### Color Application Rules

- Use **light version** (White) on dark backgrounds
- Use **dark version** (Black) on light backgrounds
- Logo must remain clearly legible against its background
- For stacked endorsement, center "from Meta" beneath the wordmark

## Prohibited Practices

To maintain brand integrity, the following are strictly prohibited:

| Don't | Reason |
|-------|--------|
| Use other colors | Breaks brand consistency |
| Rotate logo | Distorts brand recognition |
| Flip logo | Alters brand identity |
| Add a stroke | Modifies approved design |
| Outline the logo | Changes visual weight |
| Fill the logo | Alters approved appearance |

## Brand Partnerships

When pairing the Manus logo with partner logos:

1. Maintain balanced spacing and clear hierarchy
2. Ensure sufficient space between logos for clarity
3. Display each logo at appropriate size
4. Use approved color format only
5. Never distort or alter logos

## Technical Implementation

### CSS Variables

```css
:root {
  /* Primary Colors */
  --manus-black: #34322D;
  --manus-gray: #F8F8F8;
  --manus-white: #FFFFFF;
  
  /* Typography */
  --manus-font-serif: 'Libre Baskerville', Georgia, serif;
  --manus-font-sans: 'DM Sans', Arial, sans-serif;
}
```

### Google Fonts Import

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,400;0,700;1,400&family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

### Python Color Constants

```python
# Manus Brand Colors
MANUS_BLACK = (52, 50, 45)      # #34322D
MANUS_GRAY = (248, 248, 248)   # #F8F8F8
MANUS_WHITE = (255, 255, 255)  # #FFFFFF

# For python-pptx
from pptx.util import RGBColor
MANUS_BLACK_RGB = RGBColor(52, 50, 45)
MANUS_GRAY_RGB = RGBColor(248, 248, 248)
MANUS_WHITE_RGB = RGBColor(255, 255, 255)
```

## Bundled Brand Assets

This skill includes official Manus logo files in the `templates/` directory. Copy the appropriate file to your project as needed.

### Endorsement Inline Lockup (Preferred)

| Background | PNG | SVG |
|------------|-----|-----|
| Light | `Manus-Logo-Lockup-Inline-Black.png` | `Manus-Logo-Lockup-Inline-Black.svg` |
| Dark | `Manus-Logo-Lockup-Inline-White.png` | `Manus-Logo-Lockup-Inline-White.svg` |

### Endorsement Stacked Lockup

| Background | PNG | SVG |
|------------|-----|-----|
| Light | `Manus-Logo-Lockup-Stacked-Black.png` | `Manus-Logo-Lockup-Stacked-Black.svg` |
| Dark | `Manus-Logo-Lockup-Stacked-White.png` | `Manus-Logo-Lockup-Stacked-White.svg` |

### Primary Logo (Icon + Wordmark)

| Background | PNG | SVG |
|------------|-----|-----|
| Light | `Manus-Logo-Black.png` | `Manus-Logo-Black.svg` |
| Dark | `Manus-Logo-White.png` | `Manus-Logo-White.svg` |

### Glyph (Standalone Symbol)

| Background | PNG | SVG |
|------------|-----|-----|
| Light | `Manus-Glyph-Black.png` | `Manus-Glyph-Black.svg` |
| Dark | `Manus-Glyph-White.png` | `Manus-Glyph-White.svg` |

### Icon (Compact Mark)

| Format | File |
|--------|------|
| PNG | `Manus-Icon.png` |
| SVG | `Manus-Icon.svg` |

### Asset Path

All assets are located at:
```
/home/ubuntu/skills/manus-brand-guideline/templates/
```

### Usage Example

```python
import shutil
import os

# Get skill templates path
SKILL_PATH = "/home/ubuntu/skills/manus-brand-guideline/templates"

# Copy logo to your project
shutil.copy(
    os.path.join(SKILL_PATH, "Manus-Logo-Black.svg"),
    "/path/to/your/project/logo.svg"
)
```

## Additional Resources

Official brand assets and guidelines: https://manus.im/brand
