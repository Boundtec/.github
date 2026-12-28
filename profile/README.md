# Boundtec

**Local-first developer delivery tools and zero-lock-in BYO-server infrastructure.**

We build small, auditable systems in Rust and Go for engineering teams that want automation without giving up control of their code, secrets, or servers.

## Principles

- **Zero lock-in:** Your git repositories, your CI, your secret store, your servers.
- **Deterministic guardrails over blind trust:** Verify agent claims and infrastructure state with real tools (`git`, `gh`, Helm, OS sandboxes).
- **Safe defaults:** No silent auto-merges, no plaintext secrets in config, least-privilege execution.

## Open Source

- **[code-watch](https://github.com/Boundtec/code-watch)** — Local guard that checks your machine before risky code runs (cloned repos, agent shell commands, installs, downloads).
- **deliverd** *(launching January 2027, Apache-2.0)* — Local-first headless Rust daemon for ticket-to-PR coding agent pipelines.

---

[boundtec.co](https://boundtec.co)
