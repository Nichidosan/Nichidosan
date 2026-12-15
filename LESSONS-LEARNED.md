# Lessons learned

Lessons from the projects on this profile, focused on the coding, collected from project notes, test reports and commit history. Each lesson starts with its month and its project. They are grouped by technology; the index below lists them by project, and the [weekly log](log/) has them by date.

| Project | Lessons in |
|---|---|
| [Local LLM for Coding Testing Lab](https://github.com/Nichidosan/local-llm-for-coding-testing-lab) | [Local models](#local-models-and-inference-snaps), [Coding agents](#coding-agents), [Python testing and safety](#python-testing-and-safety), [Banking and payment standards](#banking-and-payment-standards-in-code), [Ubuntu VMs on a Mac](#ubuntu-vms-on-a-mac) |
| AtlasVerse (private) | [Coding agents](#coding-agents), [Web and mobile apps](#web-and-mobile-apps), [Browser testing](#browser-testing) |
| Core Copilot (private) | Design stage: no coding lessons yet |

## Local models and inference snaps

- **Dec 2026 · QwenCoder Lab.** The qwen3-coder snap runs Qwen3-Coder-30B-A3B (Q4_K_M, 18 GB on disk) on llama.cpp, and picks the `cpu`, `nvidia-gpu` or `amd-gpu` engine from the hardware. Its API listens on 127.0.0.1 only until `http.host` is changed.
- **Dec 2026 · QwenCoder Lab.** A changed snap setting needs `sudo snap restart <snap>`; the sideload `set` asks and restarts by itself. Each model is a separate snap with its own ports, so two models can be installed side by side, and memory decides how many run at once.
- **Dec 2026 · QwenCoder Lab.** On a 36 GB Mac a VM gets about 26 GB: Q4 and Q5 GGUF files of the 30B model fit, Q6_K is too tight and Q8_0 (32.5 GB) does not fit.
- **Dec 2026 · QwenCoder Lab.** Published tests put the accuracy loss of 8-bit and 4-bit quantisation at about 1% or less ([Kurtic et al.](https://arxiv.org/abs/2411.02355), [Dettmers et al.](https://arxiv.org/abs/2208.07339)), but on other formats than GGUF, so the lab measures its own.
- **Dec 2026 · QwenCoder Lab.** On a 26 GB VM the CPU engine loaded the model, ran out of memory and restarted in a loop. Capping the context with `sudo qwen3-coder set env.llama-arg-ctx-size=32768` fixed it. `qwen3-coder status` says active before the model is loaded; `curl http://127.0.0.1:8340/v1/models` answers 503 until it is ready.
- **Dec 2026 · QwenCoder Lab.** A prompt that only names a standard (IBAN, ISO 11649) leaves the model to recall one detail, and it got that detail wrong in 3 of 6 tasks. Writing the rule and one published example into the prompt took the pack from 15/30 to 29/30 with the same model.
- **Dec 2026 · QwenCoder Lab.** A repair round (feeding back one failing test case) raised short-prompt results from 16/30 to 24/30, and added nothing once the rule was already in the prompt.
- **Dec 2026 · QwenCoder Lab.** In pass@k, an answer that times out or fails to return counts as a failed attempt; leaving it out would raise the score on the hardest tasks.
- **Dec 2026 · QwenCoder Lab.** An OpenAI-compatible endpoint lets existing tools (editor plugins, coding agents, the OpenAI Python library) use a local model by changing only the base URL.

## Coding agents

- **Dec 2026 · QwenCoder Lab.** ECC's `tdd-workflow` skill wrote failing tests before each fix and then broke the code on purpose to check them: 30 deliberate breaks, all caught, coverage 77% to 98%. It also found two gaps on its own. The cost was many parametrised test cases (46 became 184) and more usage than a hand-written fix.
- **Dec 2026 · QwenCoder Lab.** One deliberate break went uncaught the first time (the `%` check in the URL guard). A new test closed it. Breaking the code on purpose finds tests that only look complete.
- **Dec 2026 · QwenCoder Lab.** ECC as a Claude Code plugin loads in local sessions only, not in cloud sessions. Its rules are a separate copy step, its hook profile is set with `ECC_HOOK_PROFILE`, and the plugin and a full manual install should not be stacked.
- **Dec 2026 · QwenCoder Lab.** Qwen Code reaches a local OpenAI-compatible server with only `OPENAI_BASE_URL`, `OPENAI_API_KEY` and `OPENAI_MODEL`. ECC's Qwen install adds about 10,800 tokens of always-loaded context, which matters on a local model.
- **Nov 2026 · AtlasVerse.** Next.js 16 writes an `AGENTS.md` telling coding agents that its APIs differ from their training data and to read the docs bundled in `node_modules` first. Pinning the framework docs beside the code avoids outdated suggestions.

## Python testing and safety

- **Dec 2026 · QwenCoder Lab.** `RLIMIT_AS` cannot be set to 2 GB on macOS (`setrlimit` raises `ValueError`), so a memory limit for model-written code only works on Linux. The lab refuses to run that code anywhere else.
- **Dec 2026 · QwenCoder Lab.** A "local only" URL check has to refuse URLs that parsers read differently: user information (`@`), percent-encoding in the host, white space. Even then, `urllib` follows redirects and uses proxy settings from the environment, which are two more ways off the machine.
- **Dec 2026 · QwenCoder Lab.** A test passed for the wrong reason: the error text for unknown arguments contained the flag it was looking for. Strict assertions catch this.
- **Dec 2026 · QwenCoder Lab.** Results on a 20-problem slice of HumanEval are not comparable with full 164-problem scores. A fixed public subset is still a useful reference point next to custom tasks.

## Banking and payment standards in code

- **Dec 2026 · QwenCoder Lab.** COBOL `ROUNDED` rounds half away from zero, while Python's `Decimal` defaults to half-even. A straight port fails on 182.5 × 1% × 1 day.
- **Dec 2026 · QwenCoder Lab.** ISO 4217 minor units are not always 2: JPY and ISK have 0, BHD, KWD and TND have 3, and CLF has 4.
- **Dec 2026 · QwenCoder Lab.** Test data for standards tasks should come from published examples (the SWIFT IBAN Registry, ISO 11649 references). Tasks without a source say little to a reader who cannot check them.

## Web and mobile apps

- **Nov 2026 · AtlasVerse.** PGlite runs a full Postgres inside the Node process, so local development needs no Docker, and the same migrations run on managed Postgres (Neon). Only one process can open it, and its data folder must sit outside the project or the dev server keeps reloading.
- **Nov 2026 · AtlasVerse.** On serverless hosting, use the pooled database connection string and a small pool per instance. Rate limits kept in memory are per instance and need a shared store (Redis) under real traffic.
- **Nov 2026 · AtlasVerse.** Capacitor apps for iOS and Android can load the deployed website, so the site is deployed first and the apps follow it.
- **Nov 2026 · AtlasVerse.** A replay mode can leak content that is still live. Replays now serve only days that have ended in every time zone.

## Browser testing

- **Oct 2026 · AtlasVerse.** Test only what a build changed: map each changed file to the screens it touches and run those checks.
- **Oct 2026 · AtlasVerse.** Run headless browser test groups one at a time. Parallel software-rendered browsers make screenshots time out.
- **Nov 2026 · AtlasVerse.** Fixed viewports (1440×900, 1366×768, 1366×657 and a 390×844 phone) catch layout bugs that one screen size misses, such as a bar covering buttons on a phone.

## Ubuntu VMs on a Mac

- **Dec 2026 · QwenCoder Lab.** Multipass runs Ubuntu VMs on macOS with QEMU by default. Apple's Virtualization framework driver is in preview and has no native mounts. Ubuntu 26.04 launches by its version number or the `resolute` alias.
- **Dec 2026 · QwenCoder Lab.** Keep a repo that a VM mounts out of iCloud Drive: iCloud files can be cloud-only.
