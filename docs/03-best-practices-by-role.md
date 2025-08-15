# C. Best Practices by Role

## Individuals
- **Device hygiene (low effort):** enable **GPC**, **uBlock Origin**, **Privacy Badger**; block third‑party cookies; review app permissions monthly; use **passkeys/MFA**; prefer **Signal**; disable SMS 2FA on critical accounts; reset/disable **advertising IDs** (Android/iOS); turn on **Safety Check** (iOS) and **Personal Safety** (Android).
- **Anti‑outing tactics:** set platform **display name** and **username** consistently; lock friend lists; restrict who can tag you; scrub **EXIF** metadata before posting photos; maintain “public” and “private” personas; keep a list of old emails/aliases to update or delete.
- **Evidence & escalation:** screenshot/URL evidence; export data; file a report with platform; use the **misgendering appeal** template; escalate via trusted civil‑society (GLAAD, EFF, ACLU) when needed.
- **Travel/border:** travel with minimal data; full‑disk encryption; disable biometrics; log out of social accounts; consider a “clean” device.

## Community orgs & mutual aid
- **Crisis protocols:** designate an on‑call lead; document doxxing/swatting; pre‑draft takedown letters; maintain a secure **escalation rolodex** (platform contacts, lawyers, reporters); conduct tabletop exercises.
- **Consentful data handling:** collect only what you need; separate identities from services; encrypt at rest; rotate access; publish a short **Data Promise**.
- **Rapid takedown playbooks:** time‑boxed triage, evidence capture, parallel reports to platforms and hosts; engage **registrars/CDNs** for faster removal when threats escalate.
- **Privacy‑first comms stack:** E2EE chat (Signal), password manager, secured email, shared drives with least‑privilege, role‑based access, vetted automation only.

## Researchers/IRBs
- **Minimize & justify** any SOGI collection; avoid “gender classification” tasks; document risks.
- **Consent that avoids outing:** allow **pseudonyms**; decouple legal name; describe downstream sharing; give **withdrawal & deletion** paths.
- **De‑identification pitfalls:** small sub‑group + quasi‑identifiers can re‑identify; avoid sharing raw timestamps/locations/voice; aggregate.
- **Community review:** pre‑registration + community advisory review; compensate participants; publish **harm audits** alongside papers.

## Clinicians & service providers
- **EHR flags:** set **preferred name/pronouns**; avoid copying deadnames; restrict sensitive notes; verify insurer communications don’t out patients.
- **Access controls & logs:** ensure staff are trained; audit who accessed charts; provide patient portal settings to hide certain info from proxies.
- **Legal constraints:** track **Section 1557** and state laws; keep a referral list for shield‑law states; never put non‑clinical judgments in the chart.

## Engineers/companies
- **Model cards & safety rails:** document gendered outputs; *never* infer gender from face/voice; suppress gendered pronouns unless provided; allow user‑provided pronouns.
- **Bias evals:** report misgendering rates; FR false‑positive disparity; ASR WER by voice type; content moderation precision/recall for misgendering.
- **Appeals UX:** single “report misgendering/deadnaming” route; fast SLAs; human review for escalations; publish enforcement transparency.
- **Privacy‑by‑default:** honor **GPC**; minimize data; delete fast; ship accessible privacy controls.

## Policymakers
- **Accountability:** adopt the **NAIC AI Bulletin** model for insurers; require AEDT audits; fund civil‑society red‑teaming.
- **Privacy & data brokers:** enforce registries; honor **GPC**; implement CA‑style **Delete Act** portals.
- **Anti‑doxxing & swatting:** narrowly tailored laws that target **harmful intent**, not publication of truthful info per se; fund hotlines and rapid response.
- **Education & carceral:** curb student‑monitoring overreach; limit carceral voiceprints; require transparency and opt‑outs where feasible.
