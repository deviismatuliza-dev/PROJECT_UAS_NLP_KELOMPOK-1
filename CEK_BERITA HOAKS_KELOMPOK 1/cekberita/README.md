# Cek Berita — Klasifikasi Berita Asli dan Hoaks

Aplikasi web untuk mengklasifikasikan teks berita berbahasa Indonesia menjadi **Berita Asli** atau **Berita Hoaks**, lengkap dengan probabilitas hasil klasifikasinya.

Aplikasi yang sudah diterbitkan dapat diakses melalui https://cekberita.vercel.app

## Fitur

- Memasukkan teks berita secara langsung pada kotak teks.
- Mengunggah berkas berisi teks berita berformat `.txt`, `.md`, `.docx`, atau `.pdf` (maksimal 10 MB), termasuk dengan cara seret dan letakkan.
- Isi berkas yang diunggah tampil pada kotak teks sehingga dapat diperiksa dan disunting sebelum dianalisis.
- Hasil klasifikasi ditampilkan beserta probabilitas kategori Berita Asli dan Berita Hoaks.
- Menampilkan kata dan frasa yang paling memengaruhi hasil klasifikasi.
- Seluruh proses klasifikasi berjalan di peramban pengguna.

## Cara Menjalankan

Berkas `index.html` bersifat mandiri. Cukup buka berkas tersebut dengan peramban seperti Google Chrome atau Microsoft Edge, tanpa perlu memasang program tambahan.

Catatan: membaca berkas `.docx` dan `.pdf` memerlukan koneksi internet karena pustaka pembacanya dimuat dari CDN. Memasukkan teks secara langsung serta membaca berkas `.txt` dan `.md` dapat dilakukan tanpa internet.

## Cara Menerbitkan dengan GitHub Pages

1. Buat repositori baru di GitHub, misalnya dengan nama `cekberita`.
2. Unggah berkas `index.html` dan `README.md` ke repositori tersebut.
3. Buka menu **Settings** pada repositori, lalu pilih **Pages**.
4. Pada bagian **Build and deployment**, pilih sumber **Deploy from a branch**, cabang `main`, dan folder `/ (root)`, kemudian simpan.
5. Setelah beberapa saat, aplikasi dapat diakses melalui alamat `https://<nama-pengguna>.github.io/cekberita/`.

## Struktur Berkas

```text
cekberita/
├── index.html   # Seluruh aplikasi web (tampilan, gaya, dan logika klasifikasi)
└── README.md    # Keterangan proyek
```

## Catatan

Hasil klasifikasi bersifat perkiraan. Periksa kembali sumber berita dan bandingkan dengan media tepercaya sebelum menyebarkannya. Gunakan isi berita yang lengkap, bukan hanya judulnya, agar hasil klasifikasi lebih dapat dipercaya.
