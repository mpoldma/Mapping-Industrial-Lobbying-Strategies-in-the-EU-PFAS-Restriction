# Mapping Industrial Lobbying Strategies in the EU PFAS Restriction

This repository contains the data processing pipeline and AI-assisted text analysis used to map industrial lobbying strategies within the 2023 European Chemicals Agency (ECHA) public consultation. 

**Research Paper:** *Mapping Industrial Lobbying Strategies in the EU PFAS Restriction Using AI-Assisted Text Analysis* **Interactive Dashboard:** [Tableau Public - PFAS Consultation Analysis](https://public.tableau.com/app/profile/marko.poldma/viz/Dashboard22may/Story1)

---

## 📂 Repository Structure

The project is organized according to the research pipeline: from raw data extraction to the final Science for Profit Model (SPM) classification.

### [01_preprocessing](./01_preprocessing)
**Objective:** Transforming raw consultation data into a machine-readable format.
* **01_extract_echa_docx.ipynb**: Extracts public comments from ECHA Word documents.
* **02_translation_service.ipynb**: Uses GPT-3.5/4o-mini to detect languages and translate non-English comments.
* **01_variable_encoding.ipynb**: Generation of dummy variables and structural cleaning.

### [02_classification](./02_classification)
**Objective:** The "Two-Track" analysis of stakeholder stance and exemption requests.
* **stance_classification/**: Scripts for zero-shot and few-shot prompting to determine if a stakeholder supports or opposes the restriction.
* **sector_classification/**: Mapping stakeholders to NACE sectors and sub-sectors to enable cross-sectoral analysis.

### [03_argument_analysis](./03_argument_analysis)
**Objective:** Applying the Science for Profit Model (SPM) to lobbying tactics.
* **01_spm_argument_classification.ipynb**: The core pipeline for classifying lobbying argument types using GPT-4o-mini.
* **02_clustering_methodology.ipynb**: K-Means clustering used to select representative exemplars for few-shot modeling.
* **03_model_comparison_roberta.ipynb**: Benchmarking LLM performance against RoBERTa for argument classification.

### [04_dashboard_assets](./04_dashboard_assets)
**Objective:** Final data synthesis for visualization.
* **01_tableau_prep.ipynb**: Cleaning and long-formatting of the dataset.
* **pfas_final_dataset.csv**: The definitive dataset containing stance, sector, and argument classifications for all 5,642 comments.

---

## 👥 Authors & Acknowledgments
* **Lead Researchers:** Zina Gao, Valeria Francalanza, Marko Põldma
* **Institution:** University of Amsterdam
