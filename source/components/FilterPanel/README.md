# FilterPanel

Catalog filter sidebar: checkbox or radio groups, price range, Apply Filters.

- Props: `groups` = `[{title, options, selected, type, open}]`, `price` (`[min, max]`), `priceLabel`, `onApply`, `size` = `md` (default) | `sm` (dense: 14px options, 32px price inputs, sm Apply button), `applyLabel`, `onApply={false}` hides the button for live filtering.
- `type: 'radio'` makes a single-choice group (`selected` is then one value); the default is checkboxes.
- Options are strings or `{value, label, aside, disabled}`. `aside` is a quiet second text pinned to the right in `text-secondary`: counts ("24"), prices. Keep it short and use it for every option of a group or none.
- Group titles use the option label size: 16/24 in `md`, 14/20 in `sm`, with 8px between the title and the controls.
- `collapsible`: every group (and the price) becomes a section with the title on the left and a chevron-down / chevron-up on the right; a click on the header opens or closes it. No dividers between groups: spacing separates them. In `sm` the title sits 8px from the controls, the same as above it. `open: false` on a group (or `priceOpen={false}`) starts it closed.
- Width: fills its container. The sidebar column decides the width (270px on the catalog page, full width on mobile).
- Apply Filters is filled because on mobile the panel is its own view; on desktop with live filtering, drop the button.
