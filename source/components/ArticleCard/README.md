# ArticleCard

Blog article teaser, with or without an image.

- Props: `title`, `date`, `href`, `image` (URL; `null` shows the placeholder; omit for the text-only style).
- Surface: same as ProductCard — `radius-md`, `shadow-md`, `shadow-lg` on hover, no border.
- The image is a cover: it fills the whole image area (`object-fit: cover`) and is cropped, never letterboxed. Use landscape covers; 16:9 by default.
