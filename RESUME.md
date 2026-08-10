# Evan Scarpello

Long Beach, NY · evan.scarpello@gmail.com · [github.com/Evan-Scarpello](https://github.com/Evan-Scarpello) · [scarpello.dev](https://scarpello.dev)

Cybersecurity student (B.S. expected May 2027) and IT Associate at a regulated fintech lender. CompTIA Security+ certified. I run production IT for a GLBA/FCRA-regulated company — Microsoft 365/Entra, Salesforce, a ~157-device fleet, and the security perimeter — and build security-focused software: a NIST SP 800-171 self-assessment platform, AI voice agents gated by adversarial evals, and hardened full-stack web apps.

## Education

**University at Albany, SUNY** — B.S. Cybersecurity, Minor in Business — expected May 2027

- Board member, Cyber Defense Organization

## Certifications

CompTIA **Security+** · CompTIA A+ (Core 1 passed) · 19 FEMA/DHS independent-study certificates (ICS-100/200, NIMS, NRF, emergency management)

## Experience

### Big Think Capital — IT Associate — New York · Feb 2026–Present

Small-business lender operating under GLBA/FCRA.

- Own day-to-day IT for the company: Microsoft 365 + Entra ID administration, Salesforce CRM, phones, integrations, and the security perimeter every department depends on.
- Manage the full hardware fleet (~157 assets) in Snipe-IT; built PowerShell + REST automation for provisioning, checkout/check-in, and offboarding, with written SOPs and logging standards.
- Automated employee onboarding and provisioning across Microsoft 365 and the CRM, lead routing and assignment, and document/e-signature workflows using n8n, Salesforce, and the Claude API.
- Ship internal AI tooling into live, regulated operations — automation with guardrails rather than black boxes.

### Scarpello (scarpello.dev) — Partner & Co-founder — New York · 2026–Present

Two-person studio (with my brother) building AI automation, security & compliance automation, and websites for small businesses. Fixed scope, security-first, clients own everything.

- Designed and built the studio's site: Next.js 16 / React 19 / TypeScript, ~8,000 lines, Tailwind v4, Vercel — at $0 marginal running cost.
- Hardened every input path: API routes with body-size ceilings, per-field caps, honeypots, origin allowlists, and rate limits; Supabase telemetry behind deny-all RLS with a single capped `SECURITY DEFINER` RPC; security headers documented in config.
- Built a free AI-Readiness & Security Check: 14-question deterministic rubric with findings mapped to FTC Safeguards Rule §314.4, unit-tested scoring, print-to-PDF reports.

### Long Beach Recreation Center — Part-time Staff — Long Beach, NY · 2016–2023

Rink guard, youth coaching, maintenance, and event support while in school.

## Projects

### Oneten — CMMC Level 2 / NIST SP 800-171 readiness platform

- Free SPRS self-assessment covering **all 110 Rev 2 requirements** and 285 NIST 800-171A assessment objectives; implements the DoD Assessment Methodology exactly — 110-to-−203 scoring, per-gap POA&M eligibility, the SSP precondition gate, and conditional-eligibility determination — with a copy-ready SPRS submission block.
- Next.js / TypeScript / Supabase; **197 unit tests + 21 Playwright e2e tests gated in GitHub Actions CI**; server-authoritative scoring, deny-all row-level security, per-IP rate limiting, prototype-pollution-safe input validation.
- Bounded-authority AI copilot: guardrails enforced in code, not prompts — 34 controls always abstain, FIPS-validation claims force-downgraded — validated by an offline eval harness with **750 hand-derived golden determinations** and a ratchet-only deploy gate.

### AI Front Desk (hvac-voice) — voice-agent factory for HVAC shops

- Python pipeline that **compiles JSON-Schema-validated client configs into deployed Retell voice agents**: fail-fast state-machine validation (including BFS unreachable-state checks), idempotent create-or-update deploys, and `--verify` drift detection that diffs live agents against their config.
- Agents can't ship without passing a **13-scenario adversarial eval gate** (gas-leak/CO safety swerves, off-script probes); post-call ops pipeline via n8n → Slack + client email; PII redaction, 90-day retention, and signed recording URLs configured by default.

### Sprocket (+ 4 sibling verticals) — market-intelligence engine

- TypeScript deal-scoring and price-trend engine for used bikes, reused across golf (Mulligan), hockey (Rebound), lacrosse (Groundball), and gaming (Respawn) verticals.

## Skills

- **Security & compliance:** NIST SP 800-171 / CMMC, DoD Assessment Methodology, GLBA/FCRA environments, FTC Safeguards Rule, application hardening (RLS, rate limiting, input validation)
- **IT operations:** Microsoft 365, Entra ID, Salesforce, Snipe-IT, PowerShell, Windows & Linux, virtualization
- **Software:** Python, TypeScript, React/Next.js, SQL (Postgres/Supabase), REST APIs, Git, GitHub Actions CI, Vitest, Playwright
- **AI engineering:** Claude & OpenAI APIs, agent state machines, eval harnesses & golden datasets, n8n automation, Retell voice
