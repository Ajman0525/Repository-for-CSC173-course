# Food Packaging Ingredient Scanner

**CSC173 Deep Computer Vision — Final Project**  
**Author:** Ajman L. Mocsana (BSCS, Mindanao State University – Iligan Institute of Technology)

An end-to-end two-stage Deep Computer Vision and rule-based safety pipeline that scans food packaging photographs, localizes dense ingredient text (`YOLOv8n`), transcribes cropped word/code regions using a fine-tuned Vision Transformer (`TrOCR`), and decodes **INS/E-numbers**, **pork/haram risks**, **major allergens**, and **dietary notes** (`MSG`, `PKU`) via a normalized SQLite knowledge base with length-aware fuzzy matching.

---

## 1. Architecture Overview

```text
Packaging Photo
   │
   ▼  Stage 1: Automated Text Localization
YOLOv8n (nc=1: packaging_text, max_det=626, imgsz=640)
   │
   ▼  Row-Based Reading-Order Sorting (top-to-bottom, left-to-right)
Cropped Word / Code Patches
   │
   ▼  Stage 2: Vision Transformer Text Recognition
Fine-Tuned TrOCR (microsoft/trocr-base-printed, 3 epochs, fp16)
   │
   ▼  Stage 3: Semantic Safety Engine (Matcher v2.1)
Normalized SQLite DB (71 entities: dim_additives, dim_aliases, fact_dietary_flags)
  • Exact multi-word phrase spans (box-pinned, no cross-label bleed)
  • Roman-numeral E-code parsing (E452i, E340ii) + OCR lookalike repair (e47l -> E471)
  • Ambiguous-tie surfacing (e150o -> E150a / E150d caution alert)
  • Length-aware Levenshtein fuzzy matching (len >= 5)
   │
   ▼
Gradio Web UI — Span-Pinned Bounding Boxes & Color-Coded Risk Cards
  Red = High Risk (Pork/Haram) | Amber = Caution/Verify | Blue = Allergen | Purple = Note (MSG/PKU) | Green = Safe
```

---

## 2. Dataset

**Source:** Mendeley Food Packaging OCR Dataset (**10,920 images**, `80% / 10% / 10%` split)

| Subset | Train | Validation | Test | Format |
| :--- | :---: | :---: | :---: | :--- |
| **`det/`** (Detection) | 8,736 | 1,092 | 1,092 | Full packaging photos + 4-point text polygons converted to single-class YOLO boxes (`packaging_text`) |
| **`rec/`** (Recognition) | 8,736 | 1,092 | 1,092 | Cropped packaging word/code images + ground-truth text (`utf-8-sig` BOM-stripped) |

![Dataset Sample](images/dataset_sample.png)

*(Note: 4 duplicate labels were automatically removed by Ultralytics in the training split; maximum observed boxes per image reached 626, so `max_det` was set to `626`.)*

---

## 3. Training Configuration & Quantitative Results

All experiments ran on a **Google Colab Tesla T4 GPU** (`15,360 MiB` VRAM).

### Stage 1: `YOLOv8n` Text Localization
* **Model:** `yolov8n.pt` (129 layers, 3,011,043 parameters, 8.2 GFLOPs)
* **Hyperparameters:** 12 epochs, `imgsz=640`, `batch=32`, `AdamW(lr=0.002)`, AMP enabled, `max_det=626`

| Split | Images | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall | Box Loss (Train / Val) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Validation (Epoch 1) | 1,092 | 58.10% | 30.30% | 0.6930 | 0.5380 | 1.8790 / — |
| Validation (Epoch 12) | 1,092 | **75.15%** | — | **0.8272** | **0.6792** | 1.3876 / 1.3789 |
| **Held-Out Test (`best.pt`)** | **1,092** | **76.12%** | **45.07%** | **0.8231** | **0.6934** | — |

![YOLOv8n Box Loss](images/loss_curve.png)
![YOLOv8n Validation mAP@0.5](images/map_curve.png)

### Stage 2: `TrOCR` Vision Transformer Recognition
* **Model:** `microsoft/trocr-base-printed` (native `decoder_start_token_id=2`, mirrored onto `model.config` for `transformers` v5 forward-pass compatibility)
* **Hyperparameters:** 3 epochs, effective batch size `32` (`16 x 2` grad accum), `lr=4e-5`, `weight_decay=0.01`, `warmup_steps=100`, `fp16=True`, `max_length=32`
* **Train-Only Augmentations:** `ColorJitter` + `RandomApply(GaussianBlur(3), p=0.15)`

| Evaluation | n | Lowercase CER | Exact-Case CER | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Zero-Shot Baseline (Val pilot) | 200 | 25.08% | — | Initial random sample |
| Zero-Shot Baseline (Full Val) | 1,092 | 23.52% | 47.17% | Heavy ALL-CAPS vs. mixed-case mismatch |
| **Fine-Tuned (Full Val)** | **1,092** | **8.04%** | **8.40%** | **65.8% relative drop (lower) / 82.2% (exact)** |
| **Fine-Tuned (Held-Out Test)** | **1,092** | **10.69%** | **11.20%** | Generalizes strongly to unseen crops |

![TrOCR Training Curve](images/trocr_training_curve.png)

*Contextual literature note:* Prior work (Rosyadi et al., 2024) reported ~14% average CER using PaddleOCR PP-OCRv4 on varied packaging surfaces. Because datasets differ, this is cited strictly as context rather than a direct benchmark.

*Qualitative test examples:* `TrOCR`'s language decoder corrected a ground-truth typo (`'Suggestin'` -> `'Suggestion'`), while curved/low-contrast substitutions (`'SUITABLE'` -> `'SUNBLE'`) motivated Stage 3 fuzzy matching.

### Stage 3: Normalized SQLite Knowledge Base & Fuzzy Matcher Ablation
* **Schema (`additives.db` & `additives_db.json`):** 71 canonical entities (**56 E/INS codes**, **5 pork/haram risks**, **10 major allergens**) normalized across `dim_additives`, `dim_aliases`, and `fact_dietary_flags`.
* **Unit Benchmark (4 synthetic OCR-corrupted packaging cases, 16 expected items):**

| Matcher Version | TP | FP | FN | Precision | Recall | F1 | Key Change |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Exact Only | 12 | 0 | 4 | **1.000** | 0.750 | 0.857 | Misses OCR noise (`e47l`, `e150o`, `Gelatn`, `Peanots`) |
| Exact + Fuzzy v1 | 15 | 2 | 1 | 0.882 | **0.938** | 0.909 | `heat -> wheat` FP; `e150o -> E150a` silently hid `E150d` sulfites |
| Exact + Fuzzy v2 | 15 | 0 | 1* | **1.000** | **0.938** | **0.968** | Added `len >= 5` guard, lookalike digit repair (`e47l -> E471`), ambiguity-tie alerts |
| **Exact + Fuzzy v2.1** | **15** | **0** | **1\*** | **1.000** | **0.938** | **0.968** | Roman-numeral E-codes, plurals, `MSG`/`PKU` split, span-pinned box highlights |

*\*Excludes 1 intentionally surfaced `E150a / E150d` ambiguity caution alert (`POSSIBLE: SULFITES`) requiring manual label verification rather than silently selecting `E150a`.*

---

## 4. Real-World Qualitative Evaluation (Philippine Grocery Packaging)

Tested zero-shot (no fine-tuning on local photos) on **5 phone-captured Philippine grocery packages** via the live Gradio app. Across the 4 products carrying explicit **Allergen Information / Advice** declarations, declared allergen recall improved from **15/30 (50.0%)** in `v2` to **28/30 (93.3%)** in `v2.1`:

| Product Photo | Allergen Panel Recall (`v2` -> `v2.1`) | Highlights |
| :--- | :---: | :--- |
| Canned tuna (Century Pacific, `HALAL IDCP`) | `6/11` -> **`11/11`** | Caught `Fish`, `Soy`, `Milk`, `Wheat`, `Gluten`, `Shrimp`, `Sulphites`, `Peanut`, `Egg`, `Sesame`, `Molluscs`, plus `Tuna`; fixed `Protein 4g` bleed and moved `MSG` to purple `NOTE` |
| Instant noodle pouch (foil wrapper) | `3/8` -> **`8/8`** | Caught all 8 declared allergens + `INOSINATE`; stopped phrase bleed onto `DISODIUM 5'-RIBONUCLEOTIDES` |
| Oyster sauce pouch (Monde Nissin) | `3/5` -> **`5/5`** | Caught `OYSTERS`, `CONTAINS SOY`, `SHRIMP`, `INOSINATE`; moved `MONOSODIUM GLUTAMATE` to purple `NOTE` |
| Energen cereal sachet (Mayora, `HALAL INDONESIA`) | `3/6` -> **`4/6`** | Caught `Caseinate`, `E322`, `Soya`; missed `Oats` and standalone `Malt` (not in seed DB) |
| Kopiko 3-in-1 coffee close-up | *(No separate panel)* | Clean box IDs `1–77`; caught `caseinate`, `Malt extract`, `E471`, `E472e`, `E473`; kept `E340ii` & `E551` green |

| Clean Test Sample (`det/test`) | Canned Tuna (`v2.1`) | Instant Noodles (`v2.1`) | Kopiko 3-in-1 (`v2.1`) |
| :---: | :---: | :---: | :---: |
| ![Pipeline Sample](images/pipeline_demo_sample.png) | ![Tuna](images/Tuna_v2.webp) | ![Noodles](images/Noodles_v2.webp) | ![Kopiko](images/Kopiko_v2.webp) |

---

## 5. Error Analysis & Known Limitations

1. **Short-root fuzzy false positive (`creamer` -> `cream`):** On both Energen and Kopiko, the 7-character word `creamer` inside *"Non-Dairy Creamer"* fuzzy-matched `cream` (5 chars, normalized Levenshtein distance `2/7 = 0.286 <= 0.30`), raising a blue dairy box on the word `creamer` itself. Tightening `max_len_diff` to `1` or adding a stopword exclusion for `"creamer"` resolves this in a future revision.
2. **Residual E-code character misread (`E452i` on Kopiko):** Although `v2.1` resolves exact `"(E452i),"` cleanly as `SAFE`, box 43 on the glossy Kopiko crop remained amber due to an upstream OCR digit substitution triggering a cautious fuzzy match.
3. **Out-of-section text bleed:** Because `YOLOv8n` detects all packaging text (without an `ingredients_block` segmenter), recipe instructions (`eggs`), nutrition footnotes (`fish`), and parenthetical meat clarifications (`ANIMAL FAT (CHICKEN)`) can trigger flags alongside the ingredients panel.
4. **Foil glare & catalog scope:** Severe specular glare (`E481` / `Sodium Stearoyl Lactylate` on Energen) and uncataloged allergens (`Oats`, standalone `Malt`) remain outside current coverage.

*Dietary disclaimer: This tool is an academic decision-support prototype and does not replace official Halal certification or allergen warnings printed by manufacturers.*

---

## 6. Reproducing & Running the Gradio Demo

1. Open the repository `.ipynb` notebook in **Google Colab** (`Runtime > Change runtime type > T4 GPU`).
2. Upload the Mendeley **Food Packaging OCR Dataset** `.zip` to Google Drive and mount Drive in Cell 1.
3. Run the cells sequentially:
   * **Data ETL & `YOLOv8n` baseline** (12 epochs -> saves `best.pt` and plots to Drive)
   * **`TrOCR` fine-tuning** (3 epochs, `fp16` -> saves `models/trocr_finetuned` and CER curve)
   * **SQLite knowledge base build (`additives.db`) + `v2.1` migration**
   * **Gradio Demo Cell (`v2.1`)** -> launches an interactive web interface (`share=True`) where you can upload photos, tune YOLO confidence, toggle fuzzy matching, and inspect span-pinned bounding boxes and risk tables.

*(Saved model weights and SQLite DB artifacts are stored persistently on Google Drive under `CSC173_Project/` due to GitHub file size limits.)*

---

## 7. Demo Video

* **Link:** `[Insert 5-minute demo video URL here before submitting]`

---

## 8. Repository Structure

```text
final-project/
├── proposal.md
├── progress.md
├── README.md
├── additives_db.json
├── *.ipynb
└── images/
    ├── dataset_sample.png
    ├── loss_curve.png
    ├── map_curve.png
    ├── trocr_training_curve.png
    ├── pipeline_demo_sample.png
    ├── Tuna_v2.jpg
    ├── Noodles_v2.jpg
    ├── Soy_saucev2.jpg
    ├── Energen_v2.jpg
    └── Kopiko_v2.webp
```

---

## 9. References

* Li, M. et al. (2023). *TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models.* AAAI.
* Jocher, G. et al. *Ultralytics YOLOv8.*
* Rosyadi, A. et al. (2024). *PaddleOCR PP-OCRv4 packaging evaluation* (contextual CER reference).
* Adamuthe, A. et al. (2026). *Normalized Levenshtein matching for food additive/allergen OCR decoding.*
* *Food Packaging OCR Dataset.* Mendeley Data (10,920 images).