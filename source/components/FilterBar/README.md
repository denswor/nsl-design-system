# FilterBar

One toolbar line between two hairlines: a "Filter" caption with the sliders icon, a row of `FilterSelect`s, Clear all, and on the right the result count and the view switch.

- Props: `children` (the FilterSelects, usually `size="sm"`), `title` (default "Filter"; `false` hides it), `icon`, `showClear` + `onClear` + `clearLabel` (default "Clear all", a dashed Mono link), `count` + `countLabel` (e.g. 68 models, Mono number), `aside` (right side: a `ButtonGroup` Grid / List / Compare), `summary` (a plain text line under the bar listing the picked values; Clear all moves there), `reserveSummary` (keeps that line's height while nothing is picked, so the content below doesn't jump when a filter is applied; Clear all then always sits there), `bordered` (default true: `border-default` above and below, 12px padding).
- Three ways to show what is picked, chosen by the page: values in the triggers (`display="values"`), only counts (`display="count"`, one line), or counts plus `summary` under the bar. No chips row: it repeats what the triggers say.
- The same line is used for the chassis list on model pages (there with Tag filters on the left).
- Below 720 the caption takes its own line, the selects go two per row and the count + view switch span the width.
