# Neural-Network

Buku catatan **Neural Networks, Backpropagation, PINNs, RNN, GRU, dan GNN (GCN)** berbasis **Quarto HTML**, lengkap dengan penurunan rumus runut, implementasi Python (NumPy & PyTorch), serta slide presentasi Quarto Reveal.js (*Dari 1 Layer NN Menuju GNN*).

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
