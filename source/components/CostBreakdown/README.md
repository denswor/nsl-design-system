# CostBreakdown

How an automatically calculated amount is made up: item | quantity × unit price | amount, then a total and a short note. First use: licence packs in ConfiguratorPanel (2026-12-11).

- Props: `lines` (`{ label, qty, unit, amount }` or `{ label, detail, amount }`), `total` (`{ label, amount }` or `{ label, text }`), `note`, `noteTone` (`success` | `warning`), `noteIcon` (default `check`, `false` hides it), `caption` and the column headers for screen readers.
- A real `<table>`: the caption and header row are visually hidden, rows are `th scope="row"`, the total is in `tfoot`.
- Typography: body-sm 14/20, tabular figures. Quantity × unit in `text-secondary`, amounts `text-primary`, total line 600 16/24. Lines are split by `border-default` hairlines; no zebra, no card.
- Quantities are calculated, never edited here: no steppers. For choices with quantities use ConfiguratorRow.
- Under 480px of its own width (container query) each line stacks: item name, then quantity × unit on the left and the amount on the right. No sideways scroll at 320.
- Note: a short sentence about what the total covers ("Covers all 24 physical cores"), `success` tone for a complete result.

```js
h(NSL.CostBreakdown, {
  lines: [{ label: '16-core license', qty: 1, unit: 1176, amount: 1176 }, { label: '2-core license', qty: 4, unit: 147, amount: 588 }],
  total: { label: 'Core license total', amount: 1764 },
  note: 'Covers all 24 physical cores', noteTone: 'success'
})
```
