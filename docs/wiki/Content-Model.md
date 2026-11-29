# Content Model

Editorial content is authored in EmDash, a CMS that runs inside the site's own Cloudflare Worker, and reaches a page as typed domain models on the request that renders it, the Workers cache answering every request after that until a publish purges it. This page is the vocabulary and the path it travels; the normative glossary, with the synonyms each term displaces, is [`GLOSSARY.md`](https://github.com/fbuireu/biancafiore/blob/main/GLOSSARY.md).

---

## The vocabulary

| Term                 | What it is                                                                                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Article**          | A single piece of long-form writing: title, body, author, publish date, topical Tags. The core unit of the Blog                                                            |
| **Blog**             | The collection of all Articles, and the section that lists them. Never a single piece                                                                                      |
| **Project**          | A typology of work rather than a single deliverable, shown in the portfolio. Counted as "Disciplines" in reader-facing copy                                                |
| **Testimonial**      | A short quote of praise attributed to a Quotee, with their role and photo, used as social proof                                                                            |
| **Quotee**           | The named person a Testimonial quotes. Never an Author: an Author writes Articles                                                                                          |
| **Author**           | The person credited with an Article, an EmDash byline in the CMS. One Author is one Slug: the name is a display label, so two Authors sharing a name are still two Authors |
| **City**             | A place the Author has lived, with a Period, coordinates, description and image, plotted on the About page                                                                 |
| **Tag**              | A topic label attached to Articles, identified by a name and a slug                                                                                                        |
| **Author Tag**       | An Author surfaced inside the Tag Index as if they were a Tag. One Slug addresses one page, so a collision with a topical Tag yields to the Tag                            |
| **Featured Article** | The Article the Blog leads with, chosen for the reader                                                                                                                     |
| **Favorite**         | The Author's own pick, which sorts to the top. Separate from Featured, and chosen for a different reason                                                                   |

Code is named after these terms; [`CODING_STANDARDS.md`](https://github.com/fbuireu/biancafiore/blob/main/CODING_STANDARDS.md) holds a review to it.

---

## How an entry becomes a page

```mermaid
---
config:
  look: handDrawn
  layout: dagre
---
flowchart LR
    cms[("EmDash")] -- "in process" --> fetch["fetchEntries<br/>pages until exhausted"]
    fetch --> loader["the entity loader"]
    loader --> dto["dto/*DTO.ts<br/>raw entry → domain model"]
    dto --> rules["domain rules"]
    rules --> collection["live collection"]
    collection -- "astro:content" --> page["page"]
    page -- "the rendered response" --> cache[("Workers cache<br/>until a purge or a day")]
```

**These arrows are the path one entry travels on a request, not imports.** The last one is why most requests never take it: the page it renders is stored in the Workers cache, which answers every request after that until a save in the CMS purges it ([Request Lifecycle](Request-Lifecycle), [Publishing](Publishing)). The import graph is a different picture and is on **[Architecture](Architecture)**; reading this one as dependencies would get the direction of half of them wrong.

Some things are worth knowing about that path.

**Reading is complete by construction.** One module is the only way content is read, and it owns the page cursor: each query is walked page by page until every matching entry is in hand. EmDash's default page is 50, so a query naming no limit would silently answer the first fifty, and under the Articles' reverse-chronological order what it drops is the oldest writing, with no error.

**The CMS's types stop at the mapper.** An entry's `data`, its `references` and Portable Text may appear in the application layer and nowhere downstream. The domain never sees them, which is why moving from Contentful to EmDash changed the mappers and nothing the pages render.

**Bad data fails the request rather than degrading a page.** A malformed publish date, an Article no byline credits or an Original Source the Republished flag would hide are refused where they are mapped, on the request that renders them, so every page that reads the entry, every listing included, answers 500 until it is fixed in the admin. One entry taking those pages down is the deliberate trade: the alternative is one page quietly rendering wrong. [Request Lifecycle](Request-Lifecycle#when-the-database-is-down) says what the visitor sees.

**An Article is read whole only on its own page.** Every listing, the Blog, a tag page, the related Articles, the feed and the sitemap, reads a summary of each Article: its title, Author, description, dates, Featured Image, Tags and Reading Time. Its body, prepared for rendering, its Table of Contents and its SEO are read for the one Article a page shows, because preparing a body is the costly part and a listing would otherwise pay it for every Article.

**Every image in an Article's body is described or marked decorative.** The split block has an _Image description_ field and a _Decorative image (no description)_ switch, and EmDash's own image block has its description. The page writes the description as the image's `alt`, and an empty `alt` for a decorative image. The editor's form cannot insist on either, so the site refuses to publish or schedule an Article with an image that has neither and says which block. An image saved before that rule, with neither, is shown with an empty `alt` rather than the Article's title.

**Identity is stated per concept.** Articles, Tags and Authors are keyed on their slug; Cities on their name, because a City's slug is derived from it and the two are one identity; Projects on the id their mapper derives; Testimonials on the Quotee's name, because a Testimonial has no other identifier. That last one has a known cost: two quotes from one person would collapse. It is recorded rather than fixed with an id the CMS does not have.

---

## Republished writing

An Article can carry an `isRepublished` flag and an `originalSource`. They are two independent CMS fields and only one of them the banner reads, so a source named without the flag would go nowhere and an editor would get no signal. One rule pairs them, which is why naming a source without ticking the flag is refused rather than ignored.

---

## What an editor sets beyond the content

Three things a reader sees come from EmDash but are not entries:

- **The site settings** (_Settings → General_ and _Settings → SEO_): the site's name and description, its social links, the separator between a page's title and the site's, the default share image, and the Google and Bing verification tokens.
- **The menus** `header` and `footer` (_Menus_): the links the header's menu and the footer's legal line show. A label can bracket the words that link, `know more [About] me`, and the words around them stay prose.
- **An Article's SEO panel**: a title, a description and a share image that replace the ones the page derives, and a switch that keeps the page out of search engines.

The seed writes today's settings and menus into a new database, and each value falls back to today's when it is empty, so a database seeded before they existed still renders the site as it was. A link an editor typed is only kept when it is a path on this site or an `http`, `https`, `mailto` or `tel` URL, and a social link only when it is a full `https://` URL. Saving any of them purges the cached pages, like a publish does.

---

## Dynamic data

Contact submissions are the one thing this site writes. They go to **Turso** through **Drizzle ORM**, and the env vars are `ASTRO_DB_REMOTE_URL` and `ASTRO_DB_APP_TOKEN` despite the project having migrated off Astro DB. The names stayed on purpose: renaming them buys nothing and costs a coordinated change across the local env, the CI secrets and the deployed Worker. [ADR 0003](https://github.com/fbuireu/biancafiore/blob/main/docs/adr/0003-drizzle-libsql-turso-over-astro-db.md) records it.

---

## Adding a content type

These steps, in this order, and the glossary entry belongs in the same change:

1. a domain concept: `schema.ts`, `types.ts`, and `rules.ts` if there is a rule to put in it
2. a collection in the CMS, declared in its seed and added in each environment's admin
3. a DTO that maps the raw CMS entry onto it
4. an entity loader that fetches, maps and returns entries with an id
5. registration as a live collection, with its cache tag among the ones a publish purges

The application layer's own guide has the procedure in full, and the docs test asserts each step against the code.
