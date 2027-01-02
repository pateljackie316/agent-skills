# Agent Skills

One practical AI-agent skill a day: small, tested playbooks I use with my
own agent, cleaned up and shared.

Each skill lives in its own folder with a `SKILL.md` you can drop into an
agent that reads skill files, or just read as a checklist.

## Skills

| Day | Skill | What it does |
| --- | --- | --- |
| 2026-12-28 | [rewrite-keep-numbers](rewrite-keep-numbers/SKILL.md) | Rewrite/compress Chinese text without losing a single number, date, percentage or comparison baseline. |
| 2026-12-29 | [external-code-audit](external-code-audit/SKILL.md) | Audit external code or a third-party skill in isolation — static read, pinned commit, SHA-256 list — then install only the locked, narrowed version. |
| 2026-12-30 | [dedicated-account-browser-profile](dedicated-account-browser-profile/SKILL.md) | Keep a secondary account signed in across agent browser tasks: dedicated named profile, exit check before sign-in, reuse the stored session. |
| 2026-12-31 | [documents-agent-handoff-parameters](documents-agent-handoff-parameters/SKILL.md) | Write a technical handoff for another implementing agent as official parameters and measured data only — provenance-labelled, unproven claims separate, no design guidance. |
| 2027-01-01 | [domain-keepalive-routing](domain-keepalive-routing/SKILL.md) | Route a domain to a parked or health-checked page: verify hostname, certificate, and account-scope constraints before handing over manual DNS steps, accept only on the real domain. |
| 2027-01-02 | [long-run-checkpointing](long-run-checkpointing/SKILL.md) | Checkpoint a long delegated run stage by stage — write back and read back each stage so a mid-run kill loses at most one stage. |

## How this repo is maintained

- One new skill per day, reviewed and sanitized before publishing. No credentials, no private data.
- Skills are written from real use, not theory. If a rule is in here, something broke without it.
