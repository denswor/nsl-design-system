# ConfiguratorRow

One selectable option in the server configurator: selector, name, badges, info, quantity and the commercial block (Price variant "line").

- Props: `label`, `selector` = `checkbox` | `radio`, `name`, `selected` / `defaultSelected`, `onSelect`, `info` (tooltip), `badges` (see below), `tag` (legacy: one inline badge), `meta` (free slot under the name), `description` (secondary line under the name), `price`, `oldPrice`, `pricePrefix` ("From"), `priceText` (a price that is words: "Ask manager", "On request"), `unit` (only for rows without a stepper, e.g. "/mo"), `quantity` / `defaultQuantity`, `onQuantityChange`, `stepper` (`false` hides it), `min` (default 1), `max`, `maxHint`, `stepperSize`, `reserve`, `flash`, `error`, `warning`, `incompatible`, `disabled`, `mobile`.
- Selected: `brand-subtle` background, 1px `border-brand` outline as an inset shadow (takes no space), `radius-sm`. The checked control stays the primary state indicator.
- Smart dividers: rows sit 4px apart; a 1px `border-default` hairline is drawn in that gap only between two plain rows (pure CSS, `:has(+ …)`).
- States, lowest to highest: default, hover (`bg-subtle`), incompatible (muted name + icon with the reason), selected, warning (amber), error (red, red checkbox), focus-visible, disabled (greyed, badges muted). Warning, error and incompatible reasons sit in a focusable icon with a light tooltip (Tooltip `tone="light"`; `statusTone="dark"` switches back). Badges are never used for errors or warnings.

## Price arithmetic (stage 2, 2026-12-10)

- Selected row with a quantity: `[ − | 4 | + ] × $800 = $3,200`. The stepper is the first factor, so there is no "pcs." and no "/ ea.". The formula stays at quantity 1.
- Not selected: the unit price alone (regular weight). A row without a stepper shows its amount (semibold).
- Typography (Price variant "line"): unit price `text-primary` 400, total `text-primary` 600, × and = `text-secondary` 400, old price struck, `text-secondary`, 12/16, no opacity. Tabular figures. The total is never struck.
- Discounts: the old price sits above the current price. In a formula it sits above the unit price, off the formula axis; the row gets 12px vertical padding instead of 8 to make room, other rows keep their height.
- `reserve` = `{ unit, total, old, qty }`: strings for the widest values of the group (for example the biggest unit price and price × max). They are laid as invisible ghosts under the real values, so the stepper, × and = keep one position from row to row and from 1 to max, and unit and total columns align right. Pass one reserve to every row of a group. Default: built from the row's own price, old price and `max` (99 when none).
- `flash`: the total briefly turns brand-coloured (400 ms, color only, no motion) when it changes; fast clicks restart it; off under `prefers-reduced-motion`.

## Badges

- `badges: [{ label, placement: 'inline' | 'block', color, variant, icon }]`. The placement is explicit: no guessing from the text length.
- `inline` (default; SALE 6%, NEW): a 16px uppercase pill (`Tag` sm, filled primary) right after the name, in the text flow. It never breaks inside and wraps to the next line as a whole. The 6px gap (12px before a text badge) is the name's end margin (`.nsl-crow__label`), not the badge's start margin, so a wrapped badge starts flush with the name (2026-12-11).
- `block` (FAST DEPLOYMENT, RECOMMENDED FOR …): a line under the name (`Tag` sm, variant text, secondary), several in a row wrap.
- Several of each are allowed. Badges show whether the row is selected or not.

## Layout

- Desktop: control | text block (name + inline badges, block badges, description, meta) | [status icon] [stepper] commercial block. The control, the whole text block, the stepper and the prices are centred on one axis.
- `mobile`: two levels. Top: control + name + badges + info. Bottom (selected with a stepper): stepper on the left, price on the right, centred together. The price form is picked from the real width left after the stepper (measured on hidden probes built from the reserve, so it does not flip as the quantity changes):
  1. inline `× $800 = $1,600`;
  2. stacked `2 × $800` over `$1,600`, with the old price on top (always used when there is a discount);
  3. fallback: the price wraps under the stepper.
- Rows without a quantity keep control | name | price, price top right. The page sets the outer inset (the configurator uses 8px).
- Option name: 14/20 on desktop, 12/16 in the `mobile` layout.
- The whole row is the hit area; the stepper, tooltips and links inside keep their own clicks.

## Panel (2026-12-11)

- `panel` (ReactNode) + `panelProps` (`title`, `live`): a ConfiguratorPanel joined under the row, rendered only while the row is selected (as a sibling, never inside the label). Used for automatic calculations tied to one option, e.g. Windows Server licence packs. See ConfiguratorPanel.
- Status tooltips on phones (`mobile`) open to the left (`align="end"`), so a bubble near the right edge never widens the page.
