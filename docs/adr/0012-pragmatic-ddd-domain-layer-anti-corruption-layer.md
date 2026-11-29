# 12. Pragmatic DDD: a domain layer of models + rules behind a CMS anti-corruption layer

Date: 2026-07-26

## Status

Accepted. Amended 2026-10-02: the domain also reads the site's fixed locale from `@const/locale`, a module that imports nothing, because a rule that orders text has to order it the same way on every machine, for the reason the Decision now records. Amended 2026-10-05: the schemas take `z` from `@shared/utils/zod`, which is `astro/zod` with its JIT off, because the site's policy refuses the `new Function` probe an object schema otherwise runs in the browser. Amended 2026-10-10 by [ADR 0023](./0023-portable-text-renders-in-the-ui-through-emdash.md): Portable Text crosses the boundary as blocks, and the UI renders it through `emdash/ui`. Amended 2026-10-17: the diagram draws the one import a page makes into `infrastructure`, the logger `500.astro` writes through, as the stated exception rather than an edge the sentence under it forbids, and the list of what the domain may use drops `astro:content`'s `reference()`, which no domain module imports since the live collections do not support it. Amended 2026-10-18 by [ADR 0024](./0024-images-render-through-emdashs-endpoint-and-the-images-binding.md): no DTO builds a CDN URL any more, so what `dto` imports from `infrastructure` builds a media path, decodes a blurhash or names the raw entry type.

## Context

Content comes from a CMS, Contentful when this was decided ([ADR 0002](./0002-contentful-headless-cms.md)) and a self-hosted EmDash since ([ADR 0021](./0021-emdash-self-hosted-cms.md)), whose entry shape (Contentful's `sys` and `fields`, EmDash's `data`, `references` and Portable Text) is not the shape the site reasons about. Left unchecked it spreads: reading time, table of contents and favourite-first ordering end up computed inside mappers, next to `entry.fields.body`, and the editorial rules become impossible to read or test without a CMS payload.

The opposite failure is as real. A textbook domain layer (aggregates, repositories, framework-free types) duplicates every schema Astro already types through its content collections, and churns twice on every content change.

## Decision

[`src/domain/`](../../src/domain) owns the domain **models** (Zod `schema.ts` + inferred `types.ts` + vocab enums such as `TagType`) and the pure **rules** (`rules.ts`: reading time, table of contents, description derivation, favourite-first sort, city period, ...), one folder per concept (`article`, `author`, `city`, `project`, `tag`, `testimonial`, `contact`, `breadcrumb`, `shared`), each carrying only the files it needs (e.g. `breadcrumb` has rules and types but no schema, `contact` has a schema and rules but no types, and concepts whose rules stay in the ACL have no `rules.ts`). The CMS mappers (`application/dto/*/*DTO.ts`) and Astro loaders (`application/entities/*`) stay as an **anti-corruption layer (ACL)** that turns raw CMS entries into domain models and then calls domain rules.

### What the "-ish" means

DDD is a set of practices, not one architecture, and the suffix is a stated split rather than a hedge. The failure mode it names is real: **DDD asks for the abstraction before the code has earned it, and the boilerplate then hides the rules it was meant to protect.**

The split runs along the strategic/tactical line. **The strategic half is not negotiable** and this ADR fixes it: the ubiquitous language of [`GLOSSARY.md`](../../GLOSSARY.md), the layer boundaries, the dependency direction, the pure domain, and the anti-corruption layer that keeps the CMS out of it. **The tactical half is applied where it pays**, and the test is the questions of [ADR 0019](./0019-three-questions-before-modelling.md), asked in order: can the illegal state be reached, does anything read it, does it cross a boundary. A "no" to every one of them means write the rule down rather than encode it.

Per practice, that lands here. A strategic row is the shape of the tree; a tactical row is a call, and a reviewer who thinks one fell on the wrong side has those questions to argue with rather than a preference.

| Practice                                          | Half      | Here                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Ubiquitous language**                           | Strategic | Kept, and binding. [`GLOSSARY.md`](../../GLOSSARY.md) defines the terms and the code spells them: a folder, field or rule whose name disagrees with the glossary is a bug in one of the two.                                                                                                                                                                                               |
| **Bounded context with an anti-corruption layer** | Strategic | Kept, and it carries the most weight of the three. The CMS's entry shape stops at [`application/`](../../src/application), which is what kept [ADR 0002](./0002-contentful-headless-cms.md) reversible and is what made [ADR 0021](./0021-emdash-self-hosted-cms.md) a client and a set of mappers rather than a rewrite.                                                                  |
| **Layers with an inward dependency rule**         | Strategic | Kept: every layer points inward at [`domain/`](../../src/domain), and `domain` imports nothing outward. The docs test reads the imports rather than trusting this sentence, which is how the claim that `ui` reaches `application` was caught: it never has.                                                                                                                               |
| **Entities and value objects**                    | Tactical  | Partly. A concept gets a Zod schema and an inferred type, and identity is stated per concept (one Author is one Slug). A wrapper around a primitive has to earn itself against [ADR 0019](./0019-three-questions-before-modelling.md) first, which is why there is no `Slug` brand.                                                                                                        |
| **Aggregates and aggregate roots**                | Tactical  | Dropped. An aggregate is a consistency boundary for _writes_, and nothing here writes content: the CMS owns that. The one write path in the tree is a contact submission, which is a single row with no invariant spanning it.                                                                                                                                                             |
| **Repositories**                                  | Tactical  | Dropped as a domain abstraction. [`fetchEntries`](../../src/infrastructure/cms/entries.ts) is the single read seam and Astro's content collections are the read model, so an interface in `domain/` would be a second name for a call that already exists once.                                                                                                                            |
| **Domain events**                                 | Tactical  | Dropped. Nothing in the domain reacts to content changing: a publish purges the Workers cache inside EmDash ([ADR 0022](./0022-content-renders-per-request-behind-the-workers-cache.md)), and the next request reads the content again. No rule here observes the event.                                                                                                                   |
| **Framework-free domain types**                   | Tactical  | Dropped deliberately. Schemas keep `astro/zod` because Astro drives app-wide typing through the collection schemas; a parallel framework-free model would be the same shapes written twice and churned on every content change. A reference between entries is a plain `{ id, collection }` schema of the domain's own since live collections, which do not support Astro's `reference()`. |

Most of the dropped rows share one reason worth stating once: aggregates, repositories and domain events all assume an application that owns its own writes, and this one does not. Content is authored in the CMS and read here.

The load-bearing invariant: **`domain/` never imports from `application/` or `infrastructure/`**. It may use `astro/zod` through `@shared/utils/zod`, other `@domain/*`, generic `@shared/utils` helpers and `DEFAULT_LOCALE_STRING` from `@const/locale` only; a reference between entries is the domain's own `referenceSchema`, since the live collections the site reads do not support `astro:content`'s `reference()`. The locale is there because `localeCompare` without one collates under the locale of whatever machine runs it: CI prerenders under one, an author builds under another, and a Swedish one files Ö after Z, so the Tag Index a build prints would depend on where it ran.

```mermaid
---
config:
  look: handDrawn
  layout: dagre
---
flowchart RL
    subgraph application["application: anti-corruption layer"]
        loaders["entities/*: live loaders"]
        dto["dto/*DTO.ts: CMS mappers"]
    end
    pages["pages · middleware"] --> ui["ui: components · islands · styles"]
    pages --> domain["domain: schemas · models · rules"]
    ui --> domain
    actions["actions: the contact form"] --> infrastructure["infrastructure: cms · db · email · images · logging"]
    actions --> domain
    pages -. "500.astro: the logger, and nothing else" .-> infrastructure
    config["live.config.ts"] --> loaders
    loaders --> dto
    loaders --> infrastructure
    loaders --> domain
    dto --> infrastructure
    dto --> domain
    infrastructure --> domain

    classDef pure stroke:#dfb317,stroke-width:3px
    classDef shell stroke:#d73a49,stroke-width:3px
    class domain,dto pure
    class infrastructure,loaders,actions,pages,ui,config shell
```

Every arrow is an import some file really makes, read off the tree rather than intended; anything not drawn is forbidden. Gold is pure, red owns the side effects. **The dotted arrow is the one exception to the layering**, and the only import a page makes into `infrastructure`: [`500.astro`](../../src/pages/500.astro) logs the unhandled error it renders through the plain `logger`, because a page's frontmatter has no Effect runtime to hand it `LoggerService`. No other page and not the middleware reaches `infrastructure`, and the docs test holds both that and the arrow. `dto` reaches `infrastructure` and stays gold because what it imports there builds a media path, decodes a blurhash or names the raw entry type: the line is I/O, not layering, which is why `dto` sits on the pure side of a layer that also loads.

Some things the arrows deliberately do not show, because neither is an import. **Pages and components never reach the application layer**: [`live.config.ts`](../../src/live.config.ts) is the only module in the tree that imports it, and a route then reads the registered live collections through `astro:content`. That indirection is the seam, and it is what lets a page be typed against an entry without knowing a mapper exists. And **the CMS enters at `infrastructure`**: EmDash runs in the same Worker, but only `infrastructure` calls its query API, which is the vendor detail everything above it is built to absorb. One thing of EmDash's does reach the UI, by [ADR 0023](./0023-portable-text-renders-in-the-ui-through-emdash.md): its renderer. An Article's body and a Project's description cross the boundary as Portable Text, an open format the domain carries as typed objects it never reads, prepared by the application layer, and the page renders them with `emdash/ui`'s components. That is a rendering library, not the CMS's data: no `CmsEntry`, no query, no `data` or `references` gets past `application/`, and a CMS that also speaks Portable Text would leave the page untouched.

## Consequences

- Dependencies point inward only, and the chain is shorter than it looks: `live.config.ts → application → domain`, `application → infrastructure → domain`, and `pages`/`ui` straight to `domain` for the types they render and the rules they call (`buildTagIndexBuckets`, `sortReverseChronological`, `formatPublishDate`). `domain` depends on nothing outward, so the domain model and its rules are testable and CMS-agnostic even though the schemas are Astro-typed. This ADR said `ui → application → domain` for a year and no file ever did that; a test now asserts the single importer instead.
- Rules that genuinely operate over raw CMS entries and build cross-collection references (related-by-shared-tags, per-tag/author counts, articles-by-author) stay in the ACL on purpose: decoupling them would not preserve behaviour cheaply.
- A new content type is a multi-step path rather than one file: domain concept → DTO → entity loader → collection registration, with the glossary term added to [`GLOSSARY.md`](../../GLOSSARY.md) in the same change.
- Concept names are binding. A folder, field or rule whose name disagrees with `GLOSSARY.md` is a bug in one of the two.
