# Lombok Wisata

Website statis Lombok Wisata: paket wisata Lombok, sewa mobil lepas kunci, sewa mobil + driver, dan sewa motor.

- `index.html`: seluruh halaman (HTML, CSS, JS dalam satu file)
- `img/`: foto destinasi

## Deploy
Netlify membaca `netlify.toml` dan memublikasikan folder ini apa adanya (tanpa build).
Setiap push ke branch `main` otomatis memperbarui website.

## Mengubah harga
Harga sewa ada di array `V` dan paket wisata di array `P` di dalam `index.html`.
Nomor WhatsApp ada di konstanta `WA`.
