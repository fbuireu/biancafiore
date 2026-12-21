# src/ui/modules

## Scripts and navigation

- Every navigation is the browser's own ([ADR 0025](../../../docs/adr/0025-navigation-is-the-browsers-own-with-cross-document-view-transitions.md)), so a bundled script runs once per page and calls its initialiser as it loads, and nothing else wires anything. Neither does the module it imports: a listener registered at the top level of a `utils/` file makes the wiring unfindable from the component. The `astro:` events belong to the `ClientRouter`, which no page renders, so they never fire.
- The speculation rules prerender on hover only the content routes the Workers cache answers, so a prerender costs the Worker no render. Never add `/contact`: its reCAPTCHA and Calendly would load for a reader who never opens it. Content pages send no `Cross-Origin-Opener-Policy`, because Chrome activates a prerendered page that has one without its view transition.
- A prerendered page runs its bundled scripts before anyone sees it, so a script that reports a visit or calls a third party starts through `onceActivated`.
- `BlurImage` writes a view-transition name as a plain `style`, never Astro's `transition:name`. That directive compiles only where it is written out in the template, and with no value it names the element itself, which made every image a capture layer and morphed unrelated images into each other.
- A card's transition name is applied only to the one card that is needed, on `pageswap` or `pagereveal`, and every card is unnamed first, because the back/forward cache restores a page with the names it was left with. The script is inline because `pagereveal` fires before the first paint, which a bundled module can miss.
- The reading-progress bar follows the `--article-body` timeline that `_article.css` names. The name has no constant and no test reads both stylesheets, so renaming one side silently stops the bar.
- The header loads GSAP when the first click needs it, so its 70 KB stays off every page's first load. The docs test rejects a static `gsap` import under `core/`. `contact/` imports it statically because the form island is the only reader of that page.

## Article body

- The body is rendered by `emdash/ui`'s `<PortableText>` ([ADR 0023](../../../docs/adr/0023-portable-text-renders-in-the-ui-through-emdash.md)). EmDash's components carry their own scoped `<style>`, whose margins beat the body's unlayered rules, so `_article.css` sets the article's rhythm on them from `.page--article`.
- EmDash's `iframe` block carries a width and height only for a video. A generic iframe carries none, so `_article.css` sizes its `.emdash-iframe` instead.

## Islands

There are only two hydration roots in the whole site: `WorldGlobe` in [`LittleMoreOfMe.astro`](./about/components/littleMoreOfMe/LittleMoreOfMe.astro), `ContactFormProvider` in [`Tabs.astro`](./contact/components/tabs/Tabs.astro). Every one is `client:load`, so a page that renders neither ships no React (ADR 0009).

- `WorldGlobe`'s inner component reads `window`, so the root wraps it in `<Suspense>` and the inner component opens with `use(browser())`. The server then emits the fallback at the canvas's height, and hydration raises no recoverable error.
- `react-globe.gl` parses only hex, rgb and hsl colours. `worldGlobe/utils/palette.ts` reads the colour each token resolves to back off a canvas, which handles `light-dark()`, `color-mix()` and oklch, and reads them again when `data-theme` changes.
- `getRecaptchaToken` is absent, not failing, while reCAPTCHA is still loading, and a submit before then does nothing. Merging the two states into one function that answers `undefined` would turn "the script has not loaded" into "you are a bot" for a visitor who submits quickly.
- The cookie banner is not an island, because its library needs no framework. `initCookieConsent` resets the library before it runs it, because `run` does nothing while the library believes it is already running.

## Content and the browser

- A reference is resolved against a list of Articles already read (`resolveArticle`, `resolveArticles`), never by a live read per reference, because each live read maps the whole collection.
- Bianca's address is decoded in the browser and never server-rendered, which is the whole point of the base64. The listener answers a trusted click only, so a script cannot dispatch its way to the address.
- Restoring the `?tab=` a URL asks for touches no history, and a click publishes the tab with `replaceState`. A restore that pushed an entry would trap the reader: Back would reload the page and push the tab again.
- The Calendly frame follows the booking page's height: `data-resize="true"` makes the page post its height, and the vendor's `widget.js` applies it. A `postMessage` is outside the CSP, so the policy needs nothing for it.
- zod reaches the browser only on `/contact` and in the globe, which already load its shared chunk of about 25 KB gzipped. Anywhere else a browser module compares literally (`readTheme`, `isColumnsEnabled`, `isGreenHost`), because the chunk would cost more than the yes-or-no it checks.
- The site opens light whatever the operating system prefers, and `prefers-color-scheme` is read nowhere. Only a click on the toggle persists, so a first visit stores nothing.
- The default share image is a 1200 by 630 card cut from the portrait: a 994 by 522 window taken 130 pixels down, scaled to 1200 by 630 and saved at quality 78, about a tenth of the portrait's weight.
