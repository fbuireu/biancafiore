# src/ui/styles

## Tokens

- The colour tokens are not registered with `@property`, and the docs test rejects one that is (ADR 0008). A registered colour stops falling back through the theme when unset, and a theme switch would interpolate it instead of flipping it.
- `--black` flips to white in the dark theme, which is why the dialog's scrim reads `--scrim` instead.
- `--page-gutter` and its `-start` and `-end` forms are not registered, because their `cqi` has to resolve against the container of the element that reads them.
- The `--grid-*` tokens are widths, never a query condition, because a container query cannot read a custom property in its condition.

## Cascade and containers

- `inverted-color-scheme` is a runtime contract as well as paint: `backgroundObserver` observes every `.inverted-color-scheme` on the page and inverts the logo and the menu button while the midline of the header's bar is over one. A new inverting section needs no edit in the header.
- There is deliberately no `page--tag`. `getPage` takes the first key of `PAGES_ROUTES` that `isWithin` matches, and `TAGS` comes before `TAG`, so a tag page shares the `tags-page` container. `/articles/<slug>` resolves to `article` only because `ARTICLE` comes before `ARTICLES`. Reorder the object to separate them, and expect `_tag.css` to need updating.
- The routes with no page container are `tag`, `404` and `500`. The error pages have none because `errorLayer` sizes itself off the viewport.

## Legacy censuses

These lists can only shrink, and the docs test holds each to the code.

- There is more than one section-title vocabulary, and `.editorial-section-title` is the canonical one. Merging `.section-title` into it is a visual change to every component still on it, and those are `blogPreview`, `relatedArticles` and contact's `tabs` (the tab strip's `h4` would break under the display treatment). To retire one, move its markup to `.editorial-section-title` and strike it from this sentence. When the sentence is empty, delete `.section-title` from `global.css`.
- Some `font-size` declarations under `@modules` are neither on the ladder nor container-scaled, and they sit in `errorLayer` (both on `.error-layer__ghost`, `44vw` dropping to `60vw` below 640px). The decorative glyph takes a larger share of a narrower screen, which a `clamp()` growing with the width cannot express.

## Gotchas

- The stretch arrow's rest shape lives in `svg/stretch-arrow.svg`, and `StretchArrow.tsx` reads its paths from it. The hover tokens in `variables.css` keep the path commands of the rest path, because a `d` only morphs between paths of the same shape and otherwise flips.
- To morph an arrow, a trigger declares `--stretch-arrow: hover` in its hover state, and a style query in `global.css` does the rest. That lets a trigger reach an arrow a mixed-in class could not, such as the card's sibling `~ .article-card__item`.
- The `::scroll-marker`, `::scroll-marker-group` and `:target-current` rules in `slider.css` are written flat, never nested. lightningcss does not know them, and with `errorRecovery` on it drops the parent selector from a nested rule, which once put a bare `::scroll-marker` on every page.
- A `.reveal-once` child has to be something `transform` applies to, which is why `_tags.css` gives the tag link `display: inline-block`.
- Fusing drops `.reveal--fade` and `.reveal--on-load` to one class of specificity, so they win only by source order: keep them after `.reveal` in the file.
- An `animation-timeline` goes inside `@supports (animation-timeline: …)` and `@media (prefers-reduced-motion: no-preference)`. Without the feature, `animation: x both` runs in zero seconds and holds its last frame, and a scroll timeline ignores the duration the reset shortens. A layout that holds only while the timeline runs goes inside the same block: `project-section.css` fixes each image in place there, and outside it lays the image out beside its text in flow.
- `@view-transition { navigation: none }` under reduced motion stops a cross-document transition. `navigation` is a descriptor of that rule, not a property, so writing it on an element does nothing. Chrome can skip the transition when the stylesheet carrying the rule is not cached yet, as on the first visit to a legal page or right after a deploy.
- A custom property that holds `sibling-index()` or `sibling-count()` must be `@property`-registered. Unregistered, the function resolves wherever the value lands, so a child gets its own index. Registration also serves as the fallback: a browser without the function takes the initial value.
- The tree-counting functions count 1 for every SVG child in Chromium, so `themeToggle`'s dots use `data-index` + typed `attr()` with an `nth-child` fallback. `.reveal` reads `data-reveal-index`, because its stagger runs across parents. Both functions count element siblings, not matching ones, so an item after a `<header>` carries a `- 2`.

## Safe areas

`Seo.astro` renders the one viewport meta, `width=device-width,initial-scale=1,viewport-fit=cover,interactive-widget=resizes-content`, so everything pinned to an edge reads a `--safe-*` token for the inset it must clear.

- A component that keeps its own gutter inside `.common-wrapper` sets the wrapper's `padding-inline` back to `0` and takes `max()` itself, so the two never add up.
- The cookie preferences modal pads its full-screen form with the insets itself, because the package's own paddings are `!important` and a layer cannot override them.
