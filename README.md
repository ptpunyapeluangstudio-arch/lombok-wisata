# Lombok Wisata

Website statis Lombok Wisata: paket wisata Lombok, sewa mobil lepas kunci, sewa mobil + driver, dan sewa motor.

- `index.html`: seluruh halaman (HTML, CSS, JS dalam satu file)
- `img/`: foto destinasi

## Deploy
Website tayang lewat GitHub Pages (branch `main`, folder root):
https://ptpunyapeluangstudio-arch.github.io/lombok-wisata/
Setiap push ke branch `main` otomatis memperbarui website. File `.nojekyll` membuat GitHub menayangkan file apa adanya.

`netlify.toml` masih disimpan bila nanti ingin kembali ke Netlify.

## Mengubah harga
Harga sewa ada di array `V` dan paket wisata di array `P` di dalam `index.html`.
Nomor WhatsApp ada di konstanta `WA`.
