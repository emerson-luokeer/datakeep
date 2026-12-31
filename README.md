# DataKeep

**Where data lives with guarantees, and through which everything goes live: a data model designed before any API, security proven by executed tests, publishing by merge.**

**Get the complete edition on Agensi:** [https://agensi.io/skills/datakeep](https://agensi.io/skills/datakeep)

## In plain words

Most data layers built with an AI agent fail quietly, and the failure is discovered late. The database was born from clicks in a panel, and no migration can reproduce it. Row-level security is "enabled" — with a permissive policy written to make it work, which is the same as disabled, plus a false sense of safety. The deploy leaves from the folder of whoever built it. And the backup exists on paper and was never restored.

DataKeep is a skill for AI agents that build applications, and it takes another route: the whole data layer is conducted, end to end, by one closed ritual. The model is designed before any API. The database is built by versioned migrations. Security is proven by tests that execute — two tenants, cross access denied on record. Publishing runs by merge, with the rollback rehearsed before it is needed. And a reviewer who did not build checks the applied artifact against the approved design, item by item.

The result is a foundation that holds for every client at the same time — and keeps holding after the first incident.

## The promise

Data born designed, and security born proven. No schema that exists only in a panel. No policy that was never tested. No deploy without a trace. No backup that was never restored. Each of those births is prevented by a step of the method, in order — and the security claim is never an adjective: it is a test that ran, with its result on record.

## What it delivers

- **A data model designed before any API.** Entities, aggregates, and the queries the model must answer — with the relational × document × platform decision taken by a ruler and recorded.
- **A database built by migrations.** The schema is born from versioned migrations in the repository — reproducible anywhere — with indexes planned per named query.
- **Security proven, not declared.** Row-level security tested with two tenants: cross-tenant reads return only the tenant's own rows; cross-tenant writes are denied by the policies themselves, on record.
- **Types from a single source.** The types the other layers consume are generated from the schema — never copied by hand until they diverge.
- **Publishing by merge.** Preview per branch, production per merge, environments with parity, and an exact address returned for every publication — with rollback rehearsed before it is needed.
- **Operations designed in.** Jobs with idempotency honored, retries counted, a named dead-letter queue, and observability whose thresholds turn into tasks — not comments lost in a panel.
- **A gate before "done".** The applied artifact — schema, policies, publication — swept against the approved design, item by item, by a reviewer who did not build it.

## Who this is for

- People who build full-stack applications — sites, panels, APIs, products — with the help of an AI agent, and need the data and the publishing to sustain the product after launch.
- People who work with this layer's stack: PostgreSQL, Supabase, MongoDB, and managed publishing through Vercel.
- People who deliver to clients and need the data foundation to read as professional work: modeled, versioned, tested, auditable.

## Who this is not for

- **It is not a database course.** The skill does not teach query syntax from zero. It assumes whoever builds reads and writes SQL (or the document database's language), and teaches how data is designed, protected, published, and operated.
- **It is not the code layer.** Project structure, logic, runtime, and framework have their own skill in this family. Here, code appears as a consumer of data by contract.
- **It is not the interface layer.** Composition, style, and motion have their own skill. This one decides what the data guarantees; how the screen presents it is a contract, not a drawing, here.

## The method, in outline

The ritual runs in this order:

1. **Listen and research** — the Translator closes the raw request into an instruction; the domain is researched before any data decision.
2. **Design the data model** — entities, aggregates, the foreseen queries, closed sets as database rules, and the platform decision recorded.
3. **Build the database** — versioned migrations, planned indexes, the schema reproducible from the repository.
4. **Assemble the platform** — authentication, the generated API, and the types generated from the schema as the single source.
5. **Publish** — the managed path: preview per branch, production per merge, an exact address for every publication.
6. **Shield** — security proven by executed tests, keys with owners, recovery rehearsed.
7. **Operate** — jobs, queues, and observability designed in from the start.
8. **Pass the Gate** — the applied artifact checked against the approved design, item by item.

That is the outline. The full method — the complete rules of each movement, the data-model discipline, PostgreSQL in depth, the Supabase and Vercel excellences, security and secrets, jobs and operations, the blank templates, and a complete worked example whose SQL executed for real — lives in the full edition of the skill. It is not in this showcase: this page exists so you can judge the writing, the structure, and the standard the method holds — not to teach the method itself.

## Proof it runs

This pack passed its own gate before being offered. The first version was rejected at review with **13 findings** — the blocking one: a sweep that certified a two-tenant coverage the test did not have. The test was built out in full, the worked example's SQL ran **twice** on a local PostgreSQL with the same result, the two-tenant result was checked number by number, and a fresh sweep approved the pack with **zero divergences**. Security here is never an adjective: it is a test that ran, with its result on record.

## The family

DataKeep is one of four skills built together, on the same method spine:

- **VivoMap** — the living map that links the construction's decisions, screens, and functions. (repository: [emerson-luokeer/vivomap](https://github.com/emerson-luokeer/vivomap) on GitHub · [VivoMap on Agensi](https://agensi.io/skills/vivomap))
- **CodeLine** — Programming: the machinery — how code is born, is controlled, runs, and is assembled into an application. (repository: [emerson-luokeer/codeline](https://github.com/emerson-luokeer/codeline) on GitHub · [CodeLine on Agensi](https://agensi.io/skills/codeline))
- **DataKeep** — Back-end: where data lives with guarantees, and through which everything goes live. ([DataKeep on Agensi](https://agensi.io/skills/datakeep))
- **GlassData** — Front-end: the interface — whole websites that present data, with tables, charts, and panels as the core. (repository: [emerson-luokeer/glassdata](https://github.com/emerson-luokeer/glassdata) on GitHub · [GlassData on Agensi](https://agensi.io/skills/glassdata))
- **VivoPlant** — The complete package: the four together, mounted and checked against each other. (repository: [emerson-luokeer/vivoplant](https://github.com/emerson-luokeer/vivoplant) on GitHub · [VivoPlant on Agensi](https://agensi.io/skills/vivoplant))

Each one is complete on its own. Together, they hand work to each other through declared contracts — and the map keeps the whole set visible. Every sister's showcase and store page are linked above. Read in priority order, the set runs **CodeLine → VivoMap → DataKeep → GlassData** — and together the four form **VivoPlant**, the complete set.

## Declared limits

- **Infra and data layer only.** The skill designs and builds the persistence and the delivery. It declares and honors the contracts the other layers need, but designs neither the code's machinery nor the screens.
- **A checkable foundation, not a provisioned environment.** The worked example is complete for reading and checking; putting it live requires the accounts and configuration of whoever applies the method.
- **The result depends on the plan.** The skill guarantees model, proof, and checking. The product's quality depends on the instruction and the plan that opened it.

## License

Showcase excerpt — © 2026 Emerson Luokeer, all rights reserved. The complete edition is sold on Agensi — see [`LICENSE`](LICENSE).
