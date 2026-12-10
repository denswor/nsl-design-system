# FilterSelect

Multi-select dropdown for catalog filters: looks like `Select`, but the trigger keeps its group label and shows how many options are picked.

- Trigger: group label (semibold) + brand `CountBadge` with the number picked + chevron; the border turns `brand-default` while anything is picked. `display="values"` (default) also lists the picked labels after the badge, truncated with an ellipsis; `display="count"` keeps only the badge and puts the picked labels in the tooltip, so a row of `sm` filters stays on one line.
- The trigger grows with its content: `md` from 150 to 420px, `sm` from its content to 240px (override with `--nsl-fselect-min` / `--nsl-fselect-max`).
- Menu: `nsl-option` rows with a checkbox, the label and a result count on the right (`count`). An option with `count: 0` or `disabled` is greyed out and can't be picked unless it is already picked, so a filter never leads to an empty list. A Reset link at the bottom clears this group.
- Props: `label`, `options` (strings or `{value, label, count, disabled}`), `value` / `defaultValue` (array), `onChange(values)` (values keep the options' order), `size` = `md` | `sm`, `display` = `values` | `count`, `resetLabel`, `open` / `onOpenChange`, `disabled`.
- OR inside one FilterSelect, AND between FilterSelects. Closes on Esc and on a click outside.
- Put a row of them in `FilterBar`.
