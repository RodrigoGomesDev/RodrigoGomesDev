# Rodrigo Gomes

AI Engineer focused on applying AI to data, based in São Paulo, Brazil. I work on getting structured data out of messy sources, answering questions over databases in plain language, and measuring the quality and cost of LLM pipelines. My background is data engineering and full-stack development with **TypeScript, Python, Node.js, React and PostgreSQL**.

Since 2023 I have worked as an independent contractor. As a **Data Engineer**, I ran a data platform with more than 130 public sources and close to a billion records, and added LLMs and web search to the matching pipeline.

[Portfolio](https://rodrigogomesdev-com.vercel.app) · [LinkedIn](https://www.linkedin.com/in/rodrigogomesdev/) · [Email](mailto:rodrigogomessims@gmail.com)

## Featured projects

Personal projects, each with a live demo.

| Project | What it is | Demo |
| --- | --- | --- |
| [**workbench**](https://github.com/RodrigoGomesDev/workbench) | Live page of what I am building on GitHub: commits, PRs, CI runs and deploys from my public repos in one feed, plus a replay of the whole day in 60 seconds. TypeScript collector on GitHub Actions (GraphQL + REST), React front end, no server. | [live](https://rodrigogomesdev.github.io/workbench/) |
| [**twinboard**](https://github.com/RodrigoGomesDev/twinboard) | Trello-style board that works offline, synced by a CRDT written from scratch (hybrid logical clock, registers, add-wins labels, fractional order keys). One screen shows two devices that edited the same board offline syncing one change at a time, with every clash explained. A QR code opens the same board on a phone, live. React, IndexedDB, Cloudflare Workers, Playwright in CI. | [live](https://rodrigogomesdev.github.io/twinboard/) |
| [**clima-capitais**](https://github.com/RodrigoGomesDev/clima-capitais) | Daily data pipeline: weather and air quality for Brazil's 27 capitals from Open-Meteo, validated with zod contracts and 18 quality checks, loaded idempotently into Hive-partitioned Parquet with DuckDB, scheduled on GitHub Actions. The dashboard queries it with DuckDB-WASM in the browser. | [dashboard](https://rodrigogomesdev.github.io/clima-capitais/) |
| [**tinysql**](https://github.com/RodrigoGomesDev/tinysql) | SQL engine written from scratch in TypeScript: parser, planner, optimizer (predicate pushdown, hash joins), executor and `EXPLAIN ANALYZE`. Query your own CSVs. | [demo](https://rodrigogomesdev.github.io/tinysql/) |
| [**kiwi-lang**](https://github.com/RodrigoGomesDev/kiwi-lang) | Statically typed language that compiles to WebAssembly, emitting the `.wasm` binary byte by byte, with a type checker and error hints. | [demo](https://rodrigogomesdev.github.io/kiwi-lang/) |
| [**regex-automata**](https://github.com/RodrigoGomesDev/regex-automata) | Regex → Thompson NFA → DFA → minimal DFA, with step-by-step matching animation. | [demo](https://rodrigogomesdev.github.io/regex-automata/) |
| [**json2types**](https://github.com/RodrigoGomesDev/json2types) | JSON samples → TypeScript types, Zod schemas and JSON Schema, merging samples into optional fields, unions and enums. | [demo](https://rodrigogomesdev.github.io/json2types/) |

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | TypeScript, Python, SQL, JavaScript, C# (.NET), PHP |
| AI | LLM APIs, structured output, web search in LLM pipelines |
| Data | PostgreSQL, DuckDB, MotherDuck, Parquet, ETL pipelines |
| Back-end | Node.js, NestJS, Supabase, REST, tRPC, OAuth 2.0 / JWT |
| Front-end | React, Next.js, Tailwind CSS, React Query, Zustand, Storybook |
| Cloud and DevOps | AWS, Docker, Kubernetes, ArgoCD, GitHub Actions, GitLab CI, Vercel |
| Testing | Vitest, Jest, Playwright |
