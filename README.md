# OCRATION — Intelligent Text Extraction & Arrangement Engine

> A lightweight, highly efficient Python tool for optical character recognition, textual entity extraction, and intelligent spatial arrangement.

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![OCR](https://img.shields.io/badge/OCR-Tesseract-blueviolet.svg)](https://github.com/tesseract-ocr/tesseract)

---

## 📖 What It Does

**OCRATION** is a focused optical character recognition and document layout parsing utility. It extracts raw textual data from document images, analyzes word positions and bounding coordinates, and reconstructs structured text flows — arranging the extracted content correctly based on user-defined ordering preferences.

The program intelligently detects speech segments, labels, and document blocks, then reorders and formats them into clean, logically arranged output that matches the desired document structure.

---

## ✨ Features

- High-precision OCR across multiple languages using Tesseract
- Automated image preprocessing (denoising, binarization, skew correction)
- Intelligent speech extraction and spatial text arrangement
- Structural text flow reconstruction and tabular coordinate parsing
- Clean text export to Plain Text and JSON formats
- Lightweight footprint with zero heavyweight framework overhead

---

## 🚀 Installation

```bash
git clone https://github.com/Yuossef-Ashraf/OCRATION.git
cd OCRATION
pip install -r requirements.txt
```

---

## 💻 Usage

1. Place your target document image inside the working directory (e.g., `document.png`).
2. Run the extraction script:
   ```bash
   python main.py --image document.png --output results/
   ```
3. The program extracts the text, arranges it based on your ordering preferences, and saves the structured output to the `results/` folder.

---

## 👤 Author & License

- **Author**: Yuossef Ashraf — GitHub: [@Yuossef-Ashraf](https://github.com/Yuossef-Ashraf)
- **License**: MIT — see [LICENSE](LICENSE)
