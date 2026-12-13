---
name: clean-ui
description: Laws of clean UI and UX, such as no borders, no shadows, small padding, clear hierarchy and clean drawers. Use when designing, building, restyling or reviewing any interface (web, desktop or mobile), including layouts, cards, lists, drawers, sheets, dialogs, loading states, labels, fonts, colour, icons and interface copy. Also use before shipping UI work, to check it against the laws.
---

# Clean UI

![Clean UI: no borders, no shadows, clear hierarchy](assets/banner.webp)

Apply every law below when you build or review an interface. Keep the product's own fonts, colours and components, and apply the laws inside them.

The bar for a launch, update or landing page: a strong theme, custom display type, illustrated scenes, a story in chapters and interactive moments. A template with new colours does not pass.

## Examples

Screenshots of live sites that follow these laws.

![The filters and the first tools in the Update Night directory, in light and in dark](assets/update-night-directory.webp)

[Update Night](https://app.updatenight.com/directory), a social network for builders, on its directory of tools. Laws 3 and 4: each filter is a label in normal case with its count beside it, and the tools sit straight on the page with no card around each one.

![Stat tiles on the Titan Statistics page, in light and in dark](assets/titan-stats.webp)

[Titan](https://hype.titan.tf/stats), a network of custom Team Fortress 2 servers, on its Statistics page. Laws 1, 2 and 3: each figure is a fill tile with no border and no shadow, the padding is small, and the number is larger than its label.

![Six feature cards on the Orchard site, in light and in dark](assets/orchard-cards.webp)

[Orchard](https://orchard.jiaweing.com), a Windows app for Apple keyboards, trackpads and mice. Laws 1 and 8: each card is a fill on the page with no border and no shadow, and each icon has room inside its chip.

![The writing and work lists on jiaweing.com, on desktop in light and on a phone in dark](assets/jiaweing-lists.webp)

[jiaweing.com](https://jiaweing.com), a personal site, in its Classic style. Laws 3 and 4: each section is a small heading with its count on the same row, then the rows straight on the page with no card around them.

![The price card on the Backstage site in light, and its questions in dark](assets/backstage-pricing.webp)

[Backstage](https://backstage.amajor.ai), an open-source design, screen recording and video app. Laws 1 and 3: the price is far larger than its label, one dark button is the primary action, and the questions are rows with no lines between them, where only the open one gets a fill.

## 1. No borders, no shadows

Separate things with fill, spacing and type weight.

- Do: give a card a slightly different surface fill from the page.
- Do: divide list rows with an 8 px gap or alternating fills.
- Do: lift a floating layer (menu, popover, drawer) with its own fill and a dimmed backdrop.
- Don't: use `border`, `divide-y`, `ring-1` or `outline` as decoration.
- Don't: use `box-shadow`, `drop-shadow` or glow on cards, buttons, images or drawers.
- Keep the keyboard focus ring. It is the one outline allowed.

```css
/* Do */
.card { background: var(--surface-2); border-radius: 16px; }

/* Don't */
.card { border: 1px solid var(--line); box-shadow: 0 8px 30px rgb(0 0 0 / 0.12); }
```

## 2. Small padding

- Use one spacing scale: 4, 8, 12, 16, 24.
- Do: 12 to 16 px inside a card, 8 px between related items, 24 px between groups.
- Don't: 32 to 48 px of padding inside cards, rows or drawers.
- Put related things closer together than unrelated things. Distance is hierarchy.

## 3. Clear information hierarchy

- One main heading and one primary action per screen.
- At most three text levels: title, body, secondary. Change size and weight first, colour second.
- Make the number that matters larger than its label.
- Write labels in normal case with the count beside them.
  - Do: `Recordings 3`
  - Don't: `RECORDINGS (3)`, letter-spaced caps, small eyebrow labels above headings.

## 4. Cards and sections

- Cards have no borders.
- Put a section straight on the page where you can: a heading, then its content, with no card around it.
  - Do: a `Recent activity` heading with the list right under it.
  - Don't: the same list inside a card that repeats the heading.
- Don't: nest a card inside a card inside a panel.
- Make secondary content collapsible. Keep advanced and developer content collapsed by default.

## 5. Clean drawers

- Bottom drawer: at most about 50dvh tall. The content scrolls inside it. The drawer does not grow.
- Side sheet: full height.
- Floating drawer: keep a gap from every screen edge and round all four corners.
- A dialog on desktop becomes a bottom drawer on a phone, from one component.
- Inside: a title, the content, the actions. No line under the header, no shadow, no cards inside.

```css
.drawer-bottom { max-height: 50dvh; display: flex; flex-direction: column; }
.drawer-bottom .drawer-body { overflow-y: auto; overscroll-behavior: contain; }
.sheet-side { height: 100dvh; }

/* Do: floats with a gap, all corners rounded */
.drawer-floating { inset: auto 8px 8px 8px; border-radius: 20px; }

/* Don't: flush to the edge with only the top corners rounded */
.drawer-floating { inset: auto 0 0 0; border-radius: 20px 20px 0 0; }
```

## 6. Real colour, not the AI look

- Do: one accent per product plus neutrals. Use colour for meaning: state, category, brand.
- Don't: purple to pink gradients, glowing glass cards, blur-in text, sparkle icons, a different gradient on every card.
- Don't: retreat to flat grey monotone to avoid them. Flat is also a fail.
- A many-colour gradient on a small element (button, tag, seal) is harsh. Stretch it to about 400% `background-size` and let it drift slowly, so two colours show at a time.
- Check every screen in light and dark.

## 7. Type

- Keep the product's existing fonts. Never swap fonts across a whole site as part of another change.
- No monospace in the interface: labels, counters, hints, badges, timestamps. Monospace is for code blocks only. For aligned numbers use `font-variant-numeric: tabular-nums` on the normal font.
- No cursive or serif italic accent words in headings.
  - Don't: `Build <em class="font-serif italic">faster</em>`
- No all-caps labels.

## 8. Icons

- One icon set per product, one stroke weight.
- Give every icon padding from the edge of its container.
  - Do: a 16 px icon in a 32 px button. A glyph that fills about two thirds of its tile.
  - Don't: an icon that touches the edge of a chip, button or tile.

## 9. Loading, media, sound

- Loading: skeletons shaped like the final layout. Use Skullet (`skullet` on npm). Don't: spinners, "Loading..." text, or content that jumps when it arrives.
- Full-screen images and video: one lightbox per product, built on ramka (`@ramka/react`). Solid dark backdrop, no frame or shadow on the media, caption in its own row under the picture.
- Sound: quiet interface sounds on key actions with Cuelume (`cuelume` on npm). Give a setting to turn them off. Never play sound on page load.
- Respect `prefers-reduced-motion`.

## 10. One coherent product

- One UI style everywhere: the same radius, spacing, buttons and drawers. Docs use the same header, navigation, theme and fonts as the site.
- No duplicate pages. Before adding a page, find the page that already does the job and extend it.
- No isolated features. Every feature is reachable from the main navigation and links to what it relates to.
- Floating controls never cover content. Check at 320 to 430 px wide.
- Decorations sit anchored on an element. They never float over text or buttons.
- Feeds load more by scrolling, not by a "Load more" button.

## 11. Nothing unfinished

- Never ship "coming soon", "Soon", dead buttons, empty panels, template text, fake or sample data, or links that 404. Finish it, or hide it completely until it is finished.
- An empty list says what belongs there and offers the action that fills it.
- Cut copy that states the obvious.
  - Do: `Recordings 3`
  - Don't: `Here you can view and manage all of your recordings.`
- No em dashes in copy.

## 12. Check before you ship

Look at the real screen with real data at 1440 and 390 px wide, in light and dark. Then search the change for these and remove them:

- `border`, `divide-`, `ring-`, `shadow`, `glow`
- `uppercase`, `tracking-wide`, `font-mono`
- `italic` on a serif display font
- spinner components
- "coming soon", "soon", "lorem", sample names and numbers
