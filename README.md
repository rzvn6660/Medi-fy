# Medi-Fy – Medicine Information Chatbot

## Overview

Medi-Fy is an experimental AI-based prototype that reads text from photographed medicine packaging to look up publicly available drug details. The system uses Optical Character Recognition (OCR), computer vision preprocessing (OpenCV, PIL), and deterministic text normalization (Python Regex, FuzzyWuzzy) to extract drug names from packaging photos and retrieve informational data—such as composition, common usage guidelines, and listed side effects—from the public OpenFDA API or a local fallback CSV dataset.

The objective of this project is to explore making printed medicine packaging information more accessible, particularly for elderly individuals or visually impaired users who may struggle to read small typography on blister packs or bottles. The system provides an interactive web interface built with Gradio.

This project was developed as an exploratory project as part of an undergraduate Bachelor of Technology curriculum in Artificial Intelligence and Data Science.

---

> [!CAUTION]
> ### Clinical & Health Disclaimer
> * **Not Medical Advice**: Information retrieved and displayed by Medi-Fy is sourced from public drug databases (OpenFDA) and local reference tables for general informational purposes only. It does **not** constitute medical advice, clinical diagnosis, or prescriptive guidance.
> * **OCR & Matching Risk**: Optical Character Recognition and fuzzy text matching are inherently probabilistic and can misread characters, confuse dosages (e.g. 5 mg vs. 50 mg), or identify a medication incorrectly due to blur, curvature, glare, or label design variations.
> * **Professional Verification Required**: Users must always verify medicine details, prescribed dosages, and usage instructions directly with the physical packaging, a licensed pharmacist, or a qualified healthcare professional. Never change, take, or stop medication based solely on this application.

---

## Features

* Image upload interface for photographed medicine packaging
* Preprocessing with OpenCV (grayscale, CLAHE contrast enhancement, adaptive thresholding) and PIL
* Optical character extraction using Pytesseract OCR
* Deterministic text cleaning with Python Regex (`re`) and FuzzyWuzzy approximate string matching
* Retrieval of publicly listed drug details (active ingredients, usage guidelines, known side effects)
* Primary integration with the OpenFDA API (`requests`)
* Offline local CSV dataset fallback (`csv.DictReader`) when API queries fail or connectivity is unavailable
* Interactive browser interface built with Gradio

---

## System Workflow

1. **Image Upload**: User uploads an image of a medicine package or bottle label.
2. **Preprocessing**: OpenCV and PIL enhance image contrast and isolate text areas using grayscale conversion, CLAHE contrast boosting, and Gaussian adaptive thresholding.
3. **OCR Extraction**: Pytesseract OCR extracts raw character sequences from the processed image.
4. **Text Normalization**: Python Regex (`re`) strips packaging artifacts and noise; FuzzyWuzzy approximate matching maps brand names (e.g., *Dolo*) to generic clinical formulations (e.g., *Paracetamol / Acetaminophen*).
5. **Data Retrieval**: The application queries the public OpenFDA API for listed clinical details, automatically falling back to a local CSV dataset if the external service is unreachable.
6. **Information Display**: Extracted composition, general usage, and listed precautions are presented in the Gradio web interface.

---

## Technologies Used

| Technology | Role in Project |
| --- | --- |
| Python | Core programming language |
| OpenCV (`cv2`) | Image preprocessing (grayscale, CLAHE, adaptive thresholding) |
| PIL (Pillow) | Image loading, formatting, and array handling |
| Pytesseract | Optical Character Recognition engine wrapper (Tesseract OCR) |
| Python Regex (`re`) | Rule-based noise stripping and token filtering |
| FuzzyWuzzy | Approximate string distance matching for generic drug names |
| OpenFDA API | Public REST API for drug label information retrieval |
| CSV (`csv.DictReader`) | Local offline dataset fallback parsed with standard library |
| Gradio | Web UI for uploading images and rendering responses |
| Jupyter Notebook | Development, testing, and execution environment |

---

## System Architecture

![Medi-Fy Architecture Diagram](architecture.png)

The prototype operates across three primary stages:
1. **User Interface Layer**: Gradio interface allowing users to upload medicine packaging images.
2. **Processing Layer**: Optical preprocessing via OpenCV/PIL, character extraction with Pytesseract OCR, and rule-based normalization using Regex and FuzzyWuzzy.
3. **Data Retrieval Layer**: Informational queries to the OpenFDA database with local CSV fallback.

---

## Installation & Setup

### 1. Prerequisites

Ensure **Python 3.10+** and **Jupyter Notebook** are installed on your system.

### 2. Clone the Repository

```bash
git clone https://github.com/rzvn6660/Medi-fy.git
cd Medi-fy
```

### 3. Install Python Dependencies

```bash
pip install notebook
pip install pytesseract
pip install opencv-python
pip install pillow
pip install gradio
pip install requests
pip install fuzzywuzzy
pip install python-Levenshtein
```

*(Note: In headless Linux or container environments, use `pip install opencv-python-headless` instead of `opencv-python`.)*

### 4. Install Tesseract OCR Engine

Pytesseract requires the underlying Tesseract OCR engine:
* **Windows**: Download and install from [UB-Mannheim/tesseract](https://github.com/UB-Mannheim/tesseract/wiki). Then verify or configure the path in Python if needed:
  ```python
  pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
  ```
* **Ubuntu / Debian**:
  ```bash
  sudo apt-get update && sudo apt-get install -y tesseract-ocr
  ```
* **macOS (Homebrew)**:
  ```bash
  brew install tesseract
  ```

---

## Running the Project

Launch the Jupyter Notebook environment:

```bash
jupyter notebook Medi_fy.ipynb
```

Execute the notebook cells sequentially to initialize the pipeline and launch the Gradio interface. A local URL (e.g., `http://127.0.0.1:7860`) will appear in the output to access the web application.

---

## Project Structure

```plaintext
Medi-fy/
│
├── Medi_fy.ipynb         # Interactive Jupyter Notebook pipeline
├── architecture.png      # System architecture diagram
└── README.md             # Project documentation
```

---

## Potential Advantages (Exploratory Prototype)

* **Assists with Small Print**: Aims to help users inspect difficult-to-read typography on packaging (dependent on image sharpness, lighting, and OCR accuracy).
* **Automated Name Resolution**: Uses fuzzy matching to connect common commercial brand names to active pharmaceutical ingredients.
* **Offline Resilience**: Local CSV fallback provides basic drug details even when internet access or external APIs are down.
* **Accessible Interface**: Minimal Gradio interface focused on single-image upload and straightforward text output.

---

## Technical Limitations

* **Image Quality Dependency**: OCR accuracy drops substantially on blurry photos, extreme angles, poor lighting, or textured packaging backgrounds.
* **Curved Blister Packs & Reflections**: Cylindrical pill bottles and reflective metallic foil blister packs frequently distort text and cause character misrecognitions.
* **Packaging Diversity**: Font styles, regulatory symbols, and manufacturer layout variations can confuse simple bounding and filtering logic.
* **No Prescriptive Verification**: The system cannot confirm whether a prescribed medicine is appropriate for any individual patient or condition.

---

## Potential Use Cases (Conceptual / Exploratory)

The following represent theoretical scenarios where automated packaging OCR could conceptually be explored. They are **not** implemented integrations in this repository:

* **Personal Health Logging**: Potential integration with digital medicine logs to help catalog photographed home medicine boxes.
* **Pharmacy Assistance Tools**: Conceptual helper tool for double-checking stock text against reference catalogs under human supervision.
* **Educational & Research Demonstrations**: Teaching prototype demonstrating optical preprocessing, OCR pipelines, and REST API integration in Python.

---

## Future Scope

* Evaluating lightweight multimodal vision-language models for robust reading on curved or reflective blister packs.
* Adding audio output (Text-to-Speech) for visually impaired users.
* Direct mobile camera frame streaming.

---
