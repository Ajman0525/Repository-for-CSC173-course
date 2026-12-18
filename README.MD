# CSC173 Course Repository

**Author:** Ajman L. Mocsana  
**Program:** BS Computer Science — Mindanao State University – Iligan Institute of Technology (MSU-IIT)  
**Course:** CSC173

Central repository containing coursework activities, the midterm Vision Transformer project, and the final Deep Computer Vision project.

---

## Repository Structure

```text
Repository-for-CSC173-course
├── activities/
│   ├── 01/
|   |   └── CSC173_Lecture01_TensorFlow_Demo.ipynb
│   ├── 03/
|   |   ├── MOCSANA_CSC173_Lecture03_Deep_Computer_Vision_Demo.ipynb
|   |   └── notes.md
│   ├── 04/
|   |   └── Group1_FineTuning.ipynb
│   └── 05/
|       ├── ai-log.md
|       └── answers.md
├── midterm-project/
│    │   G12-Flood-Aware-Dynamic-Delivery-Routing-via-Vision-Transformers/
│    ├── .gitignore                     
│    ├── Pipfile                       
│    ├── Pipfile.lock                    
│    ├── README.md                       
│    ├── flood_vit_classifier.ipynb      
│    ├── image_classifier.py            
│    ├── splits.csv                     
│    └── flood_dataset/
│        └── Dataset/
│            ├── images/                 
│            └── labels/                 
├── final-project/
│   ├── images/
│   ├── additives_db.json
│   ├── Ingredient_Checker.ipynb
│   ├── progress.md
│   ├── proposal.md
│   └── README.md
├── LICENSE
└── README.md
```

---

## Contents Overview

### Course Activities (`activities/`)

| Folder | Description |
| :--- | :--- |
| [`activities/01/`](./activities/01/) | CSC173 coursework activity 01 |
| [`activities/03/`](./activities/03/) | CSC173 coursework activity 03 |
| [`activities/04/`](./activities/04/) | CSC173 coursework activity 04 |
| [`activities/05/`](./activities/05/) | Reinforcement Learning exercises (MDPs, value vs. action-value functions, grid world navigation, and policy evaluation) |

---

### Midterm Project — Flood-Aware Dynamic Delivery Routing via Vision Transformers
* **Folder:** [`midterm-project/G12-Flood-Aware-Dynamic-Delivery-Routing-via-Vision-Transformers/`](./midterm-project/G12-Flood-Aware-Dynamic-Delivery-Routing-via-Vision-Transformers/)
* **Full Documentation:** [`README.md`](./midterm-project/G12-Flood-Aware-Dynamic-Delivery-Routing-via-Vision-Transformers/README.md)
* **Overview:** Collaborative Vision Transformer / TensorFlow & Keras road passability classification pipeline trained and evaluated on a merged Kaggle roadway flooding dataset and local street imagery from Barangay Mahayahay and Barangay San Miguel, Iligan City (`clear`, `passable`, `impassable`).
* **Key Files:**
  * `flood_vit_classifier.ipynb` — model training and evaluation notebook
  * `image_classifier.py` — automated road passability classification script
  * `splits.csv` — train / validation / test dataset splits (80/20 split configuration)
  * `flood_dataset/` — dataset directory
  * `Pipfile` / `Pipfile.lock` — reproducible Python dependency management

---

### Final Project — Food Packaging Ingredient Scanner
* **Folder:** [`final-project/`](./final-project/)
* **Full Documentation:** [`README.md`](./final-project/README.md) | [`proposal.md`](./final-project/proposal.md) | [`progress.md`](./final-project/progress.md)
* **Overview:** End-to-end two-stage Deep Computer Vision and rule-based safety pipeline that detects word/code regions on food packaging (`YOLOv8n`), transcribes cropped text patches with a fine-tuned Vision Transformer (`TrOCR`), and flags **INS/E-numbers**, **pork/haram risks**, **major allergens**, and **dietary notes** (`MSG`, `PKU`) using a normalized SQLite knowledge base (`v2.1`, 71 canonical entities) and a Gradio web demo.
* **Key Files:**
  * `Ingredient_Checker.ipynb` — complete Colab notebook (`YOLOv8n`, `TrOCR` fine-tuning, SQLite `v1 -> v2 -> v2.1` ablation, and live Gradio UI)
  * `additives_db.json` — exported catalog of 56 E/INS codes, 5 pork/haram risks, and 10 major allergens
  * `images/` — dataset sample, training/CER curves, smoke test, and real-world Philippine packaging scans

#### Key Results Summary

| Stage / Benchmark | Split | Headline Metric |
| :--- | :--- | :--- |
| `YOLOv8n` Text Localization | Val (`n=1,092`, Ep 12) | **75.15%** mAP@0.5 (`P=0.8272`, `R=0.6792`) |
| `YOLOv8n` Text Localization | Held-Out Test (`n=1,092`) | **76.12%** mAP@0.5 (`45.07%` mAP@0.5:0.95, `P=0.8231`, `R=0.6934`) |
| `TrOCR` Zero-Shot Baseline | Full Val (`n=1,092`) | **23.52%** lower CER / **47.17%** exact-case CER |
| `TrOCR` Fine-Tuned (3 epochs) | Full Val (`n=1,092`) | **8.04%** lower CER (**-65.8% rel.**) / **8.40%** exact-case CER |
| `TrOCR` Fine-Tuned (3 epochs) | Held-Out Test (`n=1,092`) | **10.69%** lower CER / **11.20%** exact-case CER |
| SQLite Matcher `v2.1` | 4 OCR-Corrupted Cases | **P=1.000**, **R=0.938**, **F1=0.968** *(excl. 1 surfaced `E150a/E150d` tie alert)* |
| Real-World Packaging Scans | 4 Local Labels w/ Allergen Panels | Declared allergen recall: **15/30 (50.0%)** in `v2` → **28/30 (93.3%)** in `v2.1` |

*Disclaimer: The final project is an academic decision-support prototype and does not replace official Halal certification or manufacturer allergen declarations.*

---

## License

This repository is licensed under the terms in [`LICENSE`](./LICENSE).