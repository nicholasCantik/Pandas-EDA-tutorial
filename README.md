# EDA Step by Step dengan Pandas, Matplotlib, dan Seaborn

Repositori ini dibuat sebagai dokumentasi tugas kuliah mengenai **Exploratory Data Analysis (EDA)** menggunakan Python.  
Library utama yang digunakan:
- **Pandas** untuk manipulasi data
- **Matplotlib (pyplot)** untuk visualisasi dasar
- **Seaborn** untuk visualisasi yang lebih informatif

---

##  Tujuan
1. Memahami konsep dasar **EDA** dalam data science.
2. Melatih penggunaan **pandas** untuk analisis dataset.
3. Membiasakan diri dengan visualisasi menggunakan **matplotlib** dan **seaborn**.
4. Menyusun hasil analisis dalam bentuk yang mudah dipahami.

---

##  Dataset
- Format: **CSV**
- Sumber: https://www.kaggle.com/datasets/ayeshaimran123/top-youtube-music-hits-2025
- Contoh: *YouTube Top 100.csv*  

---

##  Langkah-Langkah EDA
1. **Import library**: pandas, matplotlib.pyplot, seaborn  
2. **Load dataset** dengan `pd.read_csv()`  
3. **Informasi awal dataset**: `df.info()`, `df.describe()`  
4. **Cek missing values** → `df.isnull().sum()`  
5. **Cek duplikat & nilai unik**  
6. **Visualisasi distribusi data** (histogram, boxplot)  
7. **Heatmap korelasi** dengan seaborn  
8. **Simpulan/insight** dari hasil analisis  

---

##  Contoh Kode
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load data
df = pd.read_csv("youtube_top_100.csv")

# Info dasar
print(df.info())
print(df.describe())

# Heatmap korelasi
corr = df.corr(numeric_only=True)
sns.heatmap(corr, annot=True, cmap="coolwarm", fmt=".2f")
plt.title("Korelasi setiap kolom")
plt.show()
