# NumberStepper

Quantity control: one compound field  − | value | +. White surface, one neutral frame, hairline dividers, brand icons, no shadow.

- Props: `value` / `defaultValue`, `onChange(number)`, `min` (default 0), `max`, `step`, `size`, `disabled`, `invalid`, `maxHint` / `minHint`, `itemLabel`, `compact` (legacy).
- Sizes: `sm` 32px (buttons 32, field 40, icons 16, digits 14) for desktop rows; `md` 40px (default); `lg` 36px (buttons 40, field 44, icons 16, digits 13) for touch and phone rows (Lisa 12-10: 44 was too heavy in the list; targets are 40 × 36, below the 44 × 44 guideline but above WCAG 2.2 AA's 24 × 24); `auto` is `sm` and switches to `lg` on `(pointer: coarse)`. Radius `radius-sm`.
- States: hover (button tint `brand-subtle`, frame `control-border-default`), active (`border-brand-subtle`), focus-visible (`shadow-focus` on the button, inset brand line in the field), min / max reached (the button greys out), disabled (whole control on `input-bg-disabled`), invalid (red frame and digits).
- Limit hint: with `maxHint` ("All drive bays are occupied.", "All available PCI slots are occupied.", "Maximum memory capacity reached.") the plus button stays focusable at the limit (`aria-disabled`) and shows the reason on hover, keyboard focus and tap; it is also announced through a polite status region. Without a hint the button is plainly disabled.
- Manual input: digits only (paste "12 pcs" gives 12), `inputmode="numeric"`, no browser spinners, `tabular-nums`, the value is selected on focus. ArrowUp / ArrowDown step, Enter commits, blur commits (an empty field returns to the last value), Escape reverts. While typing, an empty or out-of-range draft is allowed and shown as invalid; on commit it is clamped to min…max. The wheel never changes the value. The field is a `spinbutton` with `aria-valuemin/max/now`; buttons read "Decrease / Increase <itemLabel>".
- Validation here is client-side only. A production backend must re-check quantity, stock, compatibility and price.
- `compact`: the old 20px inline look, kept for existing callers. ConfiguratorRow no longer uses it.
