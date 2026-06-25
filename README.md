# Indonesian Fake News Classification (IndoBERT + SHAP)

Proyek ini berisi eksperimen klasifikasi berita hoaks berbahasa Indonesia menggunakan **IndoBERT** dan interpretabilitas model dengan **SHAP**.  
Repository difokuskan untuk workflow riset/notebook: preprocessing, fine-tuning, evaluasi, dan analisis explainability.

---

## Tujuan Proyek

- Membangun model klasifikasi berita **hoax vs fakta** berbasis IndoBERT.
- Menjalankan evaluasi model (termasuk skenario cross-validation/cross-temporal sesuai notebook).
- Menyediakan interpretasi prediksi model menggunakan SHAP.
- Menyimpan eksperimen sebelumnya sebagai arsip agar workflow tetap rapi.

---

## Struktur Repository

```text
.
├── .gitignore
├── README.md
└── notebooks
    ├── main
    │   ├── indobert_shap_end_to_end.ipynb
    │   ├── indobert_shap_end_to_end_REVISED (1).ipynb
    │   ├── notebook_final_revisi.ipynb
    │   └── nb_run.log
    └── archive
        ├── baseline_fake_news.ipynb
        ├── baseline_gabungan.ipynb
        └── indobert_finetuning_pipeline.ipynb
```

Keterangan:
- `notebooks/main`: notebook utama/terbaru untuk workflow end-to-end.
- `notebooks/archive`: notebook baseline atau eksperimen lama.

---

## Kebutuhan Environment

Disarankan menggunakan Python **3.9+** dan virtual environment.

Contoh dependency umum yang biasanya dipakai notebook ini:
- `jupyter`
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `transformers`
- `datasets`
- `torch`
- `shap`

Jika belum ada `requirements.txt`, install manual sesuai import pada notebook.

---

## Cara Menjalankan

1. Clone repository:
   ```bash
   git clone https://github.com/rezzz59/indonesian-fake-news-classification.git
   cd indonesian-fake-news-classification
   ```

2. (Opsional tapi disarankan) Buat virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependency:
   ```bash
   pip install jupyter pandas numpy scikit-learn matplotlib seaborn transformers datasets torch shap
   ```

4. Jalankan Jupyter:
   ```bash
   jupyter notebook
   ```

5. Buka notebook utama:
   - `notebooks/main/indobert_shap_end_to_end.ipynb`
   - atau versi revisi di folder yang sama.
