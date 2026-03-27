# 🔢 Practical NumPy

> Hands-on NumPy practice — from fundamentals to high-performance array operations, built for real Data Science and AI/ML workflows.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📌 About This Repository

This notebook-based repository documents my structured **NumPy learning journey** — going beyond syntax to deeply understand how NumPy enables fast, efficient numerical computation in Python.

Focus areas:
- **Why NumPy is faster than plain Python** (memory layout, vectorization)
- **Real-world array operations** used in Data Science & AI pipelines
- **Broadcasting rules** — one of NumPy's most powerful (and confusing) features
- **Performance benchmarking** — comparing NumPy vs pure Python

---

## 📓 Notebook Contents

### `numpy_fundamentals.ipynb`

| Section | Topics Covered |
|---------|---------------|
| **01 — Array Basics** | ndarray creation, dtype, shape, reshape, axes |
| **02 — Indexing & Slicing** | Basic, fancy indexing, boolean masks |
| **03 — Array Operations** | Element-wise ops, aggregations, universal functions (ufuncs) |
| **04 — Broadcasting** | Rules, shapes, real-world use cases |
| **05 — Vectorization** | Replacing Python loops with NumPy vectorized ops |
| **06 — Performance Analysis** | `timeit` benchmarks: NumPy vs Python loops |
| **07 — Linear Algebra** | `np.dot`, `np.linalg`, matrix operations |
| **08 — Random & Simulation** | `np.random`, seeding, statistical distributions |

---

## ⚡ Performance Insight

```python
import numpy as np
import time

size = 1_000_000

# Python loop
python_list = list(range(size))
start = time.time()
result = [x * 2 for x in python_list]
print(f"Python loop: {time.time() - start:.4f}s")

# NumPy vectorized
numpy_array = np.arange(size)
start = time.time()
result = numpy_array * 2
print(f"NumPy vectorized: {time.time() - start:.4f}s")

# NumPy is typically 50–200x faster
```

> NumPy operates on contiguous memory blocks with C-level speed — this is the foundation of all serious ML/AI work.

---

## 🧠 Why This Matters for AI/ML

NumPy is the backbone of:

- **pandas** — DataFrames are built on NumPy arrays
- **scikit-learn** — All model inputs/outputs are NumPy arrays
- **TensorFlow / PyTorch** — Tensor operations mirror NumPy's API
- **OpenCV** — Images are stored as NumPy arrays

Mastering NumPy = understanding the foundation of the entire Python AI stack.

---

## 🗺️ Learning Path Context

This repo is **Part 1** of my Data Science foundation track:

```
NumPy (this repo) → pandas → Matplotlib/Seaborn → scikit-learn → Deep Learning
```

Aligned with my broader goal of becoming an **AI Engineer at a top Japanese tech company** by 2028.

---

## 🛠️ Tech Stack

- **Language:** Python 3.11
- **Libraries:** NumPy 1.26
- **Environment:** Jupyter Notebook

---

## 🚀 Getting Started

```bash
git clone https://github.com/Prashant-4527/Practical_Numpy.git
cd Practical_Numpy
pip install numpy jupyter
jupyter notebook numpy_fundamentals.ipynb
```

---

## 📬 Connect

- GitHub: [@Prashant-4527](https://github.com/Prashant-4527)
- Location: Jaipur, India 🇮🇳

---

*"NumPy is not just a library — it's how computers think about math." 数学を理解する第一歩！*
