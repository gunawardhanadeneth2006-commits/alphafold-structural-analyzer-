# 🧬 AlphaFold Structural Analyzer

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2546448.svg)](https://doi.org/10.5281/zenodo.2546448)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live Application](https://img.shields.io/badge/Live_App-Vercel-000000?logo=vercel)](https://alphafold-structural-analyzer.vercel.app)
[![Data Source](https://img.shields.io/badge/Data-EMBL--EBI_AlphaFold_v4-0284c7)](https://alphafold.ebi.ac.uk)

**Zero-Knowledge, Client-Side 3D Protein Confidence & Oncogenic Mutation Impact Workstation**

🔗 **Live Application:** [https://vercel.app](https://alphafold-structural-analyzer.vercel.app)

👨‍🔬 **Author:** A.G. Deneth Mihiranga (ORCID: `0009-0000-3356-0835`)  
📍 **Location:** Galle, Sri Lanka

---

### 🔬 Overview & Scientific Remarks
**AlphaFold Structural Analyzer** is a browser-native computational biomathematics and structural bioinformatics workstation designed to retrieve real 3D atomic models (`.pdb`) and Predicted Aligned Error (`.json`) matrices directly from the **EMBL-EBI AlphaFold Protein Structure Database (v4)**.

It bridges structural biology and computational oncology by enabling researchers to inspect per-residue structural confidence (`pLDDT`), domain packing (`PAE`), and clinically significant missense driver mutations in real time without uploading sensitive data to external servers.

---

### ⚡ Key Capabilities
- **Interactive 3D Backbone Visualizer:** Real-time 3D molecular rendering color-coded by per-residue `pLDDT` confidence bands (`≥90` Very High, `70–90` Confident, `50–70` Low, `<50` Disordered).
- **PAE Domain Heatmap & pLDDT Trajectory:** Quantitative domain packing evaluation and residue-by-residue confidence profiling across ordered cores and intrinsically disordered regions.
- **Clinical Oncogenic Hotspot Mapping:** Automated evaluation of major cancer driver mutations (including Human TP53 `R175H`, `G245S`, `R248Q`, `R249S`, `R273H`, `R282W`).
- **Narrated Video Walkthrough:** Built-in 4-scene researcher-voiced workflow guide with synchronized captions.
- **Publication-Grade Exports:** One-click `CSV` dataset and high-resolution `PNG` chart generation for research manuscripts.
- **Zero-Knowledge Privacy:** 100% client-side execution with zero server uploads or tracking.

---

### 📜 License & Attribution
- **Software License:** Open-source under the **MIT License**.
- **Data Attribution:** Structural predictions powered by the **EMBL-EBI AlphaFold Protein Structure Database** (`CC-BY 4.0`).
