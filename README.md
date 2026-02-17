# CarePulse AI: Advanced Wound Analysis for NPWT 

## 🩺 Overview
CarePulse AI is a multimodal clinical decision-support system designed for **Automated Wound Segmentation, Tissue Classification, and Area Estimation** to optimize **Negative Pressure Wound Therapy (NPWT)**. By integrating deep learning with Large Language Models (LLMs), the system provides objective clinical insights to reduce inter-observer variability and improve patient outcomes.

The system architecture combines:
* **Deep Learning Segmentation:** A **U-Net++ (Nested U-Net)** architecture with an **EfficientNet-B0** backbone.
* **Tissue Analytics:** HSV-based color space analysis for granulation, slough, and necrotic tissue profiling.
* **Scale-Aware Computation:** Reference-based calibration for $cm^2$ area estimation.
* **Clinical Advisory:** **RAG-powered** treatment suggestions using the **Gemini 1.5 API** over medical literature.

---

## 🚀 Key Features

### 1. Deep Learning Wound Segmentation
* **Architecture:** **U-Net++** with **EfficientNet-B0** encoder (~5.3M parameters).
* **Framework:** **PyTorch** with `segmentation_models_pytorch` (SMP).
* **Loss Strategy:** Hybrid **Focal-Dice Loss** to handle class imbalance and boundary precision.
* **Performance:** Achieved a **Mean Dice Score of 0.8147** and **Mean IoU of 0.7737**.



### 2. Tissue Composition Analysis
* **Methodology:** Pixel-wise analysis within the wound bed using **HSV color space** conversions.
* **Clinical Staging:** Automatically computes the percentage distribution of:
    * **Granulation:** Healthy red/pink healing tissue.
    * **Slough:** Yellow/white fibrin accumulation.
    * **Necrotic:** Black/brown non-viable tissue.

### 3. Metric Area Estimation
* **Calibration:** Utilizes a reference marker (e.g., blue calibration sticker) to establish a pixels-per-metric ratio.
* **Accuracy:** Robust area tracking in $cm^2$ for longitudinal healing progression.

### 4. NPWT Clinical Decision Support (LLM + RAG)
* **Engine:** **Gemini 1.5 API** integrated via **LangChain**.
* **Knowledge Base:** Retrieval-Augmented Generation (RAG) over 16+ clinical textbooks and peer-reviewed NPWT research.
* **Output:** Evidence-grounded pressure range suggestions, dressing change frequency, and risk warnings.



---

## 🛠️ System Requirements & Tools
* **Language/Framework:** Python 3.10+, **PyTorch**.
* **Augmentation:** `Albumentations` for clinical semantic consistency (flips, rotations, normalization).
* **Inference:** **FastAPI** backend with **Gradio** UI for real-time interaction.
* **Hardware:** Developed and trained on an **NVIDIA RTX 3050 GPU**.

---

## 📂 Data Access
* **Project Dataset:** [**Download from Google Drive**](https://drive.google.com/drive/folders/1XnBjjpECE9COVeTZaLZBFJyk89DGW7m3?usp=sharing)
    * *Includes: Pixel-wise annotated chronic wound images, corresponding binary masks, and metadata correspondence tables.*

---

## 🏥 Clinical Impact
* **Standardized Staging:** Eliminates subjectivity in manual wound measurements.
* **Efficiency:** Near-instantaneous analysis allows clinicians to focus on patient treatment rather than documentation.
* **Scalability:** Lightweight architecture ensures feasibility for deployment on mobile devices or edge-computing environments.

---

## 🔗 Online Demo (Hugging Face Spaces)
The demo supports real-time image upload, segmentation, and treatment suggestion generation.

🔗 **[https://huggingface.co/spaces/Arshadpk/wound-Analysis](https://huggingface.co/spaces/Arshadpk/wound-Analysis)**