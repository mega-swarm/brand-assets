# Megaswarm brand guidelines

Megaswarm builds tools for swarm robotics and agentic swarms: many simple agents, coordinated, doing more together than any could alone. The brand should feel precise, technical and a little alive.

## Logo

The mark is a bee inside a hexagon. The wings are honeycomb hexes, the hexagon is the hive, and the bee is the single agent of the swarm.

| Asset | Files | Use |
| --- | --- | --- |
| Badge | `logo/megaswarm-logo-{light,dark}.svg` | Avatars, app icons, small spaces, social |
| Wordmark | `logo/megaswarm-text-{light,dark}.svg` | Where the badge already appears nearby |
| Lockup | `logo/megaswarm-logo-text-{light,dark}.svg` | Default. Headers, decks, docs, README |

PNG renders are in `logo/png/`. Use `-dark` files on dark backgrounds and `-light` files on light ones. Prefer SVG; use PNG only where SVG isn't supported.

### Clear space

Keep a margin of at least one quarter of the badge's height clear on every side. No other logos, text or edges inside it.

### Minimum size

| Asset | Minimum |
| --- | --- |
| Lockup | 120 px wide |
| Badge | 32 px (below that, use the favicon artwork in `favicon/`) |
| Wordmark | 80 px wide |

### Don't

- Recolour the logo outside the palette pairs in the colour guide.
- Place the dark logo on white or the light logo on navy.
- Stretch, rotate, outline, add shadows or effects.
- Rearrange the lockup or change the wordmark's capitalisation (always lowercase, "mega" in text colour, "swarm" in cyan).
- Put the logo on busy photos or low-contrast backgrounds.

## Colour

Navy and cyan carry the brand; amber is the accent and appears sparingly (the bee, one highlight). Full values, light/dark pairings and contrast ratios are in [`colors/`](colors/README.md).

| Name | Dark mode | Light mode |
| --- | --- | --- |
| Background | `#0B1220` | `#FFFFFF` |
| Primary | `#3DDCFF` | `#0891B2` |
| Accent | `#FFB020` | `#F59E0B` |
| Text | `#F2F6FA` | `#0B1220` |
| Secondary text | `#7F8FA6` | `#7F8FA6` |

Body text on white is always Navy. Deep Amber is never used for text.

## Typography

- **Wordmark:** Helvetica Neue Bold, set as outlines in the logo files. A custom typeface is still to be chosen.
- **Headings:** a bold geometric or neo-grotesque sans (Helvetica Neue, Inter, or the system sans), tight tracking, lowercase for short brand headings.
- **Body:** the same family at regular weight. **Code and data:** a monospace (SF Mono, JetBrains Mono, or the system mono).

## Graphic language

- **Hexagons** are the core shape: badges, cards, diagrams, background patterns. Pointy-top, with rounded line joins.
- **Nodes and trails:** small cyan dots, fading in size and opacity, suggest a swarm moving. Use them as texture, not decoration everywhere.
- **Line weight:** consistent strokes; filled amber only for the single thing that matters.
- Diagrams: agents are dots, coordination is thin lines, the "lead" or focus element is amber.

## Voice

Proposed starting point, adjust to fit:

- **Clear and technical.** Say what a thing does, with numbers where we have them.
- **Collaborative.** Talk about coordination, emergence and many-to-one, not magic.
- **Plain.** No hype words ("revolutionary", "next-gen"). Short sentences.
- Name: **Megaswarm** in running text (capital M); **megaswarm** only in the logo.

## Favicon and app icons

See [`favicon/`](favicon/README.md). The favicon is a simplified bee badge so it stays legible at 16 px.

## Files

```
logo/       SVG logos, with PNG renders in logo/png/
favicon/    favicon.svg, .ico, PNG sizes
colors/     palette sheet and colour guide
drafts/     earlier concepts
```
