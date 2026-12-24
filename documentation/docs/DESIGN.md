# DESIGN.md: starter design system

Style: calm, light, content first. Inspired by the clarity of Instagram web and RedotPay. Do not copy their logos, names or brand colours.

## How the agent should use this
- Read this file before building or changing any screen.
- Use shadcn/ui components and Tailwind. Use the tokens below, never one-off colours.

## Colour
| Token | Value | Use |
|---|---|---|
| background | #FFFFFF | Page |
| surface | #F4F5F7 | Grouped areas, icon circles |
| border | #E4E6EA | Dividers, inputs |
| text | #14161A | Headings, body |
| muted | #646A73 | Captions, timestamps |
| primary | #2457E6 | Main action, links (change per app) |
| danger | #C62828 | Errors, destructive actions |

## Type
- One family: Figtree, then system-ui, sans-serif.
- Sizes: 12, 14, 16, 20, 28, 40 px. Body is 16.
- Weights: 400 body, 600 titles and buttons, 700 key numbers.

## Space and shape
- Spacing steps: 4, 8, 12, 16, 24, 32, 48 px.
- Screen padding: 16 phone, 24 desktop.
- Corners: 8 inputs, 12 cards, full for icon actions.
- Separate with space first, then a thin border. Avoid heavy shadows.

## Layout
- Phone: one column, bottom navigation with 3 to 5 items.
- Desktop: slim left navigation, centred content up to 640 px for feeds, up to 1120 px for dashboards.
- Each screen has one main focus and one primary button.

## Components
- Button: at least 44 px tall; primary, secondary (surface fill) and text styles.
- Quick actions: up to 4 icon circles, each with a short label.
- List row: icon or avatar, title and muted detail on the left, value and status on the right.
- Input: visible label, clear error message below.

## Every screen must have
- Loading, empty and error states.
- Readable contrast (4.5:1 for body text) and a visible keyboard focus.
- Status shown with words, not colour alone.
- A check at 360 px and 1280 px wide.

## Motion
Motion explains what changed. It is never decoration.

### App screens (dashboards, forms, feeds)
| Action | Duration | Change |
|---|---|---|
| Hover, press | 150 ms | Colour or opacity; pressed scale 0.97 |
| Menu, dropdown, toast | 200 ms | Fade and move 8 px |
| Bottom sheet, dialog | 300 ms | Slide or fade; easing cubic-bezier(0.32,0.72,0,1) |

- State changes: cubic-bezier(0.4,0,0.2,1). Entrances: cubic-bezier(0.22,1,0.36,1).
- No entrance animation on data people came to read. Never delay a tap or typing.

### Landing pages only (adapted from MotionSites craft rules)
- Order: navigation, headline, supporting text, button. Gaps of 0.1 to 0.2 s, all done by about 1.5 s.
- Entrance: opacity 0 to 1 and move up 20 to 30 px over 0.8 s.
- Scroll reveals run once: move 20 to 40 px over 0.6 to 0.9 s.
- Card stagger 100 to 150 ms. Hover scale no higher than 1.05.
- One headline effect per page. No pulsing, floating blobs or shimmering headlines.

### Always
- Respect prefers-reduced-motion: show the final state without movement.
- Content stays visible if scripts fail.
- Animate transform and opacity rather than width, height or position.
- On touch screens, nothing depends on hover.
