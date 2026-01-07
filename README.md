# Legal Standard Classification in Judicial Reasoning

This repository contains experimental notebooks exploring whether legal standards
(e.g. gross negligence vs. negation of gross negligence) are localized within judicial
reasoning texts from 20 decisions of serbian courts.

## Dataset description

This repository does not include the full judicial texts used in the experiments

The dataset consists of 20 Serbian court judgments (PDF format),
manually labeled by a legal expert into two classes:

- `gruba_nepaznja` (gross negligence found)
- `negacija_grube` (gross negligence explicitly rejected)

### Structure used in experiments

Each document was represented as:
- `filename`: unique full-text judgment identifier
- `text`: full judicial reasoning regarding negligence (extracted from PDF)
- `label`: legal expert legal classification

## Method
- TF-IDF + Logistic Regression
- Leave-One-Document-Out Cross-Validation (LOOCV)
- Comparison of:
  - manually selected gold passages
  - full reasoning texts
  - fixed-length sliding windows with document-level aggregation

## Key Finding
Segmenting judicial reasoning into fixed-length windows significantly improves
classification performance compared to treating the full text as a single block.

