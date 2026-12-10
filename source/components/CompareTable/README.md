# CompareTable

Comparison table for models, chassis and configurations: one look on every page (approved by Lisa on 2026-12-07, from the Dell Pillar "t2" table).

- Anatomy: the first cell of each row is the row header, usually `CompareName` (name as a link in Mono `heading-xs`, a Mono `text-secondary` meta line under it). Differences go in as `Tag`s (`sm`, `outline`; NVMe-capable layouts `color="secondary"`), status as `ProductBadge`, prices as `ComparePrice` (Mono Bold `secondary-500`, old price struck through under it; no value shows "On request"), and the last column holds a row action.
- Props: `columns` (labels or `{label, align: 'right', width, action, hideLabel, cardLabel, nowrap}`), `rows` or `groups` (`[{label, rows}]`; a group label becomes a full-width `bg-subtle` Mono row, e.g. a server generation), each row an array of cells or `{key, cells, className}`, `legend` (node under the table), `caption`, `minWidth` (scroll width below 1280, default 880), `sticky` (default true), `stickyTop`.
- Row action: `Button` `primary-subtle` `md`. Rows highlight with `bg-subtle` on hover / focus, the action then gets a brand border, and turns filled on its own hover: the same steps as `ProductCard`.
- Sticky (≥1280): the head and the current group row stick while the page scrolls. The component measures what is pinned to the top (`.nsl-header`, an open `PageNav`) and lands right under it; pass `stickyTop` as a number (px) or a selector list to override.
- Below 1280 the table scrolls sideways inside its box with the first column pinned (no vertical sticking there). Below 720 every row becomes a card and each cell gets its column label (`cardLabel` to shorten it); the action button stretches.
- Use the plain `Table` for spec sheets; use CompareTable whenever rows are things to pick from.
