# Lex Empire Agency website and the CISO Filter engine: case study

**A fast, accessible marketing site for a cybersecurity copywriting agency, with a tested rules engine at its core.**

[Live site](https://lexempireagency.digital) · Source code: private, walkthrough available on request · 2026 · 110 commits

---

## Results

- **Lighthouse:** 100 for Accessibility, Best Practices and SEO, and 98 to 100 for Performance on mobile and desktop
- A static multi-page site with no client framework, self-hosted fonts and privacy-first analytics
- A serverless contact form, an automated build check and a test suite that runs before deploy

## The CISO Filter engine

The CISO Filter is a rules engine I designed and wrote in JavaScript. It reads a piece of marketing copy, flags phrases that make claims a security buyer cannot check, and gives each one a stamp and a reason:

| Stamp | Meaning |
|---|---|
| `UNFALSIFIABLE` | No test could ever prove it wrong |
| `NO MECHANISM` | Claims a result without saying how |
| `UNVERIFIABLE` | Could be true, but the buyer has no way to check it |
| `EMPTY SUPERLATIVE` | A ranking word with nothing behind it |
| `SOUND` | Specific and checkable |

When a phrase could fit two stamps, fixed precedence rules decide which one wins, so the same input always gets the same answer. Input is sanitised and length-capped before it is processed.

```js
const r = runFilter('Our military-grade, AI-powered platform.');
// r.flags  -> each flagged phrase, with its stamp and a reason
// r.verdict -> e.g. "2 of 2 phrases carry no verifiable information."
// r.clean  -> false
```

It is covered by **45 unit-test assertions**: phrase detection, stamps and reasons, case-insensitive whole-word matching, sanitising and the length limit.

## Architecture

```mermaid
flowchart LR
    content["content/<br/>teardowns, copy"] --> build["build scripts<br/>SEO heads · teardown pages · assets"]
    partials["partials/<br/>shared nav + footer"] --> vite["Vite multi-page build"]
    build --> vite
    vite --> verify["verify-build<br/>+ test suite"]
    verify --> pages["Cloudflare Pages"]
    pages --> form["contact form"] --> worker["Cloudflare Worker<br/>Resend email + KV"]
```

## Engineering decisions

- **Static first.** Every page is plain HTML built by Vite, with shared parts as Handlebars partials. This keeps it fast and leaves almost nothing to attack.
- **Generated, not hand-copied.** Build scripts write each page's SEO tags and turn content files into teardown pages, so the pages can't drift out of sync.
- **Tested infrastructure.** Tests cover the CISO Filter, header parity across pages, the teardown generator, the contact-form Worker and the maintenance-gate middleware.
- **Safe to switch off.** A branded maintenance gate in the edge middleware, off by default, can put the whole site behind a maintenance page cleanly.

## Stack

| Area | Tools |
|---|---|
| Site | Vite (multi-page), Handlebars partials, vanilla JavaScript, CSS |
| Backend | Cloudflare Worker, Resend, Workers KV |
| Hosting | Cloudflare Pages, Cloudflare Web Analytics |
| Tooling | Lighthouse scripts, Sharp image pipeline, Node test scripts |

---

Thabiso Motsitsi · [inkmastersonline@gmail.com](mailto:inkmastersonline@gmail.com) · [GitHub profile](https://github.com/inkmastersonline-cmd)

_Last updated: December 2026_
