# Hasan Guner

Technology and product leader, most recently CTO, with 21 years of building software products and platforms, mostly for banking, payments and insurance. That includes AI-based product development and AI/ML R&D projects with custom GPTs and locally trained models.

In my own time I build and test:

- **Local coding models on banking tasks:** Qwen3 Coder running through Canonical's inference snap, scored on payment standards (IBAN, ISO 11649, ISO 4217, BIC, Luhn) and HumanEval.
- **Coding-agent frameworks:** Claude Code with ECC, with tests written first and every step recorded.
- **Banking apps:** Core Copilot, a decision support system for core banking engineering teams (design stage).
- **Games:** a daily geography game.

[LinkedIn](https://www.linkedin.com/in/hsnguner) · Istanbul, Turkey

---

## Projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| **[QwenCoder Lab on Canonical Inference Snaps](https://github.com/Nichidosan/qwencoder-on-canonical-inference-snaps)** | Qwen3 Coder (30B MoE, Q4_K_M) running locally through Canonical's inference snap. Records disk, memory and tokens per second, and pass@k on payment-standard tasks (IBAN, ISO 11649, ISO 4217 and others) and HumanEval/0–19. Runs on 2–3 Dec 2026: 15/30 on the standards tasks with short prompts ([first pass](https://github.com/Nichidosan/qwencoder-on-canonical-inference-snaps/blob/main/docs/results/2026-12-02-first-pass.md)) and 29/30 with the rule written in the prompt ([second pass](https://github.com/Nichidosan/qwencoder-on-canonical-inference-snaps/blob/main/docs/results/2026-12-03-second-pass.md)); HumanEval/0–19 100/100. | Ubuntu, inference snaps, llama.cpp, Python, pytest | Public |
| **AtlasVerse** | Daily geography game with a new round each day, made for short sessions on web and mobile. | Next.js 16, React 19, Postgres (PGlite, Neon), Drizzle, Vitest, Capacitor | In development, private |
| **Core Copilot** | Decision support system for core banking engineering teams: findings backed by sources, and an engineer approves each one. Designed to run on the bank's own servers with an open-weight model. | Python, Oracle Database, open-weight LLM on llama.cpp, retrieval-augmented generation | Design, private |

## Tools

- Claude Code with [ECC](https://github.com/affaan-m/ECC) (Everything Claude Code) for agents, skills, hooks and rules. The QwenCoder lab documents the workflow in [docs/ecc-usage.md](https://github.com/Nichidosan/qwencoder-on-canonical-inference-snaps/blob/main/docs/ecc-usage.md).
- Cloud models, and open-weight models running locally through Canonical inference snaps.

## Background

- **Mirsis** (2019–2026): Senior Consultant, R&D Portfolio and Product Manager, Director of Technology and Innovation, then CTO (2023–2026), leading core banking delivery and core insurance and AI product development. Introduced AI-assisted development with a multi-agent coding framework.
- **QNB Turkiye** (2005–2017), Business Analyst to Senior Product Owner: credit risk rating, pricing and costing, IFRS 9 and corporate loans.
- MBA (Hult, London, 2018) · MSc Finance (Hult, Boston, 2019) · BSc MIS (Bogazici, 2005) · PMP · PSM I
- **Patents, papers and awards:** patent application (multimodal contact-centre AI) · IEEE ELECO 2025 co-author · Quantopian Daily Contest (2019), algorithmic trading: 8th of about 390 on 9 and 16 August, with a prize for each day in the top 10

## Weekly log and learnings

- Short weekly notes on what changed: [log/](log/)
- Lessons learned across the projects, by technology, project and date: [LESSONS-LEARNED.md](LESSONS-LEARNED.md)
