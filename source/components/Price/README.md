# Price

Price block. Two families: the display price for cards (`size` lg / md / sm, `secondary-500` Mono Bold) and `variant="line"` for configurator and cart lines.

- Props: `value` (number formatted as `$6,560`, or a string), `oldValue`, `prefix` ("from", "starting at"), `unit` ("/mo"), `size` = `lg` (28px, cards) | `md` (20px) | `sm` (14px).

## variant="line" (2026-12-10)

The commercial block of a configurator row. It shows data and computes nothing but qty × value; the quantity lives in a NumberStepper outside it (ConfiguratorRow puts them together).

- Without `qty`: one price; `oldValue` sits above it (struck, `text-secondary`, 12/16, no opacity); `prefix` ("From") and `unit` in 12px `text-secondary`; a string `value` ("Ask manager") is shown as secondary text; `emphasis` makes the price semibold (a line amount).
- With `qty`: `layout="inline"` gives `× $800 = $3,200` (the stepper in front is the first factor); `layout="stacked"` gives the old price, `qty × $800` and `$3,200` on three lines, right-aligned (phones).
- Unit price 400, total 600, both `text-primary`; × and = `text-secondary`; tabular figures. The total is never struck.
- `reserve` `{ unit, total, old, qty }`: the widest strings the columns must hold, laid as invisible ghosts so the block keeps one width while the quantity changes and rows that share it line up.
- `flash`: the total turns `brand-default` and fades back to its colour in 400 ms when it changes. No motion; none under `prefers-reduced-motion`.
- Screen readers get one label per line: "4 × $800 = $3,200 (was $1,000 each)"; a struck old price reads "was $1,000".
