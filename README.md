# The Developer-Tools GTM Checklist

An opinionated, phase-by-phase checklist for taking a developer tool, AI agent, or MCP server to market, in the agentic era.

Built for founders selling to developers, where the buyer reads your repo before they read your homepage, distrusts marketing, and rewards genuine usefulness. Generic go-to-market automation fails this audience on contact. This is the version that does not.

Maintained by [Daria Dovzhikova](https://gtm-labs.co/about), who scaled developer go-to-market over 7 years at JetBrains and now runs [GTM Labs](https://gtm-labs.co). Free, MIT-licensed, PRs welcome.

---

## How to use this

Work top to bottom. Each phase gates the next: positioning before content, a working technical surface before launch, signal before outbound. Copy the list into an issue and check items off, or fork it and make it yours.

The rule under every item: **would this be useful to a developer even if it never converted anyone?** If not, cut it. That single test is the difference between developer marketing that works and the spray-and-pray it gets confused with.

---

## Phase 1 — Positioning & ICP

- [ ] Your ICP is defined by **what the buyer is building**, not their job title.
- [ ] One sentence says what you do, in the buyer's words, with no adjectives. A developer should get it in one read.
- [ ] You can name the specific pain and the specific moment it hits (the rate limit, the broken pipeline, the week you save them).
- [ ] You know the two or three alternatives a developer actually compares you to, and why you win for your ICP.
- [ ] The positioning survives contact with the README: it fits above the fold.

> Deepen this: [positioning framework](https://gtm-labs.co/positioning-framework) · [ideal customer profile](https://gtm-labs.co/ideal-customer-profile)

## Phase 2 — The technical surface (where the BS filter lives)

Developers evaluate you by reading and testing, not by sitting through a demo. The surface is the message.

- [ ] **Homepage:** a developer understands what it is and sees a path to first value in the first 200ms. Value prop, code proof, no demo-gate.
- [ ] **README:** opens with the capability, not the company. Copy-paste install. A real quickstart that does something useful.
- [ ] **Docs:** answer the error messages and how-to queries developers actually search. Indexable, parseable, honest.
- [ ] **Time to first value** is measured in minutes, and you have actually timed it on a cold machine.
- [ ] No mandatory "book a demo" between a developer and trying the thing.

> Grade your surface (free, no signup): [dev homepage grader](https://gtm-labs.co/dev-homepage-grader) · [README conversion scorer](https://gtm-labs.co/readme-conversion-scorer) · [docs SEO checker](https://gtm-labs.co/docs-seo-checker)

## Phase 3 — Content & changelog as go-to-market

For a developer tool, the engineering blog and changelog are not support for the go-to-market. They are the go-to-market.

- [ ] A blog or writing surface exists and ships on a cadence the audience can feel.
- [ ] At least one deep, genuinely technical post that is useful on its own (it would earn a read even if you sold nothing).
- [ ] An honest, maintained **changelog**. Cadence signals you will still exist next year, which is half the adoption decision for infrastructure.
- [ ] Content is distributed where developers cite each other: GitHub, Hacker News, technical Substacks, and the relevant communities, not paid social.

> The thesis, with data: [the developer-tools GTM machine](https://gtm-labs.co/developer-tools-gtm-machine) · [docs as marketing](https://gtm-labs.co/docs-as-marketing-for-developer-tools)

## Phase 4 — Launch

- [ ] You launch a sequence, not a day: pre-seed the people who will care, ship, then sustain.
- [ ] The launch artifact is a **working demo or example**, because a working thing travels further than an announcement.
- [ ] You are present in the communities where your buyers already are, as a participant, before you need anything from them.
- [ ] If you ship an MCP server: it is listed in the registries developers browse, with a one-screen README and a copy-paste config.

> Playbooks: [how to launch a developer tool](https://gtm-labs.co/how-to-launch-a-developer-tool) · [how to market an MCP server](https://gtm-labs.co/how-to-market-an-mcp-server)

## Phase 5 — Signal-based growth & outbound

- [ ] Outreach is **signal-based**: tied to real usage (a star, a rate limit, a shipped integration), never generic enrichment-and-sequence.
- [ ] Every message is grounded in something true about that specific developer or team.
- [ ] You measure pipeline generated, not activity logged.
- [ ] You have an instrument for adoption: you can see who reached first value and who stalled.

> Frame: [pirate metrics (AARRR)](https://gtm-labs.co/pirate-metrics) · [growth loops](https://gtm-labs.co/growth-loops)

## Phase 6 — Agentic operations (the machine)

Run the go-to-market as a supervised agent system, not a list of manual tasks. For an agent or MCP company, operating your GTM with agents is also the most honest demo you can give.

- [ ] The five layers exist and connect: signal, content, outreach, orchestration, reporting.
- [ ] A human operator owns the **intent** the agents inherit and the **standard** for what ships. Judgment is the moat, not the agents.
- [ ] Bad output gets killed before it ships. Volume without judgment is spam, especially to developers.
- [ ] The system is improved from what it generates, not from how busy it looks.

> Go deeper: [the agentic GTM stack](https://gtm-labs.co/agentic-gtm-stack) · [vibe marketing](https://gtm-labs.co/vibe-marketing) · [GTM engineer for developer tools](https://gtm-labs.co/gtm-engineer)

## Phase 7 — AI visibility (GEO)

Your buyers increasingly ask ChatGPT, Claude, Perplexity, and Gemini before they ask Google.

- [ ] You have an `llms.txt` (and a full-text companion) that states plainly what you do and for whom.
- [ ] Your key claims live in clean, quotable answer blocks that an AI engine can lift.
- [ ] You are cited off-site (Reddit, GitHub, technical writing), because AI answers are built mostly from what others say about you, not your own pages.
- [ ] You check, on real non-branded buyer questions, whether the assistants recommend you.

> Check it (free): [AI visibility checker](https://gtm-labs.co/ai-visibility-checker)

[Inspect a sample AI visibility report](https://github.com/dovzhikova/ai-visibility-scorer/blob/main/examples/reviewed-run.json). Compare the number of questions attempted with the answers received, then read each answer to see whether a brand mention was a recommendation.

---

## Further reading

- [The Developer-Tools GTM Machine](https://gtm-labs.co/developer-tools-gtm-machine) — original research on what developers reward, and the machine that acts on it
- [Go-to-Market for AI Agent & MCP Companies](https://gtm-labs.co/go-to-market-for-ai-agents)
- [The Agentic GTM Stack](https://gtm-labs.co/agentic-gtm-stack)
- [Vibe Marketing](https://gtm-labs.co/vibe-marketing)
- [GTM Engineer for Developer Tools](https://gtm-labs.co/gtm-engineer)

## Contributing

This is a living checklist. If you have shipped developer-first go-to-market and an item is missing, wrong, or could be sharper, open an issue or a PR. Keep the usefulness test in mind: every item has to earn its place by being true in practice, not in theory.

## License

[MIT](./LICENSE). Use it, fork it, adapt it for your team. Attribution appreciated but not required.

---

Built by [Daria Dovzhikova](https://gtm-labs.co) · GTM engineering and agent operations for developer-first companies.
