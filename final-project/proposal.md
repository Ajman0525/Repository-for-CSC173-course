# CSC173 Deep Computer Vision Project Proposal
**Student:** Ajman Mocsana, 2022-1014
**Date:** December 5, 2026

## 1. Project Title 
**NutriHalal-ViT: Deep Vision Transformer-Based Food Packaging Ingredient Scanner for E-Number Decoding, Pork Detection, and Allergen Flagging**

## 2. Problem Statement
Packaged food and beverage labels—such as instant 3-in-1 coffee sachets, snacks, and canned goods—frequently obscure critical dietary information behind technical chemical jargon and coded additives (e.g., *"emulsifier (soy lecithin E322)"* or *"caramel color (E150d)"*). For consumers with severe food allergies or religious dietary restrictions prohibiting pork and porcine derivatives (such as Muslim consumers in Mindanao and across the Philippines), manually deciphering tiny, dense ingredient lists at the point of purchase is slow and error-prone. While conventional mobile scanners rely on static barcode lookups or basic off-the-shelf OCR (such as Tesseract), existing studies demonstrate that traditional OCR degrades significantly on curved cans, glossy sachets, and textured wrappers, where single-character misreads can miss high-risk additives. This project addresses these visual and semantic challenges by building an end-to-end Deep Computer Vision pipeline that automatically localizes ingredient panels and fine-tunes a Vision Transformer-based text recognition model to read distorted packaging and flag E-codes, pork-derived ingredients, and major allergens.

## 3. Objectives
- **Automated Region Localization:** Fine-tune an object detection model (**YOLOv8n**) to accurately detect and crop the `Ingredients` text block (and optional `Allergen Advisory` / `Halal` markers) from full packaging photographs, achieving $\text{mAP}@0.5 \ge 0.85$.
- **Vision Transformer Text Recognition:** Fine-tune a Vision-Language Transformer (**TrOCR**, combining a Vision Transformer image encoder with a Transformer text decoder) on real-world food packaging crops to handle curved, glossy, and low-contrast typography, achieving a Character Error Rate ($\text{CER}$) $\le 0.10$.
- **Dietary & Safety Flagging Pipeline:** Integrate normalized Levenshtein fuzzy post-processing with a structured additive knowledge base to decode E-numbers/INS codes into plain descriptions and flag **pork/haram-risk ingredients** (e.g., porcine gelatin, lard, E120, E471/E472) and **major allergens** (e.g., soy, milk/whey, wheat/gluten, nuts) with $\ge 0.90$ Recall.
- **End-to-End Training & Interactive Demo:** Implement a complete PyTorch training, validation, and perturbation-evaluation pipeline, deployed via an interactive **Gradio** web interface for real-time packaging inspection.

## 4. Dataset Plan
- **Source:** 
  1. **Public Dataset:** *Food Packaging OCR Dataset* (Mendeley Data / Kaggle packaging label subsets, ~1,000+ real-world product packaging images captured across varied lighting, angles, and surface materials with text detection and recognition splits).
  2. **Local Domain Augmentation Set:** ~150 locally captured and manually annotated photographs of commercial Philippine grocery items (instant coffee sachets, biscuits, noodles, and canned goods) featuring glossy, curved, and wrinkled packaging.
- **Classes:** 
  - *Object Detection Stage:* `ingredients_block`, `allergen_statement`, `halal_logo`
  - *Sequence Recognition & Post-Processing Stage:* Cropped text lines mapped to structured dietary flags (`Safe`, `E-Code Decoded`, `Allergen Alert`, `Pork / Haram Risk`).
- **Acquisition & Annotation:** Download public packaging images, capture local product photos under varied indoor/retail lighting, annotate bounding boxes and ground-truth ingredient transcriptions using **Roboflow** / **CVAT**, and split into 70% training, 15% validation, and 15% testing sets.

## 5. Technical Approach
- **Architecture Sketch:**
  $$\text{Input Packaging Image} \xrightarrow{\text{YOLOv8n}} \text{Cropped Ingredient ROI} \xrightarrow{\text{Line Segmentation}} \text{Fine-Tuned TrOCR (ViT Encoder + Decoder)} \xrightarrow{\text{Levenshtein Matching + Additive DB}} \text{Decoded E-Codes, Pork \& Allergen Flags}$$
- **Models:** 
  - **Region Detector:** `YOLOv8n` (pretrained on COCO, fine-tuned to isolate ingredient blocks and eliminate background packaging clutter).
  - **Vision Transformer Recognizer:** `microsoft/trocr-base-printed` (Vision Transformer patch-embedding encoder + Transformer decoder, fine-tuned on cropped packaging text lines).
  - **Post-Processing & Risk Engine:** Normalized Levenshtein edit-distance correction paired with a curated JSON/CSV database of INS/E-numbers, porcine derivatives, and FDA/Codex major allergens.
- **Framework:** PyTorch, Hugging Face `transformers`, Ultralytics YOLOv8, OpenCV, and Gradio.
- **Hardware:** Google Colab for model fine-tuning and evaluation.

## 6. Expected Challenges & Mitigations
- **Challenge 1 — Specular Glare, Curvature, and Wrinkled Sachets:** Glossy coffee wrappers and cylindrical cans distort character geometry and wash out text contrast.  
  - **Solution:** Apply targeted data augmentation during training (random perspective warps, synthetic glare/brightness shifts, Gaussian blur, and contrast jitter) alongside OpenCV contrast-limited adaptive histogram equalization (CLAHE) preprocessing.
- **Challenge 2 — Critical Single-Character OCR Errors on E-Codes:** Misreading a single digit (e.g., `E322` vs. `E471` or `E150d`) can alter allergen or halal risk classifications.  
  - **Solution:** Fine-tune TrOCR specifically on domain-specific chemical and additive vocabulary and apply normalized Levenshtein distance fuzzy matching against a verified E-number/ingredient dictionary prior to risk flagging.
- **Challenge 3 — Limited Annotated Packaging Data:** Public datasets underrepresent local Southeast Asian coffee and snack labels.  
  - **Solution:** Use transfer learning from pretrained ViT/TrOCR weights, supplement public data with 150 locally photographed products, and apply synthetic text-line rendering for rare E-codes and porcine derivative terms.

## 7. Key References
1. Bhatlawande, S., Shilaskar, S., & Surana, A. (2025). A smart scanner system for ingredient categorization and identification of nutritional composition in packaged food items. *Journal of Integrated Science and Technology*, 13(1), 1008.
2. Janokar, S., et al. (2025). Food Ingredient Analysis Integrating OCR and LLM for Enhanced Consumer Safety. *2025 5th International Conference on Soft Computing for Security Applications (ICSCSA)*, 594–599.
3. Rosyadi, A. W., Ma'shumah, S., Zaman, M. Q., & Fajar, M. R. (2024). Ingredients Identification Through Label Scanning Using PaddleOCR and ChatGPT for Information Retrieval. *Jurnal RESTI*, 8(6), 758–767.
4. Adamuthe, A. C., Kalmani, V. H., & Bagane, P. (2026). An intelligent framework for food label processing and ingredient recognition. *Discover Food*.
5. Li, M., et al. (2023). TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models. *Proceedings of the AAAI Conference on Artificial Intelligence*, 37(11), 13094–13102.