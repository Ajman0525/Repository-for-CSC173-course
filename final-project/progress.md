# CSC173 Deep Computer Vision Project Progress Report
**Student:** [Ajman Mocsana], [2022-1014]  
**Date:** [December 13, 2026]  
**Repository:** [Ajman0525](https://github.com/Ajman0525/Repository-for-CSC173-course/tree/main/final-project)  


## 📊 Current Status
| Milestone | Status | Notes |
|-----------|--------|-------|
| Dataset Preparation | ✅ Completed | 10,920 packaging images converted and split (8,736 train / 1,092 val / 1,092 test) |
| Local Dataset Preparation | ✅ In Progress | [X] gather more ingredient photos from local products |
| Initial Training | 🔄 In Progress | `YOLOv8n` text localization at Epoch 9/12 on Tesla T4 GPU (`mAP@0.5` reached 72.0% at Epoch 8) |
| Baseline Evaluation | ⏳ Pending | Zero-shot `TrOCR` (`microsoft/trocr-base-printed`) validation CER evaluation queued immediately after `YOLOv8n` finishes |
| Model Fine-tuning | ⏳ Not Started | Planned next: fine-tune `TrOCR` on `rec/` crops + local Philippine coffee/snack packaging images |

## 1. Dataset Progress
- **Total images:** 10,920 (Mendeley Food Packaging OCR Dataset; 28,475 validation bounding-box instances across 1,092 validation images)
- **Train/Val/Test split:** 80% / 10% / 10% (`8,736` train / `1,092` validation / `1,092` test)
- **Classes implemented:** 1 detection class (`packaging_text` localized from 4-point polygon annotations in `det/`), paired with `rec/` cropped word/code text sequences for downstream E-number, pork/haram, and allergen flagging
- **Preprocessing applied:** Polygon-to-YOLO normalized bounding-box conversion (`UTF-8-SIG` BOM stripping, duplicate label filtering), `Resize(640)`, Albumentations (`Blur`, `MedianBlur`, `ToGray`, `CLAHE`), mosaic augmentation (closed at Epoch 3), and horizontal flip (`fliplr=0.5`)

**Sample data preview:**
![Dataset Sample](images/dataset_sample.png)

## 2. Training Progress

**Training Curves (so far)**
![Loss Curve](images/loss_curve.png)
![mAP Curve](images/map_curve.png)

**Current Metrics (`YOLOv8n` Region Detector — Epoch 8 Completed / Epoch 9 Train):**
| Metric | Train | Val |
|--------|-------|-----|
| Box Loss | 1.4590 *(Epoch 9)* | — *(computed at end of epoch)* |
| Class Loss | 0.7805 *(Epoch 9)* | — |
| mAP@0.5 | — | 72.00% *(Epoch 8)* |
| mAP@0.5:0.95 | — | 40.40% *(Epoch 8)* |
| Precision | — | 0.8110 *(Epoch 8)* |
| Recall | — | 0.6540 *(Epoch 8)* |

## 3. Challenges Encountered & Solutions
| Issue | Status | Resolution |
|-------|--------|------------|
| High object density per label (`max_det=300` cap warning) | ✅ Fixed | Ultralytics auto-adjusted `max_det=626` to match the maximum observed text instances per packaging image (up to 626 boxes) |
| Duplicate polygon annotations & UTF-8 BOM in `labels.txt` | ✅ Fixed | Parsed annotations with `utf-8-sig` encoding and stripped duplicate bounding boxes during dataset conversion |
| Training throughput across 8,736 full-resolution images | ✅ Mitigated | Extracted dataset to Colab local SSD (`/content/yolo_packaging_det`) with `AMP` enabled (`batch=32`, ~2m 15s/epoch on Tesla T4) |

## 4. Next Steps (Before Final Submission)
- [ ] Finish remaining `YOLOv8n` baseline epochs (Epochs 9–12) and export final `loss_curve.png` and `map_curve.png`
- [ ] Run zero-shot `TrOCR` (`microsoft/trocr-base-printed`) baseline CER benchmark on `rec/valid`
- [ ] Fine-tune `TrOCR` on `rec/train` plus locally captured Philippine 3-in-1 coffee sachets, canned goods, and snack wrappers
- [ ] Integrate normalized Levenshtein fuzzy matching with the E-number, pork/haram, and allergen knowledge base in a Gradio demo
- [ ] Record 5-minute demo video and finalize `README.md` with complete metrics