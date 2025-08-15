# G. Metrics & Ongoing Audit Plan

## Harm indicators
- **NLP:** Misgendering rate in generated/referring text; *Misgender@Top1*, *Pronoun‑Error Rate*; human‑rated respectfulness.
- **ASR/TTS:** Word error rate (WER) on trans/non‑binary voices; pronoun error rate; confidence calibration gaps.
- **FR:** False Positive Rate (FPR) and FNR by subgroup; disparity ratios (e.g., FPR_trans_women_of_color / FPR_baseline).
- **Moderation:** Appeal success rate; time‑to‑resolution (SLA); re‑harassment rate after takedown.
- **Ad‑tech:** Tracker requests blocked; % sites honoring **GPC**; reduction in broker hits after opt‑outs.
- **Service access:** Denial/adverse‑action rates pre/post name change; insurer reversal rate after dispute.
- **Support:** Time to crisis response; % staff trained; EHR audit events per 1k encounters.

## Evaluation harness
- **Test sets:** Curate *consented*, community‑reviewed corpora (bios, posts, ASR clips) with self‑provided pronouns/names. Avoid scraping sensitive communities.
- **Red‑team prompts:** misgendering traps; harassment paraphrases; edge cases (neopronouns; mixed languages); evaluation against *safety rails*.
- **Cadence:** quarterly audits; pre‑release evals for major model updates; publish **model cards** + scorecards.
- **Open tools:** use reproducible notebooks; log configs (seeds, versions); export anonymized error analyses for community review.
