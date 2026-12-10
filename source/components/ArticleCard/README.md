# ArticleCard

Blog article teaser, with or without an image.

- Props: `title`, `date`, `href`, `image` (URL; `null` shows the placeholder; omit for the text-only style).
- Surface: same as ProductCard — `radius-md`, `shadow-md`, `shadow-lg` on hover, no border.
- The image is a cover: it fills the whole image area (`object-fit: cover`) and is cropped, never letterboxed. Use landscape covers; 16:9 by default.
- The cover links to `href` too. It is a second link to the same place, so it is left out of the tab order and hidden from screen readers; the title stays the one real link.
- On card hover the cover zooms in slightly (`scale(1.06)`, 450 ms). Off when the user prefers reduced motion.
