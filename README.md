# Agent Academy

A self-paced course on building AI agents. 23 modules in one HTML file, no build step, no
dependencies, no network requests.

**[Open it](https://agent-academy-kohl.vercel.app)** or download `agent-academy.html` and
double-click it. That is the whole install.

## Why it exists

Most material on AI agents is either a framework tutorial that goes stale in a quarter, or a
conference talk that never reaches implementation. Neither helps when you have to decide whether
a problem needs an agent at all, what it will cost per run, and how you will know it is working.

This course starts from the decision, not the framework. It covers the agent loop, tools, memory,
retrieval, orchestration patterns, evaluation, security, cost, and the operational questions that
decide whether an agent survives contact with real use.

## What is in it

**Six zones, 23 modules.**

| Zone | Modules | Covers |
|---|---|---|
| Foundations | 3 | What an agent is, the loop, context engineering |
| Capabilities | 5 | Tool calling and MCP, memory, RAG and vector databases, state, multi-model |
| Architecture | 3 | Agent patterns, the 2026 framework landscape, orchestration |
| Reliability and production | 4 | Reliability engineering, evaluation, safety and security, scale |
| Build and ship | 5 | Lifecycle, tool design, production architecture, human oversight, observability |
| Business and philosophy | 3 | Economics and pricing, business readiness, autonomy |

**Alongside the modules.** A journey map, a 12-week roadmap, a first-project guide, a
production-readiness checklist, a framework finder, a cost calculator, a "should I build an
agent" decision aid, a 174-term glossary, and a notes panel.

Progress, completed modules, and notes save to `localStorage`. Nothing leaves the browser.

## Run it

No prerequisites. Open the file.

```
open agent-academy.html
```

Or serve the folder, which is only needed if you want clean URLs:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## What is inside

```
agent-academy.html   The course. 1,417 lines, 365KB, everything in one file
index.html           An identical copy, so a static host serves it at the root
vercel.json          Static deploy config. Clean URLs, nothing else
```

`index.html` and `agent-academy.html` are byte-identical on purpose. Editing one means copying
it over the other.

## How it is built

One file, and it stays one file. That is a constraint, not an accident: it removes every
question about setup, dependencies, and build tooling, and it means the course still opens in
ten years.

- **Zero dependencies.** No framework, no CDN, no font host, no analytics
- **Zero network requests.** Verified: no `fetch`, no `XMLHttpRequest`, no external `src` or
  `href`. Open the network tab and it stays empty
- **Dark by default, light when your system asks**, with an explicit toggle that beats both
- **Every colour goes through a token.** No hard-coded colour inside a component rule
- **Keyboard focus stays visible, and `prefers-reduced-motion` is respected**

## Limitations

- **The framework landscape module dates fastest.** It reflects mid-2026. Treat version-specific
  claims as a snapshot.
- **Concepts and diagrams first, code second.** There are real code samples, but this is not a
  copy-paste starter kit. You will not finish it with a deployed agent.
- **No exercises with automated feedback.** Progress tracking is self-reported.
- **English only.**
- **The 174-term glossary is opinionated.** Where the field disagrees on a definition, one is
  chosen and the disagreement is not always noted.

## Contributing

Corrections and content fixes are welcome, especially anything factually out of date. Open an
issue with the module and what is wrong.

Structural pull requests are unlikely to be merged. A single-file course has one author's shape,
and splitting it would cost the property that makes it useful.

## Maintenance

Content updates as the field moves. Expect a reply to issues within a week.

## License

MIT © 2026 Abi Mangku Nagari
