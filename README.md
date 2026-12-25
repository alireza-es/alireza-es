## Hi, I'm Alireza

**Lead Software Engineer, Applied AI**, in Calgary, Canada. I have 20+ years of experience building scalable systems and leading engineering teams. I now work where software architecture meets LLM products, mostly in domains where a wrong number matters: payroll, energy planning, and budgeting.

### What I've been building

- **[Budget AI](https://money.kyzed.com)**: an agentic budgeting assistant over a deterministic engine. Every number in model-written text is verified against the engine. It has prompt-injection canary tests, an autonomy dial with caps and undo, and an MCP server with OAuth 2.1.
- **[Kyzed](https://kyzed.com)**: an AI agent for deals. You describe what you want in one sentence; it watches marketplace, home, car, stay, and job listings, scores each find with an LLM, and sends only the best ones. Python, React, Firebase, and Google Cloud.
- **[Toastmasters Dashboard](https://tm.kyzed.com)** (in active development): independent analytics for 12,500+ Toastmasters clubs, with an AI assistant. Rules questions are answered with RAG over nine official rulebooks and handbooks, and each answer links to the official page it came from. It also has a read-only MCP server. TypeScript, React, Node.js, SQLite, and Google Cloud.
- **[Road Ready](https://rr.kyzed.com)**: co-built driving knowledge test practice for all ten Canadian provinces, with each province's official exam format, progress tracking, and an installable app. React, FastAPI, and PostgreSQL.

The code for these is private. The pinned repositories below are public.

### Evaluation engineering

Each of the three LLM products above has its own eval suite. Code grades whatever code can tell, reruns use saved answers where possible, and live runs have a cost cap.

| Product | What is measured |
| --- | --- |
| Budget AI | 100+ cases in five suites (tool use, data questions, sorting, budget building, voice in five locales), repeated trials, and a judge from another model family for what code can't grade |
| Kyzed | 371 matching cases (precision, recall, critical cases) checked on pull requests, top-3 ranking (NDCG), search recall, and chat edits scored on the saved record instead of the reply |
| Toastmasters Dashboard | 220+ questions checked against official figures and rulebook passages, with retrieval scored on its own (39 of 41 known passages found) |

One result: in Kyzed, the evals guided fixes that took first-ask success on scripted chat edits from 2 to 36 of 36, and false "done" claims from 10 to 0.

### How I work with AI

- Deterministic code owns the numbers; the model explains them.
- Evals and verification run before trust, and autonomy is earned.
- Agent output stays reviewable through instruction files, skills, and CI gates.

### Tools

| Area | Stack |
| --- | --- |
| AI | Claude API, Vercel AI SDK, agents and tool use, RAG, MCP, evals (code graders, LLM-as-judge, baselines), guardrails, Claude Code |
| Backend | TypeScript, Node.js, NestJS, Hono, C#, .NET 8, Python, GraphQL |
| Frontend | React, Next.js, microfrontends |
| Cloud and data | AWS, Azure, Google Cloud, Terraform, Pulumi, PostgreSQL/PostGIS, SQL Server, DuckDB |

### Research and writing

- MSc in Software Engineering, University of Calgary, 2026. Thesis: [Quantifying the Impact of Wildfire Smoke on Solar Energy Production](https://hdl.handle.net/1880/124800)
- Co-author, *Scrum: Principles and A Practical Approach*, Vol. 1 (2013) and Vol. 2 (2017)
- I write about AI engineering on [LinkedIn](https://www.linkedin.com/in/alireza-esmaeili/)

### Contact

[LinkedIn](https://www.linkedin.com/in/alireza-esmaeili/) · [alireza.es@gmail.com](mailto:alireza.es@gmail.com)
