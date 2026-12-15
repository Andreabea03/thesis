# Plans de Vigilance Disclosure Analysis — README for Handover

## 1. Data sources

The Plans de Vigilance (PdV) used in the project come from: https://plan-vigilance.org/ 
All firms in the site with at least one published PdV have been included in the final dataset 
Some of them are standalone files, other are subsections of larger ESG documents. In the latter case the PdV section has been manually identified and extracted. The relevant code for this step is in Step0_PDF_Preprocessing_Pipeline.ipynb
The final dataset contains 869 documents and 176 firms, from 2018 to 2025 

The project also includes an extension using earnings call transcripts (ECTs) to test whether vigilance-related topics appear in investor-facing communication.
These documents have been extracted from the Bloomberg terminal, the firms covered are a subset of the ones in the PdV dataset, since not all firms pubish their earning calls 
The final dataset contains 2,177 documents and 98 firms, from 2016 to 2026.
 
---

## 2. Conceptual logic

The project treats disclosure quality as multidimensional.

| Dimension | Metric family | Interpretation |
|---|---|---|
| Legal coverage | Legal completeness | Whether the document formally covers the five duty-of-vigilance pillars |
| Concreteness | Specificity | Whether the text contains numbers, dates, named entities, countries, suppliers, audits, standards, certifications, etc. |
| Readability | Clarity | Whether the document is linguistically accessible |
| Boilerplate | Cheap-talk index | Whether the document is generic, repetitive, or similar to other firms' disclosures |
| Operational implementation | LLM/RAG actionability | Whether the firm describes concrete procedures, controls, monitoring, audits, training, or corrective actions |
| Commitment strength | LLM/RAG hedging | Whether the firm uses weak, conditional, aspirational, or non-binding language |
| Investor-facing visibility | ECT metrics | Whether vigilance-related issues appear in earnings calls |

Important interpretation rule:

> A complete Plan de Vigilance is not necessarily a high-quality Plan de Vigilance. Completeness measures formal coverage; the other metrics capture substantive disclosure quality.

---

## 3. Dropbox repository structure

The Dropbox repository is organized around a root folder called `Andrea`.

```text
Andrea/
├── Code/
│   ├── Step0_PDF_Preprocessing_Pipeline.ipynb
│   ├── Step1_PDV_full_pipeline_v1.ipynb
│   ├── Step2_ApiPipeline.ipynb
│   ├── Step3_Unified_results_analysis.ipynb
│   ├── Step4_ECT_pipeline.ipynb
│   └── Step5_PDV_ECT_joined_pipeline.ipynb
│
├── Data/
│   ├── PDV txt/ --> full PdV dataset divided by firm and year, in .txt format. This can be directly used in notebook 1 and 2. 
│   │   └── PDV_dataset.zip
│   │
│   ├── PDV test set txt/ 
│   │   ├── Accor /
│   │   ├── AirLiquid /
│   │   └── ...
│   │
│   └── Results/
│       ├── PDV full results no API/    -->  output of notebook 1
│       │   ├── pdv_full_metrics.csv
│       │   └── pdv_full_metrics.xlsx
│       │
│       ├── PDV test set results no API/
│       │   ├── pdv_full_metrics.csv
│       │   └── pdv_full_metrics.xlsx
│       │
│       ├── API_full_results.zip     -->  output of notebook 2
│       ├── full_results_PDV_API&noAPI.zip     -->  output of notebook 3
│       ├── full_results_ECT_analysis.zip     -->  output of notebook 4
│       └── full_results_joint_PDV_ECT_analysis.zip     -->  output of notebook 5
│
├── Earning Call Transcripts/
│   ├── ECT_PDF.zip  --> full ECT dataset divided by firm and quarter, in .pdf format. This can be turned into .txt and then used for analysis in notebook 4 
│   └── ECT_txt/  --> full ECT dataset divided by firm and quarter, in .txt format. This can be directly used in notebook 4 
│       ├── Accor/
│       ├── AirLiquid/
│       └── ...
│
├── Vigilance Plans/
│   └── readMe.txt -->  leads to a google drive containing the full PdV dataset divided by firm and year, in .pdv format. (aprox 7G)
│                                       contains the FULL PDFs, not the cropped versions containing only the PdV section 
│
└── Thesis/ --> Not relevant for the project, ignore this. 
```

### Main folders

| Folder | Role |
|---|---|
| `Code/` | Sequential notebooks for preprocessing, metric construction, API analysis, consolidation, ECT analysis, and final join |
| `Data/PDV txt/` | Full PdV TXT dataset archive |
| `Data/PDV test set txt/` | Smaller development/test set of PdV TXT files, organized by company |
| `Data/Results/` | Main generated outputs, both CSV/XLSX and zipped result folders |
| `Earning Call Transcripts/` | Bloomberg earnings call transcripts, both original PDF archive and extracted TXT files |
| `Vigilance Plans/` | Original vigilance-plan material / documentation |
| `Thesis/` | Thesis-writing material, can be ignored |

---

## 4. Recommended execution order

Run the notebooks in numerical order.

```text
Step0 → Step1 → Step2 → Step3 → Step4 → Step5
```

| Step | Notebook | Purpose | Main inputs | Main outputs |
|---|---|---|---|---|
| 0 | `Step0_PDF_Preprocessing_Pipeline.ipynb` | Converts / cleans original PdV PDFs into TXT files | Original PdV PDFs | Cleaned PdV TXT files |
| 1 | `Step1_PDV_full_pipeline_v1.ipynb` | Computes non-LLM PdV metrics | PdV TXT files | `pdv_full_metrics.csv`, `pdv_full_metrics.xlsx` |
| 2 | `Step2_ApiPipeline.ipynb` | Runs LLM/RAG analysis for actionability and hedging | PdV TXT files | LLM/RAG document metrics and audit files |
| 3 | `Step3_Unified_results_analysis.ipynb` | Combines non-LLM and LLM/RAG results; checks consistency across API runs | Step 1 + Step 2 outputs | `pdv_non_llm_plus_llm_rag_joined.csv/xlsx`, figures, tables |
| 4 | `Step4_ECT_pipeline.ipynb` | Analyzes earnings call transcripts for vigilance-related mentions | ECT TXT files | `ect_document_metrics.csv`, `ect_mentions_long.csv`, `ect_yearly_company_metrics.csv` |
| 5 | `Step5_PDV_ECT_joined_pipeline.ipynb` | Joins PdV and ECT results | Final PdV dataset + ECT metrics | `pdv_plus_ect_joined.csv` and joint analysis tables |

---

## 5. Data inputs

### 5.1 Plans de Vigilance

The PdV documents are TXT files extracted from PDFs. They are organized by company and year.

Typical file examples:

```text
PDV_2024_AllianzFrance.txt
PDV_2023_AirLiquid.txt
PVD_2021_Accor.txt
```

### 5.2 Earnings call transcripts

The ECT files are stored as TXT files under:

```text
Andrea/Earning Call Transcripts/ECT_txt/
```

Typical structure:

```text
ECT_txt/
├── Accor/
│   ├── Accor_2024_Q2.txt
│   └── Accor_2024_Q4.txt
├── BNPParibas/
│   ├── BNPParibas_2025_Q1.txt
│   └── BNPParibas_2025_Q2.txt
└── ...
```

Typical filename pattern:

```text
Company_YYYY_Qx.txt
```
---

## 6. Main outputs

### 6.1 Non-LLM PdV outputs

Located in:

```text
Andrea/Data/Results/PDV full results no API/
Andrea/Data/Results/PDV test set results no API/
```

Main files:

```text
pdv_full_metrics.csv
pdv_full_metrics.xlsx
```

These contain one row per PdV document and include:

- basic text statistics;
- legal completeness score;
- specificity score;
- readability / clarity metrics;
- cheap-talk / boilerplate score.

### 6.2 LLM/RAG PdV outputs

Stored in the API result archive:

```text
Andrea/Data/Results/API_full_results.zip
```

Expected LLM/RAG files include:

```text
pdv_llm_rag_document_metrics.csv
pdv_llm_rag_document_metrics.xlsx
pdv_llm_rag_retrieval_contexts.csv
pdv_llm_rag_sentence_scores.csv
pdv_llm_rag_evidence_long.csv
pdv_llm_rag_manual_review_subset.csv
pdv_llm_rag_results.jsonl
pdv_llm_rag_requests.jsonl
document_rag_batch_id.txt
```

Interpretation:

- `pdv_llm_rag_document_metrics.csv/xlsx` is the main document-level API output.
- `pdv_llm_rag_retrieval_contexts.csv` shows the text evidence passed to the model.
- `pdv_llm_rag_sentence_scores.csv` shows local retrieval scores.
- `pdv_llm_rag_evidence_long.csv` is useful for auditability because it stores evidence items cited by the model.
- `pdv_llm_rag_manual_review_subset.csv/xlsx` contains documents flagged for manual review.

Multiple audit files are intentional. They make the LLM/RAG pipeline more transparent.

### 6.3 Joined PdV outputs

Stored in:

```text
Andrea/Data/Results/full_results_PDV_API&noAPI.zip
```

Main files:

```text
pdv_non_llm_plus_llm_rag_joined.csv
pdv_non_llm_plus_llm_rag_joined.xlsx
```

This is the main PdV dataset for thesis analysis.

It contains:

- non-LLM metrics from Step 1;
- LLM/RAG actionability and hedging metrics from Step 2;
- consistency / stability checks from repeated LLM runs;
- analysis-ready variables used in figures and tables.

### 6.4 ECT outputs

Stored in:

```text
Andrea/Data/Results/full_results_ECT_analysis.zip
```

Main files:

```text
ect_document_metrics.csv
ect_mentions_long.csv
ect_yearly_company_metrics.csv
```

Interpretation:

- `ect_document_metrics.csv`: one row per earnings call transcript.
- `ect_mentions_long.csv`: one row per vigilance-related mention.
- `ect_yearly_company_metrics.csv`: aggregated firm-year ECT indicators.

### 6.5 Final PdV + ECT joined outputs

Stored in:

```text
Andrea/Data/Results/full_results_joint_PDV_ECT_analysis.zip
```

Main file:

```text
pdv_plus_ect_joined.csv
```

Other useful files:

```text
joined_summary.csv
joined_descriptive_statistics.csv
company_level_pdv_ect_summary.csv
yearly_joint_trends.csv
focused_pdv_ect_correlation_matrix.csv
ranked_pdv_ect_correlations.csv
comparison_pdv_quality_by_broad_ect.csv
comparison_pdv_quality_by_strict_core_ect.csv
comparison_pdv_quality_by_core_plus_relevant_dd.csv
```

This is the final dataset used to compare formal legal disclosure quality with investor-facing communication.

---

## 7. Metric definitions

### 7.1 Basic text metrics

Diagnostic variables used to describe document length and complexity:

- word count;
- character count;
- sentence count;
- paragraph count;
- average sentence length;
- average paragraph length;
- vocabulary size;
- type-token ratio;
- average word length;
- hapax ratio;
- long-word ratio.

These are controls and diagnostics. They are not, by themselves, measures of disclosure quality.

### 7.2 Legal completeness

Measures whether the PdV formally covers the five legal pillars:

1. risk mapping;
2. assessment procedures;
3. mitigation / prevention actions;
4. alert / whistleblowing mechanism;
5. monitoring of effectiveness.

Formula:

```text
legal_completeness_score = number_of_detected_pillars / 5
```

Interpretation:

- high score = broad formal legal coverage;
- low score = missing or weakly detected pillars;
- this does **not** prove that the plan is concrete, credible, or effective.

### 7.3 Specificity

Measures concreteness through textual anchors such as:

- numbers;
- dates;
- named entities;
- countries;
- sites;
- suppliers;
- audits;
- certifications;
- standards;
- operational terms.

Interpretation:

- high specificity = more concrete and verifiable language;
- low specificity = more abstract or generic language.

Limitation: regex-based and dictionary-based specificity is a proxy. It can be inflated by repeated legal references, years, headings, or company names.

### 7.4 Clarity

Measures readability using standard and custom indicators, including:

- LIX;
- French Flesch / Kandel-Moles;
- PDV-specific plainness score.

Interpretation:

- high clarity = easier to read;
- low clarity = longer sentences, heavier language, denser structure, or more internal references.

Limitation: legal texts can be complex but still informative. Low clarity should not automatically be interpreted as low disclosure quality.

### 7.5 Cheap talk / boilerplate

Measures generic or repetitive language using:

1. cross-company similarity within the same year;
2. within-document repeated n-grams.

Interpretation:

- high cheap-talk score = more boilerplate, generic, or repeated language;
- low score = more firm-specific language.

Important distinction: boilerplate is not the same as unreadability. A text can be clear but generic.

### 7.6 LLM/RAG actionability

Document-level metric based on retrieved evidence and structured LLM output.

Measures whether the plan describes concrete operational measures such as:

- audits;
- controls;
- monitoring;
- training;
- supplier evaluations;
- corrective action plans;
- implementation steps;
- follow-up procedures.

Output variables typically include:

```text
llm_rag_actionability_label
llm_rag_actionability_score
llm_rag_actionability_confidence
```

Interpretation:

- high actionability = stronger evidence of operational implementation;
- low actionability = mainly declarative, policy-level, or aspirational language.

### 7.7 LLM/RAG hedging

Document-level metric based on retrieved evidence and structured LLM output.

Measures weak, conditional, evasive, or non-binding language.

Examples of hedging cues:

```text
vise à
entend
souhaite
prévoit de
envisage de
cherche à
pourrait
peut
devrait
le cas échéant
dans la mesure du possible
progressivement
```

Output variables typically include:

```text
llm_rag_hedging_label
llm_rag_hedging_score
llm_rag_hedging_confidence
```

Interpretation:

- high hedging = weaker or more conditional commitment;
- low hedging = more direct and assertive commitment language.

---

## 8. LLM/RAG pipeline notes

The API pipeline is designed as a document-level RAG classifier, not as a simple sentence classifier.

Workflow:

1. Split documents into sentences.
2. Score sentences locally with cue dictionaries.
3. Retrieve candidate evidence for actionability, policy language, hedging, and strong commitments.
4. Add local sentence context.
5. Send a structured prompt to the OpenAI Batch API.
6. Receive structured JSON.
7. Validate evidence quotes.
8. Export document-level metrics and audit files.

Settings used for the project:

```text
TEMPERATURE = 0
BATCH_COMPLETION_WINDOW = "24h"
MAX_OUTPUT_TOKENS ≈ 1800
MAX_SEED_CANDIDATES_PER_DOC ≈ 50
CONTEXT_WINDOW = 1
MAX_RAG_CHARS_PER_DOC ≈ 25000
```
---

## 9. Environment and dependencies

The project is notebook-based and was developed in Python.

Main Python packages used across notebooks:

```text
pandas
numpy
matplotlib
scikit-learn
scipy
openai
pypdf
pdfplumber
pathlib
re
json
unicodedata
``

---

## 10. Path configuration

Several notebooks may contain local absolute paths from the original machine, for example:

```text
/Users/Andrea/Desktop/...
```

Before rerunning the project on another machine, update all base paths.
---
