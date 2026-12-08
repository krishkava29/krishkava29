<p align="center">
  <a href="mailto:krishava10@gmail.com"><img src="./assets/banner-waves.jpg" alt="Email Krish Kava" width="100%" /></a>
</p>

# Krish Kava

Software engineer working across AI agents, application engineering and real-time graphics.
I build LLM-driven agents that are cheap and auditable to run, offline-first web applications with real domain logic, and rendering systems that turn code into interactive experiences, procedurally generated audio and full-length video.

**Focus:** AI agents and LLM cost control · client-side data architecture · compliance-grade business logic · Canvas and Web Audio rendering · programmatic video pipelines

[Levi](#levi-momentum-first-deal-sourcing-for-private-equity) · [Engineering](#engineering) · [Graphics & media](#real-time-graphics--media) · [Stack](#stack) · [Open source](#open-source)

## [Levi](https://github.com/krishkava29/levi): momentum-first deal sourcing for private equity

An AI agent that finds private, founder-owned businesses by their momentum (customer love, social heat, search and ChatGPT visibility, operating velocity) so a fund can reach them before they appear on an EBITDA screen or in a banker's process.

- **Token-frugal pipeline.** Zero-token collectors (websites, socials, job boards, Wayback, Reddit, Hacker News, Wikipedia) run on every company. LLM calls are reserved for the shortlist, return schema-constrained JSON, are cached for 14 days and stop at a hard per-run budget.
- **Explainable scoring.** An eight-pillar Levi Score with weights set per investment thesis, and Levi Alpha, which boosts companies that institutional buyers don't know yet. Growth trajectory moves fast-growing companies into the size band they'll reach in 24 months.
- **Honest financials.** Revenue is triangulated from several methods, each reported with a range, a confidence level and its sources.
- **Runs on an existing subscription.** Drives the logged-in Codex CLI, with OpenAI and Anthropic API keys as alternatives. Pure Python standard library, a CLI for discovery, scoring and memos, and an 18-test suite.

`Python` · `LLM agents` · `Codex CLI` · `SQLite` · `CLI`

## Engineering

| Project | Summary | Stack |
| --- | --- | --- |
| [GST Billing](https://github.com/krishkava29/BillGenerator) | Offline-first invoicing system implementing Indian GST rules: CGST/SGST vs IGST split by place of supply, GSTIN validation with state derivation, and HSN-wise tax breakups that support GSTR-1 and GSTR-3B filing. Issued invoices snapshot party details so they stay immutable after later edits. Local-only persistence, PDF/Excel/CSV export and unit-tested tax logic. | React 19, TypeScript, Dexie (IndexedDB), Vitest, PWA |
| [AAO Stays](https://github.com/krishkava29/uiux) | Hospitality website with a stateful booking flow that carries stay length into the enquiry, interactive room configuration and pricing. Designed in Figma, shipped as a dependency-free static build. | HTML, CSS, JavaScript, Figma |

## Real-time graphics & media

Rendering systems built for institutional events at Guru Gobind Singh Polytechnic, Nashik.

| Project | Summary | Stack |
| --- | --- | --- |
| [AI & ML Department Launch](https://github.com/krishkava29/inaug) | Interactive, input-driven reveal sequence with spatial audio and keyboard controls, deployed to production. [Live](https://inaug-tau.vercel.app) | TypeScript, Vercel |
| [Digital Inauguration](https://github.com/krishkava29/digi_inaug) | Drag-driven rope-pull interaction powering a custom HTML5 Canvas curtain renderer, synchronised with a dedicated audio engine. | JavaScript, Canvas 2D, Vite |
| [Silver Jubilee Screening](https://github.com/krishkava29/grand) | Self-running, data-driven presentation engine: all content in one config, timeline navigation, and a score synthesised procedurally at runtime. Zero audio assets, zero dependencies. | JavaScript, Web Audio |
| [I AM CIVIL](https://github.com/krishkava29/i-am-civil) | Programmatic film pipeline producing a 13-minute 1080p/30fps film: scene and timeline modules, self-drawing vector illustration and kinetic typography, with a score synthesised in Python on a shared beat grid and encoded with ffmpeg. | Node.js, Python (NumPy, SciPy), ffmpeg |

## Stack

- **Languages:** TypeScript, JavaScript, Python, Java
- **Applications:** React, Vite, Tailwind CSS, Progressive Web Apps, IndexedDB
- **Graphics & media:** Canvas 2D, Web Audio API, CSS 3D transforms, ffmpeg
- **Quality & tooling:** Vitest, ESLint, Git, Figma

## Open source

Contributions to developer tooling:

| Project | Contribution | Status |
| --- | --- | --- |
| [aiset](https://github.com/JamshidS/aiset) | Hardened server input validation so malformed request bodies and roster payloads are rejected cleanly ([#73](https://github.com/JamshidS/aiset/pull/73)) | Merged |
| [calwright](https://github.com/aamirtechs/calwright) | Added a `--prefer-duration` flag that emits RFC 5545 `DURATION` properties on calendar events ([#8](https://github.com/aamirtechs/calwright/pull/8)) | In review |

## Connect

[Email](mailto:krishava10@gmail.com) · [GitHub](https://github.com/krishkava29)
