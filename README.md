# phishing-url-detection-distilbert

Phishing URL detection using DistilBERT, compared with Logistic Regression and Linear SVM. | Deteksi URL phishing menggunakan DistilBERT dibandingkan dengan Logistic Regression dan Linear SVM.

🇬🇧 [English](#english) | 🇮🇩 [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Overview
This repository contains the experiment notebooks for my undergraduate thesis. The main model is **DistilBERT** (`distilbert-base-uncased`), fine-tuned to classify raw URLs as *legitimate* or *phishing*. It is benchmarked against two traditional machine learning baselines, **Logistic Regression** and **Linear SVM**, both trained on character n-gram TF-IDF features.

### Repository contents
| File | Description |
|---|---|
| `DistilBERT_PhishingURL_.ipynb` | Exploratory data analysis, DistilBERT training, evaluation, and inference demo |
| `Komparasi_URL_DistilBERT_LogReg_LinearSVM.ipynb` | Comparison of DistilBERT vs Logistic Regression vs Linear SVM (metrics, confusion matrices, inference time) |

### Dataset
- File: `dataset_B_05_2020.csv` (not included in this repo)
- 11,430 URLs, perfectly balanced (5,715 legitimate / 5,715 phishing)
- Columns used by the models: `url` and `status`
- Split (stratified, seed 42): 8,000 train / 1,715 validation / 1,715 test

> TODO: add the dataset source link and citation here.

### Methods
| Model | Input | Details |
|---|---|---|
| **DistilBERT** | Raw URL (tokenized) | `distilbert-base-uncased`, max length 64, batch size 16, up to 15 epochs, learning rate 2e-5, AdamW, partial fine-tuning (~11.5% of parameters trainable). Best checkpoint selected by validation macro F1 (epoch 13). |
| **Logistic Regression** | Raw URL | TF-IDF, character 3–5 grams, up to 200,000 features |
| **Linear SVM** | Raw URL | TF-IDF, character 3–5 grams, up to 200,000 features |

The regularization parameter `C` of the baselines is selected by validation macro F1. No tuning is done on the test set.

### Results (test set, 1,715 URLs)
| Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) | MCC | AUC-ROC |
|---|---|---|---|---|---|---|
| Linear SVM | 0.9464 | 0.9468 | 0.9463 | 0.9463 | 0.8931 | 0.9862 |
| Logistic Regression | 0.9487 | 0.9489 | 0.9487 | 0.9487 | 0.8976 | 0.9865 |
| **DistilBERT** | **0.9557** | **0.9557** | **0.9557** | **0.9557** | **0.9114** | **0.9878** |

Inference speed (median of 5 runs, batches of up to 16 URLs):

| Model | Device | ms / URL | URLs / second |
|---|---|---|---|
| Linear SVM | CPU | 0.202 | 4,951 |
| Logistic Regression | CPU | 0.205 | 4,886 |
| DistilBERT | GPU (Tesla T4) | 1.707 | 586 |

**Takeaway:** DistilBERT achieves the best scores on every metric, but the margin over the baselines is small (about 1 percentage point of accuracy), while the baselines are roughly 8x faster at inference even on CPU.

### How to run
1. Open the notebooks in [Google Colab](https://colab.research.google.com/) and select a **GPU runtime (T4)**.
2. Run `DistilBERT_PhisingURL_.ipynb` first. Upload the dataset CSV when prompted. The best model is saved to Google Drive.
3. Run `Komparasi_URL_DistilBERT_LogReg_LinearSVM.ipynb`. Set `FOLDER_A` in section 8 to the result folder created in step 2, then upload the same CSV in section 9.

Main libraries: `torch`, `transformers`, `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`.

### Notes and limitations
- Notebook paths point to a personal Google Drive folder (`/content/drive/MyDrive/SKRIPSI/...`). Change them to your own.
- The train and test sets share 335 hostnames (no identical URLs), so results may be optimistic compared with a split by domain.
- Results come from a single dataset and a single seed (42).

### Author
**MIZZUII**, thesis project.

---

## Bahasa Indonesia

### Gambaran Umum
Repositori ini berisi notebook eksperimen skripsi saya. Model utamanya adalah **DistilBERT** (`distilbert-base-uncased`) yang di-*fine-tune* untuk mengklasifikasikan URL mentah sebagai *legitimate* atau *phishing*. Hasilnya dibandingkan dengan dua model machine learning tradisional, yaitu **Regresi Logistik** dan **Linear SVM**, yang memakai fitur TF-IDF n-gram karakter.

### Isi Repositori
| File | Keterangan |
|---|---|
| `DistilBERT_PhishingURL_.ipynb` | Analisis data eksploratif, pelatihan DistilBERT, evaluasi, dan demo inferensi |
| `Komparasi_URL_DistilBERT_LogReg_LinearSVM.ipynb` | Perbandingan DistilBERT, Regresi Logistik, dan Linear SVM (metrik, confusion matrix, waktu inferensi) |

### Dataset
- File: `dataset_B_05_2020.csv` (tidak disertakan di repo ini)
- 11.430 URL, seimbang sempurna (5.715 legitimate / 5.715 phishing)
- Kolom yang dipakai model: `url` dan `status`
- Pembagian data (stratified, seed 42): 8.000 latih / 1.715 validasi / 1.715 uji

> TODO: tambahkan link sumber dan sitasi dataset di sini.

### Hasil (data uji, 1.715 URL)
Tabel hasil sama dengan bagian English di atas. Ringkasnya, DistilBERT unggul di semua metrik (akurasi 95,57%, F1 makro 0,9557, MCC 0,9114), diikuti Regresi Logistik (akurasi 94,87%) dan Linear SVM (akurasi 94,64%). Selisihnya kecil, sementara model tradisional sekitar 8 kali lebih cepat saat inferensi bahkan di CPU.

### Cara Menjalankan
1. Buka notebook di [Google Colab](https://colab.research.google.com/) dan pilih runtime **GPU (T4)**.
2. Jalankan `DistilBERT_PhisingURL_.ipynb` terlebih dahulu dan unggah CSV dataset saat diminta. Model terbaik tersimpan di Google Drive.
3. Jalankan `Komparasi_URL_DistilBERT_LogReg_LinearSVM.ipynb`. Ubah `FOLDER_A` di bagian 8 ke folder hasil dari langkah 2, lalu unggah CSV yang sama di bagian 9.

### Catatan dan Keterbatasan
- Path di notebook mengarah ke folder Google Drive pribadi (`/content/drive/MyDrive/SKRIPSI/...`). Sesuaikan dengan milikmu.
- Data latih dan uji berbagi 335 hostname (tanpa URL yang identik), sehingga hasil bisa lebih optimistis dibanding pembagian berdasarkan domain.
- Hasil berasal dari satu dataset dan satu seed (42).

### Penulis
**MIZZUII**, proyek skripsi.
