---
name: logo-design
description: Laws of good logos, such as one idea, one colour, readable at 16 px, padded, with a matching wordmark. Use when designing, redrawing, comparing or reviewing a logo, mark, app icon, favicon, tray icon or wordmark, and when making installer art, README headers or brand kit pages built from a logo.
---

# Logo design

Apply every law below when you draw or judge a logo.

## Worked examples

- A keyboard app named after a flower: four round petals around a keycap centre. The flower and the keycap are one black and white shape. Better than a flower with a face, or a bud that says nothing about keyboards.
- A screen recorder whose name starts with "b": a lowercase b whose bowl is a camera lens. Better than a stage curtain, or a heavy capital B drawn as a whole camera.
- A wordmark: redrawn from a system font into the rounded font the app itself uses.
- Installer art: the black and white mark, large. Better than a colourful cartoon scene with characters.

## 1. One idea

- A mark says one thing. If it needs explaining in two sentences, cut one.
- Do: join two meanings in one shape. Petals around a keycap, for a keyboard app named after a flower.
- Don't: a mascot holding a keyboard under a tree.

## 2. Tie it to the product

- Start from a letter of the name or one object from the product.
- Do: a "b" that is also a lens, for a screen recorder whose name starts with "b".
- Don't: an abstract swirl, a hexagon, a spark, or a shape that could sit on any product.
- Don't: illustrate the name literally. A screen recorder with a theatre name does not need a curtain.

## 3. One colour first

- Draw it in black on white. It must also work in white on black.
- Flip it with the theme: black mark in light mode, white mark in dark mode.
- The app icon is the white mark on a black tile.
- Don't: gradients, shading, glow, 3D, or more than one colour to make the shape readable.
- Use solid filled shapes. Don't: outlined shapes with a filled middle, or thin strokes.

## 4. Works at 16 px

- Proof every option at 16, 24, 32, 48, 64, 128, 256 and 1024 px, on light and on dark.
- Holes and gaps stay open at 16 px.
- At 32 px and under, ship a small cut with fewer details and heavier shapes.
- Don't: judge a logo only at poster size.

## 5. Padding inside the icon

- The mark fills about two thirds of the tile, with at least 15% padding on every side.
- Round the tile corners, at about 22% of its width.
- Show the whole mark. Don't: let it touch the edge, or crop it at an edge for style.

```svg
<!-- Do: 512 tile, corner radius 116, mark inside 85 to 427 -->
<svg viewBox="0 0 512 512">
  <rect width="512" height="512" rx="116" fill="#09090b"/>
  <path fill="#fafafa" d="..."/>
</svg>
```

## 6. No literal scenes

- No landscapes, characters or objects arranged into a picture. Not in the logo, and not in the art built from it.
- Installer art, README headers and share cards use the mark itself, large, in black and white.
- Make installer art in a light and a dark version.

## 7. A matching wordmark

- Set the name in a rounded font whose curves match the mark.
- Do: use the rounded font the app's own interface uses, in a semibold weight.
- Don't: leave the name in a system font such as Segoe UI or Arial.
- Don't: cursive or serif italic wordmarks.
- Write the name one way everywhere.
- In the lockup, the mark sits left of the name and stands a little taller than the capital letters.

## 8. It belongs to a family

- Put the mark in a row with the maker's other product marks. It should match in weight, corner softness and padding, and still be told apart at 24 px.

## 9. How to present options

Show three options on one sheet. For each one:

1. A short name and one line saying what it is.
2. The mark large, on a black tile and on a light tile.
3. The size proof at 64, 40, 24 and 16 px, on light and on dark.
4. The lockup with the wordmark, on light and on dark.
5. The mark in a row with the sibling marks.

Don't: show options in colour first. Don't: show one option.

## 10. What to deliver

- The mark as SVG in black and in white.
- The app icon tile, rounded and square, as SVG and PNG at 512, 1024 and 2048 px.
- The small cut for 32 px and under, and an `.ico` with every size.
- The wordmark and the lockup, in black and in white.
- Usage: keep clear space of half the mark's width on every side. Don't stretch, rotate, outline or recolour it.

## Check before you ship

- Does it read in one colour at 16 px on light and on dark?
- Is it one idea, tied to this product?
- Is there padding on every side, with nothing cropped?
- Is the wordmark in the product's rounded font?
- Are gradients, scenes, outlines and thin strokes all gone?
