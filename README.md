# Playbook for Trans Digital Safety & AI Risk Mitigation

**Date:** 2025-08-15

This repository kickstarts a community, research-grade effort to map algorithmic harms against trans communities and ship *practical, open-source* countermeasures. It is structured for peer review and iterative improvement on GitHub.

## What’s inside
- Practitioner-ready docs (`/docs`) aligned to the brief (Executive Summary; Threat Taxonomy; Best Practices; Checklists; Templates; Legal/Ethical Map; Metrics & Audit Plan; Reading List).
- Copy-pasteable checklists (`/checklists`) and letters (`/templates`).
- An evaluation harness plan and starter configs (`/evaluation`).
- Research tasks and dataset scaffolds (`/data`, `/notebooks`, `/scripts`).
- Governance and licensing (`/policy`), including **CC BY 4.0** for text and **MIT** for code.

## Scope & centering
- **Geography:** North America first, with global notes where strong sources exist.
- **Modalities:** face/voice/gait recognition, NLP misgendering & moderation, recommenders, ad-tech & location tracking, credit/insurance/employment screening, EHR/health data, school & carceral surveillance, doxxing/extortion.
- **Lifeworlds:** social media & dating, healthcare, workplace/HR, finance & housing, education, travel/border, protests.
- **People first:** Center multiply marginalized trans people (e.g., Black & Brown trans women, immigrants, youth, sex workers, disabled folks).

## Impact/Effort top 10 (quick wins up top)
1. **Turn on Global Privacy Control (GPC)** in your browser; enable open‑source tracker blocking (uBlock Origin, Privacy Badger). *Low effort / High impact.*
2. **Use end‑to‑end encrypted comms** (Signal) for sensitive chats; minimize SMS. *Low/High.*
3. **Harden phone & accounts** (passcode, passkeys, MFA, Safety Check (iOS), Android Personal Safety; lock down ad IDs). *Low/High.*
4. **Data broker deletions** via CA Delete Act portal (when live) and state registries; run periodic opt-outs. *Medium/High.*
5. **Platform safety controls**: lock DMs/mentions; filter keywords; collect evidence; use appeals templates for misgendering/deadnaming. *Low/Medium.*
6. **Clinic/EHR safeguards**: set preferred name/pronouns; restrict sensitive notes; double-check insurer communications; use provider checklist. *Medium/High.*
7. **Protest/border safety**: minimize device data; disable biometrics; no unlocked face/voice; plan comms. *Medium/High.*
8. **Org crisis playbook**: rapid takedown, swatting protocol, evidence log, lawyer/escalation rolodex. *Medium/High.*
9. **Researcher guardrails**: data minimization, community review, consent that avoids outing; avoid naïve de‑identification. *Low/High.*
10. **Engineer/policy levers**: add model cards, bias evals for gendered outputs; appeals UX; push for state privacy enforcement & anti‑doxxing reforms. *Medium/High.*

See `/docs/01-executive-summary.md` for condensed recommendations and `/docs/07-metrics-audit-plan.md` for evaluation.

## Where you (the maintainer) can add value fast
- Build auditable test sets for **misgendering** (NLP) and **ASR**; script measurement.
- Pilot **GPC + tracker blocking** configs and measure ad‑tech reduction.
- Draft **platform appeal** and **data broker opt‑out** automation.
- Contribute **per‑state** policy notes focused on high‑risk jurisdictions (see `/docs/11-us-context-red-states.md`).

## Contributing
Please read `/policy/CONTRIBUTING.md` and `/policy/CODE_OF_CONDUCT.md`. Cite sources (publisher, title, date). Prefer 2023–2025, trans‑led or high‑quality research/journalism. Maintain a skeptical, non‑pathologizing tone.

## Licenses
- Text: CC BY 4.0 (`/policy/LICENSE-CC-BY-4.0`).
- Code & configs: MIT (`/policy/LICENSE-MIT`).
