# Tabs

Switches between panels of one page (Overview, Specs, Reviews).

- Props: `items` (strings or `{label, value?, icon?, count?, disabled?}`), `value` / `defaultValue`, `onChange`, `variant` = `underline` (default) | `pill`.
- Labels are Mono Bold 14. Active tab is `brand-default`.
- `underline` for page sections; `pill` for compact switches inside a card.
- `count` shows a number after the label in `text-secondary` (the active tab's count takes the brand colour): search result types "Products 34", review counts.
- `caps` sets ALL CAPS labels (letter-spacing 0.04em), e.g. for section switches in dense blocks.
- `icons={false}` hides item icons without changing the data.
- `countStyle` = `text` (default, number after the label) | `badge` (CountBadge pill: gray, brand on the active tab) | `none` (counts hidden).
- Spacing between underline tabs: `space-24` at every width, so the labels read as separate tabs and not as one line of text. Pill tabs keep `space-8`, because their own padding already separates them.
