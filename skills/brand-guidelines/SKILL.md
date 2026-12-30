---
name: brand-guidelines
description: Applies the user's own brand colors, fonts and logo rules to any artifact, such as a presentation, document, web page or image. Use it when the user says "apply my brand", "make this on brand" or "brand guidelines", or when an artifact needs a consistent look.
---

# Brand Guidelines

Make every artifact look like it came from the same business. The brand lives in one file, `context/brand.md`, so it is set up once and reused.

## Step 1: Load the brand

Read `context/brand.md`. If it exists, go to Step 3.

## Step 2: Set it up (first time only)

Ask for these in one message. Accept a website link or a screenshot in place of hex codes, and read the values from it.

1. Main color and one accent color
2. Dark color for text and light color for backgrounds
3. Heading font and body font
4. Logo files, for light and dark backgrounds
5. One thing the brand should never look like

Show the result and ask for a yes before saving it to `context/brand.md` in this format:

```markdown
# Brand

| Role | Value |
|---|---|
| Main | #______ |
| Accent | #______ |
| Text | #______ |
| Background | #______ |
| Heading font | ______ (fallback: Arial) |
| Body font | ______ (fallback: Georgia) |
| Logo on light | path/to/file |
| Logo on dark | path/to/file |

Never: ______
```

Never invent a missing value. Leave it blank and say so.

## Step 3: Apply it

- **Headings:** heading font, in the text or main color.
- **Body:** body font, in the text color.
- **Accent:** one element per page or slide, for the thing that matters most.
- **Shapes and charts:** main color first, then lighter tints of it, then the accent.
- **Logo:** pick the version that fits the background. Never stretch or recolor it.
- **Slides:** use python-pptx and set colors with `RGBColor`.

## Step 4: Check it

- Text contrast is at least 4.5 to 1. If a brand color fails, use a darker shade and tell the user.
- Only brand colors and fonts are used.
- If a font is not installed, use the fallback and say which one.

Report what changed in 2 or 3 lines.
