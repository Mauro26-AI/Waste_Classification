# Waste_Classification
AI Image classifier that distinguishes between Organic and Recyclable waste
# 🗑️ Waste Image Classification — Transfer Learning with VGG16

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.17-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-VGG16-D00000?style=flat-square&logo=keras&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)

**Binary image classifier — Organic vs Recyclable waste**  
*Transfer Learning · Feature Extraction · Fine-Tuning · VGG16*

</div>

---

## 📌 Overview

Automated waste sorting is a critical bottleneck in modern waste management. Manual classification is slow, expensive, and error-prone — leading to contamination of recyclable material streams.

This project implements a **binary image classifier** to automatically distinguish between **Organic (O)** and **Recyclable (R)** waste using **Transfer Learning** on a pre-trained VGG16 backbone (ImageNet weights).

Two strategies are compared:

| Strategy | Description |

| **Feature Extraction** | VGG16 fully frozen + custom head trained
| **Fine-Tuning** | VGG16 block5 unfrozen + custom head

---

## 📂 Project Structure

```
waste-classification/
├── .kaggle/                        ← Kaggle credentials (git-ignored)
│   └── kaggle.json
├── DATASET/                        ← Downloaded dataset (git-ignored)
│   ├── TRAIN/
│   │   ├── O/                      ← ~22 500 organic images
│   │   └── R/                      ← ~15 000 recyclable images
│   └── TEST/
│       ├── O/
│       └── R/
├── waste_classification.ipynb
├── model_feature_extraction.keras  ← Best checkpoint stage 1
├── model_fine_tuned.keras          ← Best checkpoint stage 2
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 📊 Dataset

| Property | Value |
|---|---|
| Source | [Waste Classification Data – Kaggle](https://www.kaggle.com/datasets/techsash/waste-classification-data) |
| Total images | ~37 500 |
| Classes | Organic (O), Recyclable (R) |
| Train split | 80% of TRAIN folder |
| Validation split | 20% of TRAIN folder |
| Image size (input) | 150 × 150 × 3 |

> **Class imbalance note:** The dataset contains ~22 500 organic vs ~15 000 recyclable images. `class_weight` is used during training to compensate.

---

## ⚙️ Setup

### 1. Clone the repository

```bash
git clone https://github.com/Mauro26-AI/waste-classification.git
cd waste-classification
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add Kaggle credentials

1. Go to **kaggle.com → Settings → API → Create New Token** — this downloads `kaggle.json`.
2. Place it in the `.kaggle/` folder inside the project root:

```
waste-classification/
└── .kaggle/
    └── kaggle.json
```

The notebook sets `KAGGLE_CONFIG_DIR` to this local folder automatically — no need to touch `~/.kaggle`.

### 5. Run the notebook

```bash
jupyter notebook waste_classification_transfer_learning.ipynb
```

The first cell will download and extract the dataset (~537 MB) automatically.

---

## 🚀 Possible Improvements

- [ ] Replace VGG16 with **EfficientNetB0** for better accuracy/speed trade-off
- [ ] Extend to **multi-class classification** (glass, metal, paper, cardboard...)
- [ ] Apply **test-time augmentation (TTA)** to improve prediction robustness
- [ ] Export to **TFLite** for edge deployment on embedded sorting systems
- [ ] Experiment with **focal loss** to further address class imbalance

---

## 👤 Author

**Mauro26-AI**  
[github.com/Mauro26-AI](https://github.com/Mauro26-AI)

---

## 📄 License

This project is licensed under the Apache 2.0 License.  
The dataset is provided by [techsash](https://www.kaggle.com/techsash) on Kaggle under its own terms.
