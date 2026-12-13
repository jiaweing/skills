---
name: logo-design
description: Laws of good logos, such as one idea, one colour, readable at 16 px, padded, with a matching wordmark. Use when designing, redrawing, comparing or reviewing a logo, mark, app icon, favicon, tray icon or wordmark, and when making installer art, README headers or brand kit pages built from a logo.
---

# Logo design

![Logo design: one idea, one colour, readable at 16 px](assets/banner.webp)

Apply every law below when you draw or judge a logo.

## Examples

Live logos that follow these laws, drawn from each product's own logo files.

![The Orchard mark in black and in white, its app icon, and the mark from 64 down to 16 px](assets/orchard-mark.png)

[Orchard](https://orchard.jiaweing.com/brand/), a Windows app for Apple keyboards, trackpads and mice. Laws 1, 3, 4 and 5: four petals around one keycap make one shape, it flips between black and white, the hole stays open at 16 px, and the app icon has padding on every side.

![The Backstage mark in black and in white, its app icon, the lockup with the name, and the mark from 48 down to 16 px](assets/backstage-mark.png)

[Backstage](https://backstage.amajor.ai/brand), a screen recorder and editor. Laws 2, 4 and 7: a curtain drawn aside and a round record light together make the b of the name, a second cut with a wider gap serves 32 px and under, and the name is set in the product's own headline font.

![The A Major mark in black and in white, its app icon, the lockup with the name, and the mark from 64 down to 16 px](assets/amajor-mark.png)

[A Major](https://amajor.ai/brand), a software company. Laws 1, 2, 5 and 7: a star for the A sits in an open fold for the M, the app icon has padding on every side, and in the lockup the mark sits left of the name and stands a little taller than the letters.

![The Update Night mark in black and in white, its app icon, and the mark from 64 down to 16 px](assets/update-night-mark.png)

[Update Night](https://app.updatenight.com/brand-kit), a social network for builders with a weekly tech newsletter. Laws 1, 3 and 4: an arrow pointing up under a crescent moon, for new versions every night. Both are solid shapes in one colour, and the gap between them stays open at 16 px.

![The Alchemy mark in black and in white, its app icon, the lockup with the name, and the mark from 64 down to 16 px](assets/alchemy-mark.png)

[Alchemy](https://alchemy.titan.tf/brand), open-source game server hosting. Laws 1, 3 and 4: a slime with one bubble above it. It comes in black or white only, and its two eyes stay open at 16 px.

![The Renown mark in black and in white, and the mark from 64 down to 16 px](assets/renown-mark.png)

[Renown](https://renown.tf/brand), a co-op mode for Team Fortress 2. Laws 1, 2 and 4: an award rosette that reads as the R of the name, drawn as one solid shape, and the star in it stays open at 16 px.

![The Attack on Teufort mark in black and in white, its app icon, and the mark from 64 down to 16 px](assets/aot-mark.png)

[Attack on Teufort](https://aot.titan.tf), a Team Fortress 2 mod that brings its robot mode to every map. Laws 2, 4 and 5: one fort tower, for a name with a fort in it. The slit stays open at 16 px, and the app icon has padding on every side.

![The Megacharged mark in black and in white, the lockup with the name, and the mark from 64 down to 16 px](assets/megacharged-mark.png)

[Megacharged](https://mc.jiaweing.com/brand), an unofficial field guide to the game mo.co. Laws 1, 3 and 7: three claw marks cut out of one tile, so the background shows through them. It is one ink, black or white, and the name is set in the site's own font with the mark on its left.

![Eight product marks in one row at one height, in black and in white, then all eight at 24 px](assets/family-row.png)

The eight marks above in one row, all from [one maker](https://jiaweing.com). Law 8: each is a solid shape in one colour, they sit together at one height, and each can still be told apart at 24 px.

![Installer art before and after: a cartoon scene with characters, then the mark and the name above a plain keyboard, in light and in dark](assets/installer-before-after.png)

[Orchard's installer](https://github.com/jiaweing/orchard), before and after. Law 6: the cartoon scene with characters went. The mark now leads, in black and white, in a light and a dark version.

## 1. One idea

- A mark says one thing. If it needs explaining in two sentences, cut one.
- Do: join two meanings in one shape. Petals around a keycap, for a keyboard app named after a flower.
- Don't: a mascot holding a keyboard under a tree.

## 2. Tie it to the product

- Start from a letter of the name or one object from the product.
- Do: a "b" whose bowl is a record light, for a screen recorder whose name starts with "b".
- Don't: an abstract swirl, a hexagon, a spark, or a shape that could sit on any product.
- Don't: draw the name as a whole picture. A screen recorder with a theatre name does not need a stage, seats and spotlights. One curtain edge inside the letter is enough.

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
