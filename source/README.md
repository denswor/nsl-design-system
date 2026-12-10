NewServerLife sells refurbished and new server hardware: servers, chassis, storage, components, plus cloud, colocation and ITAD services. Buyers are IT managers and engineers who compare specs line by line. The interface is technical, dense and calm; the brand appears in one place on the screen, where the buyer should act.

## One CTA

- Each view has **one** filled `brand-default` action: the thing the page is for. Product page: "Add to Cart" or "Configure". Configurator: "Add to Cart". Cart: "Go to Checkout". Modal: its confirm button.
- Every other action steps down: `primary-subtle` (outlined, `border-brand-subtle`) for repeated actions in lists (each product card's "Add to Cart"), `ghost` for the secondary choice beside the CTA ("Cancel"), `text` for tertiary.
- Never place two filled brand buttons side by side. If a second action seems just as important, the view needs to be split.
- The header's Catalog button is global chrome and does not count toward the page's CTA.
- Brand color elsewhere marks **state**, never decoration: the active tab, the current page, a checked control, the selected configurator row, focus. Don't tint headings, icons or backgrounds with brand color to "add life".
- The blue `secondary-default` is information, not action: prices, links, the info notification. It does not follow the theme.

## Themes

- Two themes, the same components: `primary` (pink `#b91f69`, the default) and `secondary` (blue `#1d6cbe`). Set `data-theme="secondary"` on any wrapper to switch everything inside it. There are no `Secondary` component copies in code. The Figma file's sibling sets (Tabs, Pagination, Dropdown, Form Field, Configurator Row…) collapse into one component each.
- Surface is a separate axis. Components that sit on the brand gradient or a dark band (Breadcrumbs, top nav, Footer, Dialog close button) read `on-surface-*`. Wrap the dark area in `.nsl-on-dark` and they switch to `on-dark-*` automatically. Never add a `dark` prop to a component.
- Components consume **semantic** tokens only (`brand-*`, `text-*`, `bg-*`, `border-*`, `input-*`, `control-*`, `tag-*`, `icon-*`). Primitives (`primary-500`, `neutral-200`…) exist so semantic tokens can alias them. If no semantic token fits, add one; don't reach for a primitive.

## Color

- Text: `text-primary` (navy `#18304c`) on `bg-default`, `bg-subtle`, `bg-muted`. `text-secondary` for meta, placeholders and captions. `text-disabled` only for disabled labels.
- Surfaces: `bg-default` (white) for page and cards, `bg-subtle` for image wells and bands, `bg-muted` for quiet fills. Hairlines and input borders are `border-default`.
- Prices are `secondary-500` (blue): current price bold, old price struck through in the same blue at body size.
- Status: `status-success|warning|error` are loud and only for icons, filled tags and error borders. Messages on a tint use the paired `tag-*-subtle-bg` + `tag-*-text`, all at least 4.8:1. Warning text on a filled warning tag stays `neutral-700`, never white.
- The brand gradient (`gradient-blue` → `gradient-sky` → `gradient-violet` → `gradient-magenta`, 0/25/75/100%) is used in exactly three places: the header top bar, the footer (under a 50% `black-alpha-50` veil) and the logo. Don't put it on buttons, cards or section backgrounds.
- Known exception: white label on `secondary-hover` is 3.6:1. It's kept as in Figma and flagged in its token note.

## Type

- Two families from Google Fonts: **IBM Plex Mono** (`mono`) for headings and technical labels, **IBM Plex Sans** (`sans`) for body, buttons and forms.
- Headings use `heading-*` (Mono SemiBold, tight tracking). Product names are headings, in Mono: "Dell PowerEdge R6525 10SFF NVMe".
- Body copy is `body-md` (16/24). Specs and secondary copy are `body-sm` (14/20). Dates and captions are `body-xs`.
- Field labels are `label-md`. Filter group titles and tab labels are `heading-xs` (Mono Bold 14).
- Top-nav items and breadcrumbs are `mono-2xs` / `mono-xs`, uppercase.
- Mobile (below 720px) has no separate type scale: dense components step down one size (card title `heading-md` → `heading-sm`, page H1 `heading-2xl` → `heading-lg`, list titles `body-md` → `label-md` (in mixed result lists every title — product, article, page — is the same Mono size and weight), excerpts `body-sm` → `body-xs`).
- Prices: `heading` family at 28/32 Bold for the current price (product card), with "from" / "starting at" in `body-lg`-weight Regular 18.

## Copy

- Interface copy is English, sentence case for buttons and labels ("Add to Cart", "Request for Quote", "Go to Checkout" keep the Title Case the site already uses for CTAs).
- Lead with the hardware: model, form factor, drive bays ("12LFF", "2x 7.68TB SFF 2.5\" (Hot Swap)"). Write units the way buyers write them: `1U`, `768GB 2666MHz`, `2x 6140 2.3GHz = 36 Cores`.
- Prices are USD with a thousands comma: `$6,560`. "from" or "starting at" before a configurable price.
- Badges are short and uppercase: IN STOCK, HOT PRICE, NEW, ON REQUEST, PRECONFIGURED, -40%.
- No emoji, no exclamation marks except in confirmations ("Payment successful. Thank you for your order!").

## Spacing, radius, elevation

- Spacing steps of 4: `space-4` … `space-96`. Cards pad `space-24`; inputs pad `space-16` horizontally; sections sit `space-64` apart.
- Radius: `radius-md` (8) for buttons, inputs, menus, notifications; `radius-sm` (4) at size sm; `radius-full` for tags and badges; `radius-xl` (16) for modals; `radius-md` (8) for every card (product, model, article, review, content cards); `radius-xs` (2) only for small marks (mini tags, focus outlines).
- Elevation: `shadow-md` for cards, `shadow-lg` for hover and menus, `shadow-xl` for modals. No borders and shadows together on the same card.
- Focus: inputs and buttons show `shadow-focus` (3px `brand-focused` ring) plus a `brand-default` border on inputs.

## Layout

| Breakpoint | Width | Columns | Gutter | Side margin / container |
| --- | --- | --- | --- | --- |
| wide | 1680 and wider | 12 | `gutter` 30 | `grid-margin-wide` 75, `container-wide` 1530 |
| desktop | 1440–1679 | 12 | `gutter` 30 | `container-desktop` 1170 centered |
| tablet | 1024–1439 | 12 | `gutter` 30 | at least `grid-margin-tablet` 35; fluid (`container-tablet` 954 at 1024) up to 1170 |
| tablet-portrait | 720–1023 | 8 | `gutter-tablet-portrait` 24 | `grid-margin-tablet-portrait` 32 |
| mobile | below 720 | 4 | `gutter-mobile` 16 | `grid-margin-mobile` 16 |

- Breakpoint tokens: `breakpoint-tablet-portrait` 720, `breakpoint-tablet` 1024, `breakpoint-desktop` 1440, `breakpoint-wide` 1680. 720 is the same edge the components use for their mobile step.
- Pages sit in `.nsl-container`, which applies the container and margins above. Blocks align to columns: a two-column hero is 6 + 6 from 1024 and 5 + 3 at tablet-portrait; a row of cards takes 3 or 4 columns each.
- `LayoutGrid` overlays the grid on a page or a preview to check alignment and picks the breakpoint from its own width. Show it from a toggle; it never ships in production UI.
- Figma: layout grid styles `Grid/Wide Desktop (1680)`, `Grid/Default Desktop (1440)`, `Grid/Tablet (1024)`, `Grid/Tablet Portrait (768)`, `Grid/Mobile (320)`, bound to the `layout/<breakpoint>/…` variables in Primitives.
- Header is 112px (40px gradient top bar + 72px row). The page body starts on `bg-default`.

## Iconography

- Line icons from the **Feather** set at 1.5px stroke (`icon-stroke-1-5`) in 16/20/24px; 14px icons use 1px. Color via `icon-*` tokens; inside a button or tag the icon takes the text color.
- Hardware specs use the custom **ph-*** set (`ph-cpu`, `ph-memory`, `ph-drives`, `ph-hdd`, `ph-network`, `ph-fan`, `ph-size`, `ph-db`). Header actions use **nsl-*** (`nsl-search`, `nsl-shopping-cart`, `nsl-user`, `nsl-gear`). `flame` marks HOT PRICE.
- In code, use the `Icon` component (`<Icon name="server" size={20}/>`): it carries every icon the components use, drawn with `currentColor`. The SVG files under Assets → Icons are the same icons for design tools, drawn in `text-primary`.

## Components

- Load React 18, then `components/bundle.css` and `components/bundle.js`; everything is on `window.NSL`.
- Sizes are `xl | lg | md | sm`, with `lg` as the default for buttons and inputs, matching Figma.
- Variable-length lists (specs, tags, badges) are arrays in props. The Figma "Show Spec 1-6 / Show Tag 1-8" reserve-slot booleans are a Figma workaround and have no equivalent in code.
- Filled `Button variant="primary"`: one per view (see One CTA).
- Catalog and model pages (2026-12-08): one comparison look, `CompareTable` (name link + Mono meta, tags with NVMe in `secondary` outline, status badges, price, row action); filters as one `FilterBar` line of `FilterSelect`s with the result count and the Grid / List / Compare `ButtonGroup` on the right; `DriveBays` for drive cages (NVMe blue, never pink); `PageNav` for the sticky in-page bar under the header.
- Actions inside cards, list rows and table rows go in three steps: `primary-subtle` at rest, brand border while the row / card is hovered or focused, filled primary on the button's own hover.



## Search

- The results page title is the query alone: SearchSummary (`heading-2xl` Mono) with the result count and the spellings the search also matched. Breadcrumbs above it end with "Search results for".
- Search result rows may carry no specs or price (the index may not have them): then SearchResult shows only the button, 176px wide on every row.
- When results can be split by type, show sections in this order: Products (ProductCard grid, "View all" to the filtered catalog), Articles and solutions (ArticleCard), Site pages (SearchResult `kind="page"`). Each section opens with SectionHeader and a count.
- When the engine returns one mixed list ordered by relevance, render every row with SearchResult; its `kind` sets the density (product, article, page) on one shared media column.
- Filters read from the query are FilterChips above the results, removable one by one.
- Rows and cards in results use `primary-subtle` buttons. The page's one filled button, if any, is Apply Filters or the configuration request.
- Query terms in result titles are highlighted in `brand-default`, the same as PredictiveSearch.

## Help requests

- A help request ("Ask a specialist", "Configure assistance") starts with the buyer's own words: a Textarea and a FileAttach for a spec or RFQ come first. Structured questions are optional and sit below, folded into one Disclosure ("Add details to speed things up · Optional").
- Attach context automatically and say so: ContextCard with the current build ("Your current build is attached automatically"), never a field asking the buyer to re-type it.
- Optional details stay short: "Where are you stuck?" as a multiple ChipGroup (preselect the section the request was opened from) and a stepped budget Slider (`stepMarks`, `ticks`, `valueText`) with a "No fixed budget" Tag beside it.
- Contact fields are always visible: Name, Work email, Phone (Input), each full width and stacked one under another — work emails get long, so never put email and phone side by side. Channel and timing are single ChipGroups: Phone call / Email / WhatsApp and Today / No rush. No time zone or call-time pickers.
- Desktop: a Drawer opened from an EdgeTab (no scrim, the configurator stays usable) or a Modal with StepProgress for up to three steps. Mobile: a BottomSheet on one screen; two short choices side by side with ChipGroup `fullWidth`.
- The panel's footer holds its one filled button, "Send to a specialist", with a one-line note under it. After sending, the body becomes EmptyState `tone="success"` ("Message sent") and the button steps down to "Back to configuring".
- What the manager receives: the request in a Modal-like card, the configuration as a DescriptionList `divided`, optional details as Tags.

---

## Consuming this system (generated — do not edit)

Every path named below is under `project/` in this design system: read `project/api/tokens.md`, not `api/tokens.md`.

`components/bundle.js` defines `window.NSL` (76 components); `components/bundle.css` is its stylesheet; `tokens.css` is every token as a CSS variable plus `@font-face` for the fonts. `components/bundle.css` reads its variables from `tokens.css`. The bundle needs react 18 (not packed in this system: bring your own copy) (`window.React`), react-dom 18 (not packed in this system: bring your own copy) (`window.ReactDOM`), loaded before it. Build any UI by mounting these components; never hand-build a control or draw an icon the system provides.

- **Standalone page:** inline `tokens.css` and `components/bundle.css` in a `<style>`, then the library files and `components/bundle.js` as classic scripts (a file containing `</style`, `</script` or `<!--` breaks an inline element: write the sequence `<\/style`, `<\/script` or `\x3C!--` in your copy, or load that file by URL).
- **Design canvas:** bring `tokens.css`, `components/bundle.css`, `components/bundle.js` and `components/index.d.ts` (for the editor’s props panel) onto the canvas in full, as the canvas type’s design-system components reference says (a server-side copy first where it offers one); in each artboard that uses this system, right after the `support.js` line, load `tokens.css` first, then the stylesheet, then the script; skip the library files (the artboard supplies React); mount with `<x-import component-from-global-scope="NSL.<Comp>" …>`.
- **Slides deck, or any surface that cannot run the bundle:** tokens and fonts — the values are on `api/tokens.md`; the deck takes `tokens.json` by file path for its colour pickers, and fonts as “Fonts” below says.

Fonts: one file per family is enough (below: the upright face nearest regular weight; bold and italic synthesize). Fetch it as the fetch column says (Artifact tool `read`, that id or path as `path`), upload it as an asset (`publish`, `file_path`, `asset:true`) and declare it with an `@font-face { font-family: "<family>"; src: url(<uploaded>) }` rule.

- **Design canvas:** bring a font that is kept by id, or was not copied, as for any other page, with its `@font-face` in the artboard after the `tokens.css` link; the linked `tokens.css` cannot load it.
- **Slides deck:** for each family you use in the deck (`faces` holds at most the number of typefaces Slides’ `deck-files.md` gives), install its file with the system and name the path it lands on as that family’s `src` in `project/deck.json` `faces`, under the key in the Slides column. A deck takes a font as a file only under the rule in Slides’ `fonts.md` (no space or leading underscore in its path, for two): any other font, or one kept by id, is uploaded as `fonts.md` says.

| family | file | fetch | CSS | Slides `faces` key |
| --- | --- | --- | --- | --- |
| IBM Plex Mono | `fonts/IBMPlexMono-Regular.ttf` (weight 400) | `read 088f4807c498f78fe0a4736369741f47` | `var(--font-mono)` | `ibm-plex-mono` |
| IBM Plex Sans | `fonts/IBMPlexSans-Regular.ttf` (weight 400) | `read 4564132fe0fe85bbe176233e47a0d791` | `var(--font-sans)` | `ibm-plex-sans` |

**Read, per thing:** a component’s props, parts and examples: `api/components/<Comp>.md`; token values: `api/tokens.md`; stored assets and their paths: `api/assets/<Group>.md`. After this README, fetch the cards and fonts you need in ONE message as parallel calls — none depends on another.

**Two rules.** Before you use a thing — a component, a token group, an icon, an asset — read its card from the index below; a value you did not read from a card is a guess. `tokens.json`, `manifest.json`, `components/index.d.ts` and `design-system.json` are sources for tools: hand them over. `components/<Comp>/README.md` and `assets/<Group>/README.md` are the long-form second read a card links to; `SKILL.md` and `artifact-type/` beside them are authoring guidance, not needed to consume the system.

## Index (generated — do not edit)

**Tokens**

- `api/tokens.md` — Every token: text, fill, border, palette, type, spacing, radius, shadow, layout, icon-stroke. (30.3k)

**Icons and assets**

- `api/assets/Logos.md` — 4 files, by asset id. (1.5k)
- `api/assets/Icons.md` — 68 files, by asset id. (6.3k)
- `api/assets/Social.md` — 4 files, by asset id. (1.1k)

**Components** (`api/components/<Comp>.md`, 76)

- **Foundations**: `Icon` — Line icon from the NSL set, drawn with currentColor · `Logo` — The NewServerLife logotype: gradient mark plus wordmark, or the mark alone
- **Actions**: `Button` — Button for actions; primary is the page's one call to action · `ButtonGroup` — Segmented control: one choice from two to five options that switch a view in place · `Link` — Inline text link in brand color, solid or dashed underline · `CloseButton` — 32px icon button with an x, used in Modal, Notification and drawers · `EdgeTab` — A vertical tab pinned to the edge of the viewport that opens a Drawer, for help that should be one click away on every screen
- **Navigation**: `CatalogButton` — The header's catalog trigger: gear icon, CATALOG, "Build your server" · `Tabs` — Switches between panels of one page (Overview, Specs, Reviews) · `Pagination` — Page navigation for catalog listings · `Breadcrumbs` — Path to the current page in uppercase Mono, arrow separators · `StatusIndicator` — Live-chat availability in the header top bar: a green dot and "WE'RE ONLINE" · `Header` — Desktop site header: gradient top bar (nav, online status, email, phone) over the main row (logo, Catalog, search, SAM registered, account, cart) · `SamRegistered` — Header button after the search field linking to the SAM-registered vendor page · `CatalogMenu` — Desktop mega menu that opens under the header when Catalog is clicked (Figma: Navigation Update / Dropdown Frame v3) · `NavHeading` — Generation heading inside catalog navigation ("14th Generation" + Rackmount) · `NavModelLink` — Model link inside catalog navigation: name, size tag and optional promo chips (Figma: Nav Level Last New) · `MobileHeader` — 48px mobile header: menu and logo on the left, search and cart cells on the right · `MobileNav` — Mobile menu that opens under MobileHeader (pass it as menu) · `HeaderCart` — Header cart link with item count badge · `TopNavItem` — One item of the header's gradient top bar: Mono 12 uppercase, bold with underline when active · `CloudDropdown` — The 3HCloud promo that opens under the Cloud item of the header top bar on hover (Figma: Cloud Dropdown) · `HeaderAccount` — Header account link (user icon, optional label) · `StepProgress` — Segmented progress for a short multi-step form, with "Step 2 of 3 · Details" under it
- **Forms**: `Input` — Text field with label, helper text and error (Figma: Input Label + Input Field + Helper Text = Form Field) · `SearchField` — Site search box: placeholder "Search here...", search icon as the submit button · `PredictiveSearch` — Suggestion panel under SearchField while the user types: results grouped by category, the typed text highlighted in brand color · `Select` — Dropdown select, single or multiple (Figma: Dropdown Trigger + Option Item = Dropdown) · `Checkbox` — Checkbox with label · `Radio` — Radio button with label for one choice in a set · `Toggle` — On/off switch that applies immediately (no Save button) · `CheckboxGroup` — A labelled set of checkboxes; the value is an array · `RadioGroup` — A labelled set of radios; the value is one option · `NumberStepper` — Quantity input with minus / plus buttons · `Slider` — Single value or range slider on a brand track · `PriceRange` — Price filter: from / to inputs joined above a range slider (Figma: Slider Compact Input) · `Textarea` — Multi-line text field for messages and descriptions, the Input box grown to several lines · `FileAttach` — Attach files to a form: a dashed drop zone that becomes a list of attached files, each removable · `ChipGroup` — A labelled set of selectable pills for picking one or several short options in a form
- **Layout**: `Footer` — Site footer on the brand gradient under a 50% black veil: top nav, three link columns, the 3HCloud promo, legal row; contacts, logo and socials on the right · `LayoutGrid` — Overlay of the page grid for checking a layout against its columns; a design aid, never shown in production UI
- **Display**: `Tag` — Compact label for categories, filters and "suitable for" lists · `ProductBadge` — Availability and promotion badge on product and model cards · `CountBadge` — Small number badge: cart count, "Suitable for (6)" · `Avatar` — Initials or photo in a circle, used in reviews and account · `StarRating` — Read-only star rating in rating-star amber · `Price` — Price block in secondary-500 blue: prefix, current price in Mono Bold, struck old price, unit · `SpecList` — Hardware spec lines: icon, Mono key or bold cage label in front of the value · `Accordion` — Expandable sections for FAQ, warranty terms and long specs · `Table` — Data table for full specs and comparisons · `Disclosure` — One collapsible section of a form for optional extras, closed by default, with a one-line summary of what's inside · `DescriptionList` — Term / value rows for read-only details: a configuration summary, a request's fields, order data
- **Feedback**: `Notification` — Inline message banner on a tinted background (not a toast) · `Toast` — Floating confirmation after an action ("Added to cart"), white with a status icon · `Tooltip` — Short hint on hover or keyboard focus (tap on the default info icon) · `Popover` — Small panel that opens on click next to its trigger · `EmptyState` — Shown when a list, search or cart has nothing to show · `Modal` — Dialog over a scrim · `Skeleton` — Loading placeholder with a shimmer (static when reduced motion is on) · `Drawer` — A panel docked to the side of the page, for tasks the buyer does next to what they're looking at — asking a specialist while configuring · `BottomSheet` — A mobile sheet that slides up over a scrim, for short tasks that shouldn't leave the page: a help request, filters, a quick choice
- **Media**: `ImageFrame` — Image in a fixed ratio on bg-subtle, with an icon placeholder when there's no image · `ProductGallery` — Main product image with a thumbnail strip
- **Cards**: `ProductCard` — Catalog card for a server or part: badges, image, Mono title, specs, price and one action button · `ModelCard` — Horizontal card for a server model in model listings: image \| cage specs + "Suitable for" \| price and action · `ReviewCard` — Customer review: avatar, name, date, stars, four-line excerpt, Read more · `ArticleCard` — Blog article teaser, with or without an image · `ContextCard` — A quiet card that shows what the system attaches for the buyer: the current build, an order, a quote
- **Commerce**: `ConfiguratorRow` — One selectable option in the server configurator: selector, name, info, tag, quantity, prices · `CartDropdown` — Mini cart under the header cart icon: items, total, Go to Checkout · `FilterPanel` — Catalog filter sidebar: checkbox groups, price range, Apply Filters · `CartLineItem` — One line in the cart: name, meta, price, remove
- **Search**: `SearchSummary` — Title block of the search results page: the query as the H1, the result count, and the spellings the search also matched · `SectionHeader` — Heading for a block of a page: Mono title, an optional count, and a "View all" link or controls on the right · `SearchResult` — One row of the site search results list: a product (chassis, model, preconfigured server, part), a blog article or a site page, each with the density it needs · `FilterChip` — An applied filter shown above a listing, removable with its x button
