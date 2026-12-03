# Warung Boci — Praktikum Pemrograman Web I Minggu 13

**Nama:** Nafisah Amalina  
**NIM:** 60225075  
**Kelas:** Pemrograman Web 1 C  
**Tautan repository:** <https://github.com/Navora127/praktikum_warung_boci.git>  
**Tautan hasil:** <https://navora127.github.io/praktikum_warung_boci/>

Website profil UMKM Warung Boci. Galeri menampilkan data produk dari
`data/produk.json` menggunakan Fetch API. Aplikasi juga memiliki form kontak
dengan validasi dan pilihan langganan buletin.

## Produk

| Produk | Harga |
|--------|------:|
| Boci Original | Rp20.000 |
| Boci Ceker | Rp23.000 |
| Boci Mozza | Rp25.000 |
| Boci Ayam Suwir | Rp22.000 |
| Boci Tulang Rangu | Rp22.000 |
| Boci Kemasan | Rp19.000 |

## Cara menjalankan

Jalankan server lokal dari folder proyek:

```bash
cd demo-lengkap
python -m http.server 8013
```

Lalu buka <http://localhost:8013>. Jika perintah `python` tidak tersedia,
coba `python3 -m http.server 8013`. Server diperlukan agar modul JavaScript
dan Fetch API dapat berjalan.

## Struktur proyek

```text
index.html
css/
  style.css
js/
  app.js
  api.js
  form.js
  galeri.js
  newsletter.js
  utils.js
data/
  produk.json
  produk-kosong.json
img/
screenshots/
```

## Fitur ES6 yang digunakan

| Fitur | Berkas : baris |
|-------|----------------|
| `const` | `app.js:4-6`, `galeri.js:5-7` |
| Arrow function | `form.js:8-11,20`, `app.js:8-10` |
| Template literal | `utils.js:7`, `galeri.js:26,31,62`, `api.js:6` |
| Destructuring | `utils.js:6`, `form.js:29` |
| Spread | `api.js:3`, `galeri.js:61` |
| Default parameter | `api.js:2`, `utils.js:10`, `galeri.js:50` |
| `async` / `await` | `api.js:2-3`, `galeri.js:50,56` |
| Modul `import` / `export` | `app.js:2`, `galeri.js:2-3`, `api.js:2` |
| Nullish coalescing `??` | `galeri.js:17` |

## Galeri dan penanganan Fetch

Saat halaman dibuka, `app.js` memuat `data/produk.json`. Galeri memiliki empat
state:

| State | Cara melihatnya | Hasil |
|-------|-----------------|-------|
| Loading | Muat ulang halaman atau klik **Muat ulang** | Menampilkan “Memuat produk…” |
| Success | Data produk berhasil diambil | Menampilkan enam kartu produk |
| Empty | Klik **Uji data kosong** | Menampilkan “Belum ada produk untuk ditampilkan.” |
| Error | Klik **Uji error 404** | Menampilkan pesan gagal memuat data |

`api.js` memeriksa `respons.ok` karena Fetch API tidak otomatis melempar error
untuk respons HTTP seperti 404. Galeri juga mengatur atribut `aria-busy`
selama proses pemuatan.

Klik gambar produk untuk menampilkan namanya. Form kontak memeriksa nama
(minimal 3 karakter), kategori, pesan (minimal 10 karakter), dan persetujuan
sebelum menampilkan hasil. Checkbox buletin menampilkan status langganan.

## Bukti pengujian

Screenshot pengujian tersimpan di folder `screenshots/`.

| Pengujian | Bukti |
|-----------|-------|
| Galeri berhasil memuat enam produk | [`succes.png`](screenshots/succes.png) |
| State loading | [`loading.png`](screenshots/loading.png) |
| Data kosong | [`empty.png`](screenshots/empty.png) |
| State error saat meminta data yang tidak tersedia | [`eror-404.png`](screenshots/eror-404.png) |
| Respons HTTP 404 pada tab Network | [`network-404.png`](screenshots/network-404.png) |
| Form dengan input tidak valid | [`form-invalid.png`](screenshots/form-invalid.png) |
| Form berhasil dikirim dan status buletin aktif | [`form-valid.png`](screenshots/form-valid.png) |

