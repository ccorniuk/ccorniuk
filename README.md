# Cameron Corniuk

**Applied AI Architect & Builder**  
*Systems That Work. No Hype. No Buzzwords. No BS.*

I design and ship working multi-agent workflows, portable AI tools, and automated creative production pipelines. Backed by 15+ years running real-world enterprise operations (Marketing Ops & RevOps).

Everything here comes out of real production setups I run daily across Antigravity, Claude Code, Codex, and ChatGPT. Frameworks are shared openly because the value lives in execution, not secrecy.

---

## Open-Source AI Systems & Tooling

| Repository | What It Solves | Built For |
| :--- | :--- | :--- |
| **[`agent-conference-room`](https://github.com/ccorniuk/agent-conference-room)** | Zero-dependency local multi-agent conference room (single-file Python CLI + optional dark Web Whiteboard UI). Human-gated floor controls, bounded A2A loops with `[CONVERGED]` stop, verbatim `<<<TURN>>>` prompt-injection framing, and least-privilege profiles across Claude, Codex, Grok, Gemini, custom CLIs, and manual seats. | Multi-model debates and architecture reviews |
| **[`crm-export-audit`](https://github.com/ccorniuk/crm-export-audit)** | 100% local, read-only CRM hygiene and schema-drift auditor for HubSpot and Salesforce CSV/JSON exports (zero API keys). Catches zombie custom fields, exact/fuzzy duplicate contacts and companies, stale deals, pipeline-at-risk totals, and cross-export schema drift. | Marketing Ops and RevOps audits |
| **[`utm-taxonomy-lint`](https://github.com/ccorniuk/utm-taxonomy-lint)** | Contract-driven UTM validator, GA4 Default Channel Grouping predictor (`utm channel`), PII-in-URL firewall, internal-UTM detector, and safe `utm build` CLI powered by a single `taxonomy.json`. | Attribution hygiene, Demand Gen, and Marketing Ops |
| **[`skill-lint`](https://github.com/ccorniuk/skill-lint)** | Read-only auditor and linter for AI skill libraries (`SKILL.md`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`). Catches broken YAML headers, cross-host drift, competing triggers, dead links, and always-loaded token bloat. | Multi-agent setups (Antigravity, Claude Code, Codex) |
| **[`local-video-studio`](https://github.com/ccorniuk/local-video-studio)** | Local video production pipeline with RMS-valley silence cutting, automatic iPhone HDR tone-mapping, linear `-14 LUFS` leveling, `freezedetect` QC gates, and dual-mask Chromium covers (plus automatic TikTok 3:4 crops). | Repeatable 16:9 and 9:16 content operations |
| **[`editorial-gates`](https://github.com/ccorniuk/editorial-gates)** | Deterministic pre-publish quality gates: AI-pattern cluster detection, sentence rhythm checks, inline citation verification, front-door title checks, and link/UTM hygiene. | Content ops, LinkedIn, blogs, and YouTube |
| **[`agent-os-starter`](https://github.com/ccorniuk/agent-os-starter)** | Five-file Markdown operating protocol (`PLAN.md`, hold-don't-guess `UNANSWERED.md` queue, append-only `DECISIONS.md`, 6-field `WORKLOG.md` handoffs) so multiple AI tools stay aligned on one project. | Cross-platform AI workflows |
| **[`ai-job-search-framework`](https://github.com/ccorniuk/ai-job-search-framework)** | Structured multi-skill job search system with parallel search tracks, Fit Scorecards, an Experience Library single source of truth, a mandatory changelog fabrication firewall, and an optional zero-dependency CLI. | End-to-end job search operations |

---

## How These Repos Are Structured

Each repo uses a three-layer architecture so one system runs cleanly across Antigravity, Claude Code, OpenAI Codex, and standalone terminals:

1. **Deterministic Core:** Plain Python commands for checks, validation, and repeatable execution with zero LLM API keys required.
2. **Portable Skills (`skills/<name>/SKILL.md`):** Open Agent Skills format validated automatically in CI with `skill-lint --strict`.
3. **Thin Host Adapters (`AGENTS.md`, `CLAUDE.md`):** Short pointers back to one canonical source of truth so instructions stop drifting across platforms.
