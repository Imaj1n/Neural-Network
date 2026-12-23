# Neural-Network

Buku catatan **Neural Networks, Backpropagation, PINNs, RNN, GRU, dan GNN (GCN)** berbasis **Quarto HTML**, lengkap dengan penurunan rumus runut, implementasi Python (NumPy & PyTorch), serta slide presentasi Quarto Reveal.js (*Dari 1 Layer NN Menuju GNN*).

[Link Web](https://imaj1n.github.io/Neural-Network/)

```text
.
├── 01-konsep-nn.qmd
├── 01b-backprop-kalkulus-matriks.qmd
├── 02-pinns-dasar.qmd
├── 03-collocation-dan-tantangan.qmd
├── 04-rnn.qmd
├── 05-gru.qmd
├── 06-gnn.qmd
├── 07-slide-nn-ke-gnn.qmd
├── _book/                  # Output hasil render HTML Quarto Book
├── _freeze/                # Cache eksekusi kode & grafik Python
├── images/
│   └── gnn/
│       ├── gnn-laplacian.jpg
│       ├── gnn-mlp-to-gcn.jpg
│       ├── gnn-normalization.jpg
│       └── gnn-oversmoothing.jpg
├── index.qmd               # Halaman utama buku
├── main.py
├── pyproject.toml
├── _quarto.yml             # Konfigurasi struktur buku Quarto
├── README.md
├── slides-nn-ke-gnn.qmd    # Sumber slide presentasi Reveal.js
├── slides-style.css
├── styles.css
└── uv.lock
```


## Cara Render Lokal

```bash
source .venv/bin/activate
quarto render slides-nn-ke-gnn.qmd --to revealjs
quarto render
quarto preview
```

## Cara Update & Push ke GitHub

- **Jika hanya mengubah teks / rumus / CSS:**
  ```bash
  git add .
  git commit -m "pesan perubahan"
  git push
  ```
- **Jika mengubah kode Python di file `.qmd`:** render dulu secara lokal agar `_freeze/` terbarui, lalu commit & push:
  ```bash
  source .venv/bin/activate
  quarto render
  git add .
  git commit -m "update kode dan output"
  git push
  ```

GitHub Actions akan otomatis membangun slide Reveal.js + buku Quarto dan mempublikasikannya ke GitHub Pages.
