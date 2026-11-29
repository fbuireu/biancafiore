# biancafiore

**The portfolio and blog of a content writer, served from the edge.**

An Astro SSR site on Cloudflare Workers, with editorial content authored in a self-hosted EmDash CMS and contact submissions stored in Turso. It is a real production site on [biancafiore.me](https://biancafiore.me), and this wiki is the shape of how it is built.

---

## What It Is

- A **Blog** of long-form Articles, each with an Author, a publish date and topical Tags
- A **portfolio** of Projects, plus Testimonials and the Cities behind the biography
- A **Tag Index** that browses writing by subject, and by the person who wrote it
- A **contact form** backed by a server action, reCAPTCHA and transactional email
- **Content pages rendered on request** behind the Workers cache, which a publish in the CMS purges
- **One language**, British English: there is no i18n

---

## Quick Navigation

| Page                                               | Description                                                                                                                                  |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Getting Started](Getting-Started)**             | Install, env, dev server, the checks                                                                                                         |
| **[Architecture](Architecture)**                   | The layers, and how much DDD this tree takes                                                                                                 |
| **[Content Model](Content-Model)**                 | The domain vocabulary, and how the CMS reaches it                                                                                            |
| **[Rendering and Routing](Rendering-and-Routing)** | What renders on request, what the cache holds, and `HIDE_CHROME`                                                                             |
| **[Request Lifecycle](Request-Lifecycle)**         | A request from the browser through the Workers cache to D1, the routes, images, draft previews, and what a visitor gets when something fails |
| **[Publishing](Publishing)**                       | What a save in the CMS purges, what purges nothing, and the email the CMS sends                                                              |
| **[Contact Form](Contact-Form)**                   | A submission step by step: reCAPTCHA, the cooldown, Resend and Turso, and every way it can fail                                              |
| **[Consent and Analytics](Consent-and-Analytics)** | The cookie banner, and the two ways analytics wait for it                                                                                    |
| **[Styling](Styling)**                             | The cascade layers, the token system, the colour scheme                                                                                      |
| **[CI/CD](CI-CD)**                                 | The pipeline, the deploys, the smoke run and the rollback, the secrets, the rulesets and the limits                                          |
| **[Troubleshooting](Troubleshooting)**             | The failures that have actually happened here                                                                                                |

---

## Where The Rules Live

This wiki is the shape, not the rules. Anything normative lives in the repository, where a test asserts what it can: restating it here would be another copy that nothing checks.

| Question                                                         | Where                                                                                         |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| What does a domain word mean, and what does it displace?         | [`GLOSSARY.md`](https://github.com/fbuireu/biancafiore/blob/main/GLOSSARY.md)                 |
| How is code written here, and what does a review hold a diff to? | [`CODING_STANDARDS.md`](https://github.com/fbuireu/biancafiore/blob/main/CODING_STANDARDS.md) |
| What does someone editing one folder need to know?               | the `AGENTS.md` inside that folder                                                            |
| Why was a decision made this way?                                | [`docs/adr/`](https://github.com/fbuireu/biancafiore/tree/main/docs/adr)                      |
| How do I contribute?                                             | [`CONTRIBUTING.md`](https://github.com/fbuireu/biancafiore/blob/main/.github/CONTRIBUTING.md) |

---

## A Note On Content

Articles, Projects and Testimonials are **not in this repository**. They live in the CMS, so a typo in an article cannot be fixed by a pull request. Code contributions go through the normal fork-and-PR flow, with one catch: a pull request from a fork gets no secrets, so its preview deploy fails until the change is pushed to a branch of this repository ([CI/CD](CI-CD) lists the limits). Content corrections go through the content issue template.
