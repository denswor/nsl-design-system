# ConfiguratorPanel

A block joined to a selected ConfiguratorRow that shows what the choice means for this build: an automatic calculation, its result and how it was made. First use: Windows Server core licences in the configurator's Operating system section (2026-12-11).

- Use it through ConfiguratorRow: `panel` (content) and `panelProps` (`title`, `live`). The row renders the panel right after itself, only while it is selected, so switching to another option closes the old panel and opens the new one. It is a sibling of the row, never inside the radio's `<label>`: links, disclosures and buttons in it are their own tab stops and don't select the row.
- Look (Lisa 12-11): the selected row's 1px `border-brand` frame continues around the panel; the row has no bottom edge and there is no line between row and panel. One tinted surface: the row's `brand-subtle` (warning and error rows pass their tint and frame colour). Radius: the row's top corners, the panel's bottom corners.
- Content sits in an inner card (Lisa 12-11): `bg-default`, `radius-md`, padding 16/24 (12/16 on phones), children 12 apart. The card's left edge is on the row's name (36px desktop, 32px phones); 12px (8px on phones) from the right and bottom edges.
- `title`: Mono 12/16 caps `text-secondary` eyebrow ("Your configuration"); it also names the group for screen readers.
- `live`: one sentence for `aria-live="polite"` (visually hidden), changed when the calculation changes on its own ("License packs updated for 40 physical cores: 2 × 16-core + 4 × 2-core, $2,940."). No confirmation is asked for a normal recalculation.
- Don't turn the whole panel into a Notification. Use a Notification inside it only when the calculation can't be done (warning), and set the row to `warning` too.
- No steppers in the panel: quantities there are calculated, not chosen.
