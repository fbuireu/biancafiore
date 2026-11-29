# Architecture

The site follows a **Domain-Driven Design<sub>(ish)</sub>** layering behind an anti-corruption layer over the CMS, EmDash, which runs inside the same Worker. The dependency direction is strict: `domain` knows nothing about anything else, and everything points inward toward it.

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

Every arrow is an import some file really makes, read off the tree rather than intended; anything not drawn is forbidden. Gold is pure, red owns the side effects. **The dotted arrow is the one exception to the layering**, and the only import a page makes into `infrastructure`: `500.astro` logs the unhandled error it renders through the plain `logger`, because a page's frontmatter has no Effect runtime to hand it `LoggerService`, and the line it writes carries the reference the visitor reads ([Request Lifecycle](Request-Lifecycle#the-500-page-and-its-reference)). No other page and not the middleware reaches `infrastructure`, and the test that reads the imports holds both that and the arrow. `dto` reaches `infrastructure` and stays gold because what it imports there builds a media path or decodes a blurhash in memory: the line is I/O, not layering.

Some edges are deliberately absent, because neither is an import. **Pages and components never reach the application layer**: one module registers the live content collections, and a route then reads them through `astro:content`, which is what lets a page be typed against an entry without knowing a mapper exists. And **the CMS enters at `infrastructure`**: EmDash's query API is called in process, on the request, but only `infrastructure` calls it.

---

## Layers

| Layer              | Role                                                                                                                                        | Side effect                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| **domain**         | Zod schemas, inferred types, and pure editorial rules: reading time, table of contents, favourite-first sort, city period                   | None                             |
| **application**    | The anti-corruption layer, in two halves: `dto/` maps raw CMS entries to domain models, `entities/` loads them as Astro content collections | Content I/O, in the loaders only |
| **infrastructure** | The Effect clients (the CMS, Turso, email, logging), and the image and header helpers                                                       | Network, database, email API     |
| **ui**             | Astro components and React islands, grouped by feature area, with styles beside them                                                        | Rendering                        |
| **pages**          | Routes, and the composition root                                                                                                            | Whatever a route needs           |

Each layer has a colocated `AGENTS.md` for whoever edits it, and the maintenance contract keeps those guides honest.

---

## What the (ish) means

DDD is a set of practices, not one architecture. The failure mode the suffix names is real: **DDD asks for the abstraction before the code has earned it, and the boilerplate then hides the rules it was meant to protect.**

The split runs along the strategic/tactical line, and only one half is negotiable.

**The strategic half is taken whole.** One ubiquitous language, defined in [`GLOSSARY.md`](https://github.com/fbuireu/biancafiore/blob/main/GLOSSARY.md), where every domain word also lists the synonyms it displaces so a near-miss cannot drift in. A pure domain that performs no I/O, reads no env and holds no Effect. And the anti-corruption layer that keeps the CMS's entry shape from reaching any of it, which is what kept the CMS choice reversible: moving from Contentful to EmDash changed the client and the mappers and nothing above them.

**The tactical half is applied where it pays**, and the test is a set of questions asked in order: can the illegal state actually be reached, does anything read it, does it cross a boundary. A "no" to every one of them means write the rule down instead of encoding it, because a divergence that is named is finished work.

What that rejected, concretely. There are **no aggregates**: an aggregate is a consistency boundary for writes, and nothing here writes content, since the CMS owns that and the only write path in the tree is a contact submission. There are **no repositories** as a domain abstraction, because a single read seam already exists and Astro's content collections are the read model. There are **no domain events**, because a publish is not an event the domain observes: a publish in the CMS purges the Workers cache inside EmDash, and the next request reads the content again ([Publishing](Publishing)). And the schemas are deliberately **not framework-free**, because Astro drives app-wide typing through `CollectionEntry` and a parallel model would be the same shapes written twice.

Value objects are decided per concept rather than by default, which is why there is no branded `Slug` type even though a Slug is persisted, addresses a page and reaches JSON-LD: it is minted in two modules and one module turns it into a path, so the minting boundary already gives the guarantee a brand would. The values that earn one are the ones two functions could swap, or that carry a check the next layer relies on: the contact form's address (`ContactEmail`) and the form of it the database keys on (`NormalizedContactEmail`), an `http(s)` URL an editor typed (`WebUrl`), a CMS entry's database id (`EntryId`) and the id Resend answers for an email (`EmailId`). Each is a plain string at run time, minted by the zod schema that checks it, and [the domain guide](https://github.com/fbuireu/biancafiore/blob/main/src/domain/AGENTS.md) says where each lives.

---

## Where the detail lives

| Question                                                     | Where                                                                                                                          |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| What does this domain word mean?                             | [`GLOSSARY.md`](https://github.com/fbuireu/biancafiore/blob/main/GLOSSARY.md), and **[Content Model](Content-Model)**          |
| Why is the tree layered at all, and what did the (ish) drop? | [ADR 0012](https://github.com/fbuireu/biancafiore/blob/main/docs/adr/0012-pragmatic-ddd-domain-layer-anti-corruption-layer.md) |
| When does a concept earn a type of its own?                  | [ADR 0019](https://github.com/fbuireu/biancafiore/blob/main/docs/adr/0019-three-questions-before-modelling.md)                 |
| How is code in a layer written?                              | [`CODING_STANDARDS.md`](https://github.com/fbuireu/biancafiore/blob/main/CODING_STANDARDS.md)                                  |
| What does someone editing one layer need to know?            | the `AGENTS.md` inside that layer's folder                                                                                     |
| What renders when, and where?                                | **[Rendering and Routing](Rendering-and-Routing)**                                                                             |
| Why Effect for the infrastructure clients?                   | [ADR 0004](https://github.com/fbuireu/biancafiore/blob/main/docs/adr/0004-effect-for-infrastructure-clients.md)                |

Neither half of the split is a matter of taste. The layer boundaries are asserted by a test that reads the imports rather than trusting the sentence above, and the vocabulary is the glossary's.
