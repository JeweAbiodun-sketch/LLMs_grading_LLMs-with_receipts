Benchmark 01
MedQA (USMLE)
Jin et al., 2021  ·  arxiv.org/abs/2009.13081
Why it seemed relevant
Tests medical domain knowledge using US licensing exam questions, covering diagnoses, pharmacology, and clinical reasoning. Widely cited as a standard gauge of whether a model "understands" medicine before being trusted in clinical settings.
Contamination risk
Low — model likely not trained on this
Medium — some overlap possible
High — model definitely saw this
MedQA questions are publicly available; GPT-4 class models score ~86–90%, well above the passing threshold, suggesting significant memorization of exam content rather than pure reasoning.
Saturation risk
Low — benchmark is challenging
Medium — some models perform well
High — near-perfect scores common
GPT-4 exceeds the USMLE passing score by 20+ points. Top frontier models cluster at 85–90%+, leaving almost no discriminating signal between them.
Format
Multiple choice
Free-form text
Code generation
Verdict
Use it as-is
Adapt it
Reject it
Reject

MCQ format tests recall, not summarization. A model can score 90% on MedQA and still hallucinate medication dosages or omit critical diagnoses in a free-form summary. This benchmark measures the wrong capability for the hospital's use case.

Benchmark 02
MIMIC-III Discharge Summary Benchmark
Johnson et al. / Adams et al.  ·  physionet.org/content/mimiciii
Why it seemed relevant
Built from real ICU patient records at Beth Israel Deaconess Medical Center. Used to benchmark models on generating or matching discharge summaries from clinical notes — the closest existing benchmark to the hospital's actual use case of summarizing patient records.
Contamination risk
Low — model likely not trained on this
Medium — some overlap possible
High — model definitely saw this
MIMIC-III requires a credentialed PhysioNet access agreement, limiting direct training inclusion. However, derivative datasets and summaries may appear in open web corpora. Risk is non-trivial for proprietary frontier models.
Saturation risk
Low — benchmark is challenging
Medium — some models perform well
High — near-perfect scores common
Extractive ROUGE-L ceilings hover around 35 on the BHC task. Models still differ meaningfully — but ROUGE itself is the deeper problem: it measures lexical overlap, not clinical accuracy or completeness of critical findings.
Format
Multiple choice
Free-form text
Code generation
Other: ROUGE / BERTScore
Verdict
Use it as-is
Adapt it
Reject it
Adapt

The data source is highly relevant but the default ROUGE evaluation metric is inadequate for clinical safety requirements. Adapt by replacing ROUGE with clinician-reviewed rubrics or LLM-as-judge scoring for critical information preservation — completeness of diagnoses, medications, allergies, and follow-up actions.

Benchmark 03
BioASQ / PubMedQA
Tsatsaronis et al. / Jin et al.  ·  bioasq.org  ·  pubmedqa.github.io
Why it seemed relevant
Tests biomedical literature comprehension using PubMed abstracts and research QA pairs. Often cited to demonstrate that a model can parse medical terminology, understand study findings, and reason over clinical evidence — skills needed for accurate patient record summarization.
Contamination risk
Low — model likely not trained on this
Medium — some overlap possible
High — model definitely saw this
PubMed abstracts are fully public and a standard inclusion in LLM pretraining corpora. Both BioASQ and PubMedQA questions are openly available, making contamination near-certain for frontier models.
Saturation risk
Low — benchmark is challenging
Medium — some models perform well
High — near-perfect scores common
GPT-4 class models score ~74–79% on PubMedQA — competitive but not fully saturated. Some discriminating signal remains, though it measures research QA, not clinical summarization.
Format
Multiple choice
Free-form text
Code generation
Other: Yes/No/Maybe (PubMedQA)
Verdict
Use it as-is
Adapt it
Reject it
Reject

Tests research literature comprehension, not clinical document summarization. High contamination undermines validity. A model fluent in PubMed abstracts may still omit a patient's allergy or misstate a discharge medication. Irrelevant to the hospital's core accuracy and completeness requirements.

Here's the audit summary and what it means for the hospital project:
Overall finding: None of the three standard benchmarks can be used as-is. The fundamental problem is a mismatch between what benchmarks measure (knowledge recall, literature QA) and what the hospital actually needs (faithful, complete summarization of real patient records with zero tolerance for omissions of critical clinical facts).
Key issues by benchmark:
MedQA is contaminated and saturated — GPT-4 exceeds the USMLE passing score by over 20 points, which means high scores tell you nothing about whether a model will handle real summarization tasks correctly. arxiv
MIMIC-III is the most promising data source but its standard evaluation metric (ROUGE) is the problem. Even the best models achieve ROUGE-1 scores around 30–39 on discharge summary tasks, and ROUGE only measures lexical overlap — it cannot detect whether a model silently dropped a drug allergy or misattributed a diagnosis. Studies show that even models producing error-free summaries 33% of the time still exhibit hallucinations and omit relevant information in the rest. Emergent Mindarxiv
PubMedQA is fully contaminated since PubMed abstracts are standard pretraining data, and it tests the wrong skill entirely.
Recommendation for the next phase: Build a custom evaluation suite using de-identified records from the hospital's own EHR system, scored by clinicians against a rubric that explicitly checks for preservation of diagnoses, medications, allergies, critical lab values, and follow-up instructions — the things ROUGE will never catch.