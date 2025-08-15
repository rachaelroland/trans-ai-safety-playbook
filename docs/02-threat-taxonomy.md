# B. Threat Taxonomy

For each threat: **Mechanism · Likelihood · Severity · Real cases · Who’s most at risk · Early‑warning signals · Sources**

## 1) Facial recognition (FR) misidentification & tracking
- **Mechanism:** one‑to‑many searches and face matching at airports, retail, or by police; biased datasets increase false positives for darker‑skinned people and women; some states/agencies use vendor watchlists.
- **Likelihood:** **Medium–High** (airports/border very common; some police departments; private venues vary).
- **Severity:** **High** — wrongful stops, arrests, doxxing, stalking.
- **Real cases:** Wrongful arrests incl. Robert Williams (Detroit) and others documented by ACLU; Clearview AI litigation and settlements limit use in some contexts but not nationwide. 
- **Most at risk:** Black and Brown trans women; immigrants; protesters; sex workers.
- **Signals:** sudden law‑enforcement interest after innocuous activity; venue “security” photos; airport secondary screenings.
- **Sources:** ACLU wrongful FR arrests overview; NIST FRVT demographics; Clearview settlements (ACLU IL; Reuters; court filings).

## 2) Voice/gait identification & ASR/TTS harms
- **Mechanism:** voiceprints (e.g., prison call systems) and gait recognition; ASR accuracy gaps and gendered defaults in voice assistants; TTS voices that force binary gender.
- **Likelihood:** **Medium** (high in carceral settings; growing elsewhere).
- **Severity:** **Medium–High** — outing, surveillance, denial of services.
- **Real cases:** Securus/JPay voiceprint systems; research on gender gaps in multilingual ASR; Mozilla Common Voice adding inclusive gender metadata.
- **Most at risk:** incarcerated people & contacts; accents; non‑binary and transfeminine speakers.
- **Signals:** consent-less “voice enrollment,” unusual account prompts for “voice verification.”
- **Sources:** EFF on carceral voiceprints; NYCLU on Securus; EMNLP‑2024 ASR gender disparity; Mozilla Common Voice updates.

## 3) NLP misgendering & content moderation failures
- **Mechanism:** LLMs/translations misgender; platforms allow targeted misgendering/deadnaming or require burdensome self‑reports; appeals inconsistent.
- **Likelihood:** **High** for public figures and activists; **Medium** for everyday users.
- **Severity:** **Medium–High** — reputational harm, harassment, deplatforming.
- **Real cases:** Policy rollbacks/decisions at X/Twitter (2023), Meta Oversight Board (2025), and YouTube policy changes (2025); GLAAD SMSI tracking.
- **Most at risk:** trans women & youth; creators; those in hostile states.
- **Signals:** surge in comments using wrong pronouns/name; automated policy notices denying reports.
- **Sources:** GLAAD SMSI; Washington Post on Oversight Board; platform policy pages.

## 4) Recommenders & amplification
- **Mechanism:** engagement‑based ranking boosts anti‑trans outrage; brand‑safe downranking of trans content.
- **Likelihood:** **High**.
- **Severity:** **Medium–High** — harassment waves, demonetization.
- **Sources:** GLAAD SMSI platform scorecards; investigative reporting.

## 5) Credit/insurance/employment screening
- **Mechanism:** automated identity resolution and legacy deadnames; algorithmic underwriting; AEDT tools with limited audits.
- **Likelihood:** **Medium**.
- **Severity:** **High** — lost jobs/housing/coverage.
- **Real cases & law:** CFPB complaints; EEOC guidance on AI tools; NYC Local Law 144; Colorado SB21‑169; NAIC Model AI Bulletin uptake by states.
- **Most at risk:** people with recent name/legal marker changes; immigrants; disabled folks.
- **Signals:** adverse actions citing “identity mismatch,” unexplained premium shifts.
- **Sources:** EEOC AI/ADA guidance; CO SB21‑169; NAIC Model Bulletin adoption.

## 6) Location & ad‑tech tracking / data brokers
- **Mechanism:** SDKs and web trackers build profiles (including LGBTQ‑related visits) sold by data brokers; opt‑out is fragmented; some states require universal signals (GPC).
- **Likelihood:** **High**.
- **Severity:** **Medium–High** — outing, stalking, targeted harassment.
- **Real cases:** FTC suit against Kochava over sensitive locations; Grindr fined in Norway for ad‑tech sharing; state broker registries (CA, VT, OR, TX); CA Delete Act creates “one‑stop” deletion (by 2026).
- **Sources:** FTC v. Kochava; Norwegian DPA v. Grindr; CA Delete Act/CPPA DROP; Colorado AG GPC list.

## 7) Health data & EHR leakage
- **Mechanism:** misconfigured EHRs; insurer portals; name/pronoun not propagated; decision tools violating nondiscrimination.
- **Likelihood:** **Medium–High**.
- **Severity:** **High** — outing to family/employers; denied coverage.
- **Law:** HHS Section 1557 (2024) restores gender identity protections and covers algorithms; ONC USCDI v2 adds SOGI fields.
- **Sources:** HHS 1557 final rule; ONC USCDI v2; AMA guidance.

## 8) School surveillance & Title IX flux
- **Mechanism:** student‑monitoring software flags LGBTQ keywords; legal protections uneven in 2025 after courts vacated 2024 Title IX rule; some states mandate “outing.”
- **Likelihood:** **Medium–High** for K‑12; **Medium** higher ed.
- **Severity:** **High** in hostile states — forced outing, discipline.
- **Sources:** CDT on student monitoring; court rulings vacating 2024 Title IX rule; ACLU bill tracker.

## 9) Carceral surveillance
- **Mechanism:** voiceprint databases; call analysis; device monitoring for people on probation; video “visitation.”
- **Likelihood:** **High** once entangled with the system.
- **Severity:** **High** — continuous surveillance of people and their networks.
- **Sources:** EFF/NYCLU on Securus; ACLU guides; reporting on tablet ecosystems.

## 10) Doxxing, extortion & swatting
- **Mechanism:** publication of personal data; extortion; abuse of public records; fake emergency calls.
- **Likelihood:** **Medium–High** for visible activists; **Medium** otherwise.
- **Severity:** **High** — real‑world threats.
- **Sources:** PEN America Field Manual; CISA/FBI swatting guidance; DHS doxxing brief.
