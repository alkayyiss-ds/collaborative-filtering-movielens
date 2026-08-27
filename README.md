# 🎬 Collaborative Filtering — Movie Recommendation System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![MovieLens](https://img.shields.io/badge/Dataset-MovieLens%20Latest-FF6B35?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Movie recommendation engine using Collaborative Filtering on the MovieLens dataset**

</div>

---

## 📌 Overview

Sistem rekomendasi film menggunakan teknik **Collaborative Filtering** pada dataset **MovieLens** (86K+ films, 33M+ ratings). Implementasi mencakup:

- **User-based Collaborative Filtering** — rekomendasi berdasarkan kemiripan antar pengguna
- **Item-based Collaborative Filtering** — rekomendasi berdasarkan kemiripan antar film
- **Matrix Factorization** — SVD / ALS

## 📊 Dataset

> ⚠️ Dataset **tidak disertakan** di repo karena ukurannya >500MB.
> Lihat [`dataset_info.md`](dataset_info.md) untuk cara download.

| Dataset | Size | Rows |
|---------|------|------|
| MovieLens Latest Full | ~700 MB total | 33M ratings |
| genome-scores.csv | 521 MB | 27M tag-movie relevance scores |
| tags.csv | 85 MB | User-generated tags |
| links.csv | 1.9 MB | Movie ID mappings |

```bash
# Download dataset
wget https://files.grouplens.org/datasets/movielens/ml-latest.zip
unzip ml-latest.zip
```

## 📂 Project Structure

```
collaborative-filtering-movielens/
├── Collaborative filtering.ipynb   # Main notebook - CF implementation
├── dataset_info.md                 # Dataset documentation & download guide
├── README.md
└── .gitignore
```

## 🔬 Metodologi

### 1. User-Based CF
```python
from sklearn.metrics.pairwise import cosine_similarity

# Hitung similarity antar user
user_similarity = cosine_similarity(user_item_matrix)

# Prediksi rating
predicted_rating = weighted_avg(ratings, user_similarity)
```

### 2. Item-Based CF
```python
# Hitung similarity antar item
item_similarity = cosine_similarity(user_item_matrix.T)

# Rekomendasikan N item terdekat
top_n = np.argsort(item_similarity[movie_id])[-N:]
```

### 3. Genome Tag Analysis
Menggunakan **tag relevance scores** dari MovieLens Genome dataset untuk memperkaya fitur film dengan representasi semantik berbasis tag.

## 🚀 Cara Menjalankan

```bash
git clone https://github.com/alkayyiss-ds/collaborative-filtering-movielens.git
cd collaborative-filtering-movielens

# Download dataset (lihat dataset_info.md)
# ...

pip install pandas numpy scikit-learn jupyter matplotlib

jupyter notebook "Collaborative filtering.ipynb"
```

## 📈 Evaluasi

| Metric | Value |
|--------|-------|
| RMSE | - |
| MAE | - |
| Precision@10 | - |

> Jalankan notebook untuk mendapatkan hasil evaluasi lengkap

## 📚 Referensi

- Harper, F.M. & Konstan, J.A. (2015). The MovieLens Datasets. *ACM TiiS*.
- Sarwar, B. et al. (2001). Item-based collaborative filtering recommendation algorithms. *WWW*.

---

<div align="center">
By <a href="https://github.com/alkayyiss-ds">alkayyiss-ds</a>
</div>
