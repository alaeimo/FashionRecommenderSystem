# 👗 Hybrid AI Fashion Recommendation System

**Deep Learning + Metadata + Hybrid Similarity Modeling**

<p align="center">  
A hybrid recommendation engine for fashion products, combining deep visual embeddings and semantic product metadata to deliver personalized AI-powered suggestions.  
</p>

---

## 🎯 Overview

This project presents a **Hybrid Visual Similarity-Based Recommender System** designed for fashion & apparel. It integrates:

* Deep CNN-based image embeddings
* Encoded metadata (category, gender, color, etc.)
* Dual similarity scoring
* Weighted hybrid fusion
* Top-K recommendation output

---

## 🧩 Problem Background

E-commerce fashion platforms contain:

* Thousands of visually similar items
* Multiple color/style variants
* Users with unique preferences

Non-personalized systems lead to:

* Lower engagement
* Higher return rate
* Customer dissatisfaction

---

## 🥅 Objective

Build an AI system that:

✔ Understands visual style
✔ Interprets product attributes
✔ Computes hybrid similarity
✔ Recommends relevant fashion items

---

## 📦 Dataset

**E-commerce Product Images dataset**

Contains:

* 2900+ product images
* Clothing + footwear
* Gender labels:

  * Boys / Girls
  * Men / Women
* Unique product IDs
* CSV metadata file (fashion.csv)

### CSV includes:

* Title
* Description
* Category
* Subcategory
* Color
* Gender
* Other attributes

---

## 📊 Dataset Analysis

Statistical plots:

### Product category distribution

![Distribution of Category](./Images/Distribution-of-Category.png)

### Product color distribution

![Distribution of Colour](./Images/Distribution-of-Colour.png)

### Gender distribution

![Distribution of Gender](./Images/Distribution-of-Gender.png)

### Product type distribution

![Distribution of ProductType](./Images/Distribution-of-ProductType.png)

### Subcategory distribution

![Distribution of SubCategory](./Images/Distribution-of-SubCategory.png)

### Usage distribution

![Distribution of Usage](./Images/Distribution-of-Usage.png)

---

## 🛠 Methodology

### 1. Data Preprocessing

* Load metadata
* Apply Label Encoding
* Resize all images to 224×224
* Normalize pixel range to 0–1

---

### 2. Deep Visual Feature Extraction

Model: **ResNet50 (pretrained)**

Process:

* Remove classifier layers
* Extract vector embeddings
* Represent shape, pattern, texture, color

Each image → one numerical vector

**CNN-based recommended examples**:
![CNN-Features-Recommended](./Images/CNN-Features-Recommended.png)

---

### 3. Metadata Feature Encoding

Converted:

* Gender
* Category
* Subcategory
* Color
* Usage type

**Metadata-only recommendations**:
![Metadata-Features-Recommended](./Images/Metadata-Features-Recommended.png)

---

### 4. Similarity Computation

**Visual Similarity:**
Cosine similarity between CNN feature vectors

**Metadata Similarity:**
Euclidean distance converted to similarity:

Similarity = 1 / (1 + distance)

---

### 5. Hybrid Similarity Fusion

Final similarity score:

Hybrid Similarity =
(w_cnn × Visual Similarity) +
(w_meta × Metadata Similarity)

Where:

* w_cnn = weight for visual features
* w_meta = weight for metadata features

**Hybrid recommendations**:
![Hybrid-Features-Recommended](./Images/Hybrid-Features-Recommended.png)

---

## 🧪 Weight Modes

| Mode          | w_cnn | w_meta | Behavior                          |
| ------------- | ----- | ------ | --------------------------------- |
| Visual Only   | 1.0   | 0.0    | Focuses on look, ignores meaning  |
| Metadata Only | 0.0   | 1.0    | Matches attributes, ignores style |
| Hybrid Best   | 0.6   | 0.4    | Balanced visual + semantic match  |

---

## 📈 Evaluation Setup

* 20% random test split
* Top-5 recommendation task

Metrics:

* Precision@K
* Recall@K
* MAP (Mean Average Precision)

---

### 📊 Results

| Mode                  | Precision@K | Recall@K | MAP   |
| --------------------- | ----------- | -------- | ----- |
| Metadata Only (w=0.0) | 0.697       | 0.242    | 0.720 |
| Hybrid (w=0.6)        | 0.698       | 0.242    | 0.723 |
| Visual Only (w=1.0)   | 0.177       | 0.049    | 0.127 |

**Hybrid wins.**

Because it:

* Understands visual style
* Respects product meaning

---

## 🚀 How to Run

No setup required.
Just open in **Google Colab**:

```
Open notebook → Run All
```

Includes:

* Preprocessing
* Feature extraction
* Similarity scoring
* Recommendations

---

## 📚 Academic Contribution

This system demonstrates:

* Hybrid recommendation engines
* Vision + metadata fusion
* Feature-level similarity modeling
* Deep learning in real e-commerce context
* Multimodal AI architecture

Useful for:

* Research papers
* Theses & dissertations
* PhD applications
* AI-driven retail systems

---

## 📜 License

Released under the **MIT License**
Free to use, fork, and modify.

---

## 👤 Author

**Mohammad Alaei**
AI Researcher & Computer Engineer

🔗 [https://alaeimo.ir](https://alaeimo.ir)

---
