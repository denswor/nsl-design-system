# Tag

Compact label for categories, filters and "suitable for" lists.

- Props: `color` = `primary` | `secondary` | `success` | `warning` | `error` | `neutral` (default), `variant` = `filled` | `subtle` (default) | `outline` | `text`, `size` = `lg` | `md` (default) | `sm`, `icon` (any name from NSL.icons) with `iconPosition` = `left` (default) | `right`, or `iconLeft` / `iconRight` directly, `selected`, `disabled`, `onClick` (makes it a toggle button).
- `variant="text"` (2026-12-10): icon + label with no plate, border or padding, in the color's text tone. For quiet properties under an option name, e.g. Fast deployment. ConfiguratorRow draws it for you from `badges: [{ label, placement: 'block', icon: 'zap' }]`; inline badges (SALE, NEW) there are 16px uppercase filled pills. Do not use tags for errors or warnings in a row: the row has its own states.
- Brand-colored tags are rare: they compete with the CTA. Default to `neutral`.
- For product availability and promotions use ProductBadge, not Tag.
