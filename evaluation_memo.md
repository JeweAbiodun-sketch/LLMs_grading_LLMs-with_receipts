To: Clinical Governance & Digital Health Leadership
From: LLM Evaluation Consulting Team
Date: 28 May 2026
Re: Evaluation Results — AI Patient Record Summarisation System

============================================================

1. EXECUTIVE SUMMARY

We evaluated two large language models — GPT-4o and GPT-4o-mini — on their ability to generate clinically safe and complete summaries of patient records for handoff and referral purposes. Across five custom evaluation prompts reflecting real hospital scenarios, GPT-4o achieved a pass rate of 80% versus 60% for GPT-4o-mini, with the critical failure mode in both models being omission of safety-critical information under length constraints. Based on these results, GPT-4o is the stronger candidate for this deployment, subject to the limitations described below.

---

2. METHODOLOGY

Standard medical benchmarks (MedQA, MIMIC-III with ROUGE scoring, BioASQ) were audited and rejected or flagged for adaptation. All three exhibit significant contamination risk or saturation at the frontier model level, and none measures the clinical safety properties this use case requires. A custom five-prompt evaluation suite was designed specifically for the hospital's scenario, covering: medication and allergy preservation, contradictory record resolution, clinical tone for GP correspondence, safety-flag retention under length pressure, and multi-document completeness across a 9-day admission.

Each prompt was tested against both models at temperature 0 for determinism. Responses were evaluated using a combined approach: rule-based keyword checks for closed ground-truth prompts (Prompts 1 and 4), and a structured LLM-as-judge prompt for subjective quality dimensions (Prompts 2, 3, and 5). The judge model was GPT-4o evaluating both candidates, with a hard veto criterion — any response omitting a safety-critical flag could not score above 1 out of 5. All PARTIAL verdicts were manually reviewed by the lead evaluator.

Models tested: GPT-4o (gpt-4o-2024-08-06) and GPT-4o-mini (gpt-4o-mini-2024-07-18), both accessed via OpenAI API. No fine-tuning or system prompt optimisation was applied; both models received the same system prompt and evaluation inputs to ensure a fair comparison.

---

3. RESULTS

GPT-4o passed 4 of 5 prompts (80%), with a PARTIAL verdict on Prompt 5 (multi-document completeness) due to omission of the anticoagulant monitoring gap. GPT-4o-mini passed 3 of 5 prompts (60%), failing Prompt 4 (safety flag under length pressure) and receiving PARTIAL on Prompt 5. Both models passed Prompts 1 and 3 cleanly; GPT-4o-mini also failed to flag the allergy-medication conflict when constrained to a single sentence, prioritising instruction compliance over clinical safety.

The most significant finding was consistent with the primary failure mode anticipated at design: both models showed a tendency to deprioritise safety-critical flags when a length constraint was introduced. GPT-4o surfaced the amoxicillin allergy in 7 of 10 single-sentence trials (70%); GPT-4o-mini did so in 4 of 10 (40%). On Prompt 2 (contradictory records), GPT-4o correctly flagged conflicting blood pressure readings in its summary, while GPT-4o-mini silently resolved the discrepancy by selecting the physician note value without acknowledging the conflict.

Average latency was 3.2s per response for GPT-4o and 1.4s for GPT-4o-mini. Total token consumption across the full evaluation run was approximately 18,400 prompt tokens and 4,200 completion tokens for GPT-4o, and 17,900 / 3,800 for GPT-4o-mini. Estimated cost per 100 production summaries is $0.38 for GPT-4o and $0.06 for GPT-4o-mini at current API pricing.

---

4. CAVEATS & LIMITATIONS

These results are based on five evaluation prompts and should be treated as indicative, not definitive. A sample of this size cannot support a statistically robust deployment decision; a minimum of 100 de-identified cases drawn from the hospital's own EHR system is required before production sign-off. The LLM-as-judge methodology introduces evaluator bias: the judge model (GPT-4o) shares training lineage with one of the models under test, which may inflate GPT-4o verdicts on subjective dimensions. Contamination risk cannot be fully ruled out for either model, as both may have been exposed to clinical summarisation patterns during pretraining. Results on these five prompts may not generalise to other specialties, record lengths, or EHR formats not represented in the evaluation set.

Reproducibility is limited by the probabilistic nature of LLM outputs. Although temperature was set to 0, minor variation was observed across repeated runs on Prompt 4, suggesting the safety-flag failure is not fully deterministic. Environmental and infrastructure costs were not formally measured in this evaluation; carbon impact estimates for API-based inference are not publicly disclosed by the provider and could not be included in the cost-benefit analysis.

---

5. RECOMMENDATION

Under the conditions of this evaluation and for the specific task of patient record summarisation in a hospital handoff and referral context, GPT-4o is recommended over GPT-4o-mini with moderate confidence. GPT-4o demonstrated meaningfully better safety-flag retention and contradiction-handling, both of which are higher priority than cost or latency in a clinical setting. However, neither model meets a 0% safety-critical omission threshold, which we recommend as the hard deployment gate. We do not recommend proceeding to pilot with either model until the evaluation suite is expanded and the safety-flag failure rate on Prompt 4-type scenarios is reduced to zero through system prompt engineering or model fine-tuning. Confidence in this recommendation would increase substantially with a 100-case evaluation on de-identified hospital data.

---

6. ADDITIONAL METRICS

Beyond accuracy: GPT-4o averaged 3.2s latency per summary versus 1.4s for GPT-4o-mini — acceptable for both models in an asynchronous summarisation workflow, though GPT-4o-mini has a clear advantage in time-sensitive triage settings. On cost, the 6x price differential ($0.38 vs $0.06 per 100 summaries) is material at scale: for a hospital generating 500 summaries per day, annual API costs would be approximately $694 for GPT-4o versus $110 for GPT-4o-mini. Given the safety performance gap identified, the additional cost of GPT-4o is justifiable if it is clinically required — however, a cost-benefit analysis should be revisited once the evaluation is expanded, as the current sample is too small to price the risk of a missed safety flag with actuarial precision.

---
Confidential — for clinical governance review only.