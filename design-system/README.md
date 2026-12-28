# USMBOK Brain

The visual language of the USMBOK Brain app: the same identity as usmbok.com and the USMBOK logo, tuned for a dense, data-heavy command centre that people work in all day, in light and dark.

## Where it comes from

- **Logo.** Navy globe and jigsaw (`brand-navy` #00204E), "USM" teal (`brand-teal` #005477) and "BOK" navy (`brand-blue` #002B5C) on light; "USM" white and "BOK" pale blue (`brand-pale` #C5DDF8) on dark. Sampled from the official logo files.
- **usmbok.com.** Inter throughout, the heavy tight "The USMBOK" wordmark with a pale "BOK" (`bok` #C1D4ED), teal buttons on light (`accent` #3E7284) and cyan on dark (`accent` #56BCE1), near-black dark ground (`bg` #0B0E13), pill navigation cards with a round icon disc, and the jigsaw constellation of moving, connected dots.
- **The USMBOK hex map.** Six-sided, flat-top hexes. Outside-In domains in pink, Inside-Out in blue, domains 7 to 9 shaded toward violet.

## Principles

1. **The canon is the hero.** The puzzle constellation sits at the centre of the Core and the Second Brain. Everywhere data is listed, it fades into the background (about 13% opacity) so it never competes with text.
2. **Calm field, loud exceptions.** Current statements are blue (`status-current`) so 25,000 dots read as one field. Draft, stale and in-review stand out in amber, red and violet.
3. **Status is not success.** `ok` green is only for routines that fired, green audit scores and finished pipeline steps. It never colours a statement.
4. **Base entities, then lenses.** Copy names the service consumer and the service provider. A sector lens relabels them (patient, care provider) and highlights the swap with `accent-soft`.
5. **The person moves things.** Widgets can be dragged, widened and hidden. The LEO companion floats, resizes and docks. Layout is remembered per person.

## Colour

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| Ground | `bg` #FFFFFF | #0B0E13 | Page |
| Surface | `surface` #F2F6FD | #0F141B | Widgets, panels |
| Ink | `ink` #172D49 | #F2F4F6 | Text |
| Accent | `accent` #3E7284 | #56BCE1 | Primary actions, eyebrows, active states |
| Wordmark pale | `bok` #C1D4ED | #C1D4ED | "BOK" in display type only |
| Constellation | `glow` #2E6BE6 | #3E8EF0 | Puzzle core, ambient network |

Statement status: `status-current`, `status-draft`, `status-review`, `status-stale`, `status-superseded`. Orientation: `outside-in`, `inside-out`. Domains: `domain-1` to `domain-9`, extended by adding a token when a domain is added.

Contrast: `ink` and `ink-muted` pass 4.5:1 on `bg` and `surface` in both themes. `ink-faint` is for labels and metadata only. `bok` is decorative and must never carry small text.

## Type

Inter for everything people read; IBM Plex Mono for IDs, skill names and file types.

- `display` 56px/800, tracking -0.04em, for "The USM**BOK**" with "BOK" in `bok`.
- `title` 26px/800 for screen titles, `heading` 18px/700 in drawers.
- `eyebrow` 11.5px/700 uppercase, tracking 0.16em, in `accent`, for widget labels.
- `body` 14px, `statement` 15.5px for a statement on its own, `small` 12.5px for metadata.
- `id` 12px Plex Mono 600 for USM430-0001.

Use tabular figures wherever numbers line up.

## Shape and space

- Widgets and the companion window: `radius-lg` 14px, `surface` fill, 1px `line` border, no shadow.
- Buttons and inputs: `radius-md` 8px. Tabs, nav pills, status pills and the LEO launcher: `radius-pill`.
- Hexes are flat-top: vertices at 0°, 60°, 120° and so on. A domain flower is one centre hex and six area petals, starting at the top and going clockwise. For now they are blue only: `hex-fill` dark blue with a `hex-line` cyan outline, labels always fitting inside.
- Shadows only on floating layers (`shadow-float`).
- Board gap and widget padding `space-4` 14px; page gutter `space-5` 16px at every width.

## Iconography and imagery

- **Logos** (assets/Logos): use the light logo on light grounds and the dark logo on dark grounds. Never recolour the globe.
- **Puzzle constellation** (assets/Imagery): light and dark cut-outs with transparent grounds. Animate with a slow breathing opacity and drifting twinkles; respect reduced motion.
- Line icons at 1.5 to 2px stroke inside an `accent-soft` disc for nav pills. No emoji.

## Voice

Plain and direct. Name things the way practitioners do: statements, knowledge areas, domains, offerings, research. Buttons say exactly what happens ("Accept as draft", "Apply as lens"). LEO is a **companion**, never an assistant. Mark synthesized data as synthesized.
