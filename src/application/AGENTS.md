# src/application

The anti-corruption layer between EmDash and the domain (ADR 0021). It is why moving the content from Contentful (ADR 0002) changed mappers and not pages.

## Mapping

- DTOs are pure on purpose: they take fetched entries and do no I/O. The line is I/O, not layering, so a DTO may import `@infrastructure/cms/entries` (the CMS types), `@infrastructure/cms/media` and `@infrastructure/images/imagePlaceholder` (a blurhash decoded in memory). The docs test enforces both.
- EmDash types stop here, and the docs test fails on one downstream. Portable Text is the exception [ADR 0023](../../docs/adr/0023-portable-text-renders-in-the-ui-through-emdash.md) makes: it is an open format, so the prepared blocks cross the boundary.
- A field the editor never filled is absent, not `null`. EmDash keeps a field the editor cleared as `""`, which `??` would pass through, so a description falls back with `|| prose`.
- An editorial flag goes through `flagOf`, because SQLite stores `0` or `1` and some EmDash surfaces pass that through instead of a boolean.
- Tags are the terms of EmDash's `tag` taxonomy and Authors are EmDash bylines, both hydrated onto every Article. A reference field costs a query per entry, which is why Authors are bylines and not a collection behind a reference.
- The byline fields `job_title`, `current_company` and `social_networks` are custom fields, which the seed cannot declare; the root guide's Deploy section says when to register them. A byline field cannot be a repeater, so `social_networks` is a `text` field with one `Name | URL` per line.
- The Quotee's name is still in a CMS field called `author`. Testimonials are keyed by that name, so two quotes from the same person collapse. That cost is deliberate, instead of inventing an id ([ADR 0019](../../docs/adr/0019-three-questions-before-modelling.md)).
- The media picker stores a split block's image path without dimensions, so the page serves that image unresized.
- A `videoEmbed` block comes from an earlier import, which no longer exists. `playerEmbed` turns it into EmDash's `iframe` block.
- A block type no component renders is dropped, because `<PortableText>` renders an unknown type as a hidden warning in the markup.
- The test for whether a link is external compares it with the production domain, not with the origin `absoluteUrl` uses. The question is whether the editor typed a link to the live site, and the answer is the same on every stage, preview included.

## Loading

- `src/live.config.ts` wraps every loader in `defineLiveCollection`, because Astro refuses a live collection defined anywhere else.
- `articles` maps summaries and `article` maps one whole Article. Preparing a body is the expensive part, and every listing would otherwise pay it for every Article.
- The prerendered legal pages pass `prerendered: true`, and the loader answers with the DTO defaults without reading EmDash. A build has no database worth reading, and one that answered would bake its values into a static page.
- `orderBy` takes the database's column names (`publish_date`, `created_at`), and EmDash sorts on a custom field only when it is the collection's `dateField` or indexed.
- To test a loader, swap `CmsClient`'s layer for `cmsClientDouble` and never mock `fetchEntries`, so the real batching and paging stay under test. ADR 0016 is why the live config itself is out of a unit test's reach.

## Adding a content type

collection in [`seed/seed.json`](../../seed/seed.json) and in each environment's admin → domain concept (`schema`/`types`/`rules`) → `dto/<concept>` → `entities/<plural>` → register the collection in [`src/live.config.ts`](../live.config.ts) → add its tag to `CONTENT_CACHE_TAGS` in [`src/const/contentCache.ts`](../const/contentCache.ts), or a publish in it will not purge the pages that show it. Add the glossary term to `GLOSSARY.md` in the same change.
