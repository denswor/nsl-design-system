# PageNav

Sticky in-page navigation for long pages (pillar, catalog, model page): slides in under the site header once the page content starts, and marks the section being read.

- Props: `items` (`[{id, label, count}]`, `id` = the section element's id), `title` (left, e.g. "PowerEdge R760"; hidden below 720), `aside` (right: a price, a CTA), `backToTop` (round arrow-up button), `revealAfter` (an element id or a scroll offset in px; leave it out to show the bar at once), `progress` (each item shows how much of its section is read: passed = grey bar, current = brand bar), `active` / `onNavigate` to control it, `spy` (default true), `top` (px or selector list of what is pinned above it; default measures `.nsl-header` / `.nsl-mshell`), `inline` (static, for docs and mockups), `label` (default "On this page").
- Look: 56px, white 94% with blur, `border-default` bottom and a soft shadow. Items in Mono 14, `text-secondary`; the active one bold `brand-default` with a 3px bar at the bottom. `count` adds a pill `CountBadge` (e.g. Chassis 10).
- A click scrolls smoothly so the section lands right under the header + PageNav, and updates the URL hash. Respects reduced motion.
- Below 720: 48px, one button "On this page · current section ▾" that opens the list as a dropdown.
- Sticky parts of the page (CompareTable head) measure an open PageNav and sit under it.
