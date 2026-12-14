<p align="center">
  <img src="LLM_EMOTION_SLR.png" width="800">
</p>

# Emotion Detection with LLMs: A Dataset-Centric Systematic Review

This repository accompanies the paper:

> **Emotion Detection with LLMs: A Dataset-Centric Systematic Review Revealing Taxonomy Bias and Text-Length Effects**  
> Natasha Tanzila Monalisa, Ranesh Naha, Alistair Barros, James Hughes  
> Under review at *Artificial Intelligence Review*

The repository provides **all non-proprietary materials** required to reproduce,
inspect, and extend the dataset-level and taxonomy-grounded analyses presented in
the paper.

---

## 📌 Scope of the Repository

This repository supports a **systematic literature review (SLR)** of **85 studies** on
LLM-based emotion detection published between **2015–2026**, focusing on:

- Emotion taxonomy coverage (Basic, Composite, Complex)
- Dataset-centric analysis across **55 benchmark datasets**
- Length-wise performance behaviour of LLMs
- Δ-based normalisation against same-study BERT-family baselines
- Explicit extraction of technical and conceptual limitations

The review protocol is registered on OSF: https://doi.org/10.17605/OSF.IO/736NS

---

## Repository structure

```
llm-emotion-slr/
├── README.md
├── LICENSE
├── LLM_EMOTION_SLR.png
├── data/
│   └── Data_extraction.xlsx
├── results/
│   └── section-2/
│       ├── readme.md
│       └── Row_level_perfromance_data.docx
|       └── bert_family_share_rows.csv
├── appendix/
│   ├── Quality Appraisal_with_sensitivity analysis.xlsx
│   └── search strategy/
│       └── Search_string_with_database_filters.docx
├── PRISMA Checklist/
│   └── PRISMA_2020_checklist.docx
└── scripts/
    ├── readme.md
    ├── Code-1
    ├── Code-2
    ├── Code-3
    ├── Code-4
    ├── Code-5
    ├── Code-6
    └── demo.gif
```

## Contents

| Folder | File | What it holds | In the paper |
|---|---|---|---|
| `data/` | `Data_extraction.xlsx` | Extraction records for the 85 included studies. Sheets: Studies, Datasets, Models, Performance, Challenges, Quality | Sect. 3.7; Tables 6, 9 and 13 |
| `results/section-2/` | `Row_level_perfromance_data.docx` | The 131 study–dataset–metric rows, grouped by text length | Sect. 4.3.2 |
| `appendix/` | `Quality Appraisal_with_sensitivity analysis.xlsx` | Criterion scores for all 85 studies, and a sensitivity analysis of the quality levels | Sect. 3.6 and 4.2; Appendix Table 13 |
| `appendix/search strategy/` | `Search_string_with_database_filters.docx` | The query run in each source, with search fields, filters, record counts and search dates | Sect. 3.3; Appendix Table 12 |
| `PRISMA Checklist/` | `PRISMA_2020_checklist.docx` | Completed PRISMA 2020 checklist | Sect. 3 |
| `scripts/` | `Code-1` to `Code-5` | Python scripts that compute average text lengths | Table 2 |
| `scripts/` | `Code-6` | Colab notebook that computes average text lengths for three more datasets | Table 2 |
---

## 🔁 Reproducibility Notes

- No proprietary datasets are redistributed.
- Dataset links and original citations are provided where applicable.
- All derived statistics are computed from publicly available sources.
- Performance values are reported exactly as stated in the original papers.

---

## 📖 Citation

If you use this repository, **please cite the paper**:

```bibtex
@article{Monalisa2026EmotionLLMSLR,
  title   = {Emotion Detection with LLMs: A Dataset-Centric Systematic Review Revealing Taxonomy Bias and Text-Length Effects},
  author  = {Monalisa, Natasha Tanzila and Naha, Ranesh and Barros, Alistair and Hughes, James},
  journal = {-------------------},
  note    = {Under review},
  year    = {2026}
}
```
