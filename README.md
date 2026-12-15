# Hasan Guner

Technology and product leader, most recently CTO, with 21 years of building software products and platforms, mostly for banking, payments and insurance. That includes AI-based product development and AI/ML R&D projects with custom GPTs and locally trained models.

In my own time I build and test:

- **Local coding models on banking tasks:** Qwen4-35B-A3B on a Mac's GPU and Qwen3 Coder through Canonical's inference snap, scored on payment standards (IBAN, ISO 11649, ISO 4217, BIC, Luhn) and HumanEval.
- **Agentic development:** a public framework for Claude Code with a local model as worker, checked against Anthropic's and AWS's published practices.
- **Banking apps:** Core Copilot, a decision support system for core banking engineering teams (design stage).
- **Games:** a daily geography game.

[LinkedIn](https://www.linkedin.com/in/hsnguner) · Istanbul, Turkey

---

## Projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| **[Local LLM for Coding Testing Lab](https://github.com/Nichidosan/local-llm-for-coding-testing-lab)** | Open-weight coding models running on one machine, with disk, memory, tokens per second, and pass@k on payment-standard tasks (IBAN, ISO 11649, ISO 4217 and others) and HumanEval/0–19. **Qwen4-35B-A3B** (llama.cpp on the Mac's GPU, 14 Dec 2026): 30/30 on the standards tasks and 98/100 on HumanEval at 30–31 tokens/s ([results](https://github.com/Nichidosan/local-llm-for-coding-testing-lab/blob/main/docs/results/2026-12-14-qwen4.md)). **Qwen3 Coder** (Canonical's inference snap on CPU, 2–3 Dec): 15/30 with short prompts and 29/30 with the rule written in the prompt ([first pass](https://github.com/Nichidosan/local-llm-for-coding-testing-lab/blob/main/docs/results/2026-12-02-first-pass.md), [second pass](https://github.com/Nichidosan/local-llm-for-coding-testing-lab/blob/main/docs/results/2026-12-03-second-pass.md)); HumanEval 100/100. | Ubuntu, inference snaps, llama.cpp, Metal, Python, pytest | Public |
| **[Agentic Development Framework](https://github.com/Nichidosan/agentic-dev-framework)** | A working method for Claude Code as orchestrator with a local model as worker: an eight-step loop with four owner gates, templates (intent, spec, plan, review), project skills, a privacy hook and a RICE backlog. Checked practice by practice against Anthropic's AI-native SDLC and AWS AI-DLC. | Claude Code, ECC, Python, GitHub Actions | Draft, public |
| **AtlasVerse** | Daily geography game with a new round each day, made for short sessions on web and mobile. | Next.js 16, React 19, Postgres (PGlite, Neon), Drizzle, Vitest, Capacitor | In development, private |
| **Core Copilot** | Decision support system for core banking engineering teams: findings backed by sources, and an engineer approves each one. Designed to run on the bank's own servers with an open-weight model. | Python, Oracle Database, open-weight LLM on llama.cpp, retrieval-augmented generation | Design, private |

## Tools

- Claude Code with [ECC](https://github.com/affaan-m/ECC) (Everything Claude Code) for agents, skills, hooks and rules. The lab documents the workflow in [docs/ecc-usage.md](https://github.com/Nichidosan/local-llm-for-coding-testing-lab/blob/main/docs/ecc-usage.md).
- Cloud models, and open-weight models running locally: Qwen4 through llama.cpp, Qwen3 Coder through Canonical inference snaps.

## Background

- **Mirsis** (2019–2026): Senior Consultant, R&D Portfolio and Product Manager, Director of Technology and Innovation, then CTO (2023–2026), leading core banking delivery and core insurance and AI product development. Introduced AI-assisted development with a multi-agent coding framework.
- **QNB Turkiye** (2005–2017), Business Analyst to Senior Product Owner: credit risk rating, pricing and costing, IFRS 9 and corporate loans.
- MBA (Hult, London, 2018) · MSc Finance (Hult, Boston, 2019) · BSc MIS (Bogazici, 2005) · PMP · PSM I
- **Patents, papers and awards:** patent application (multimodal contact-centre AI) · IEEE ELECO 2025 co-author · Quantopian Daily Contest (2019), algorithmic trading: 8th of about 390 on 9 and 16 August, with a prize for each day in the top 10

## Weekly log and learnings

- Short weekly notes on what changed: [log/](log/)
- Lessons learned across the projects, by technology, project and date: [LESSONS-LEARNED.md](LESSONS-LEARNED.md)
