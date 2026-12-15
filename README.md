Lihat pada gambar kedua (`image_21f7d8.png`): di dalamnya masih tertulis format link Markdown `[https://github.com/...](https://github.com/...)` di dalam blok kode, sehingga saat diklik tergabung jadi URL ganda yang memicu **404**.

### Cara Memperbaiki Supaya Benar-Benar Hilang

Buka file `README.md`, lalu ganti bagian **1. Clone Repositori** menjadi teks polos tanpa format `[...](...)`:

```markdown
1. **Clone Repositori**

   ```bash
   git clone [https://github.com/mifjanparinduri03-cmd/simaservis-teknofix_KMB.git](https://github.com/mifjanparinduri03-cmd/simaservis-teknofix_KMB.git)
   cd simaservis-teknofix_KMB

```

```

*(Pastikan tidak ada tanda kurung siku `[` dan kurung biasa `(` yang membungkus URL tersebut).*

### Setelah Diubah
1. Simpan file `README.md` di VS Code.
2. Lakukan *commit* dan *push* ke *branch* `main` (atau edit langsung lewat ikon pensil di halaman `README.md` GitHub lalu klik **Commit changes**).
3. *Refresh* halaman `README.md` di GitHub, lalu klik tombol **Copy** di pojok kanan blok kode untuk menyalin perintahnya dengan aman[cite: 12].

```

---

## Tautan Penting
- **URL Aplikasi (Live Deployment):** `[Isi URL aplikasi yang sudah di-deploy]`
- **Video Demo (YouTube Unlisted, 5–8 menit):** `[Isi tautan video YouTube unlisted]`
- **File SQL Basis Data:** `db_simaservis.sql`

---

## Fitur Utama
1. **Autentikasi & Manajemen Pengguna:** Login/logout dengan pengaturan hak akses peran (`Admin`, `Teknisi`).
2. **Manajemen Pelanggan & Tiket Servis:** Pencatatan data pelanggan, pembuatan tiket servis dengan nomor unik (`TFX-YYYYMMDD-XXX`), serta penugasan teknisi.
3. **Alur Status Berurutan & Riwayat Status:** Pembaruan status terarah (`Diterima` → `Diagnosa` → `Menunggu persetujuan biaya` → `Dalam perbaikan` → `Selesai siap diambil` → `Diambil` / `Dibatalkan`) beserta catatan dan stempel waktu.
4. **Manajemen Suku Cadang & Pemakaian Part:** CRUD data suku cadang, peringatan stok minimum, pencatatan pemakaian *part* per tiket, dan pengurangan stok otomatis.
5. **Pembayaran & Cetak Nota:** Pencatatan pembayaran dengan metode **Tunai**, **Transfer Bank**, dan **QRIS**, perhitungan total biaya jasa + *part*, serta cetak nota.
6. **Cek Status Servis Publik (`?page=cek_status`):** Pelacakan status, tahapan proses, estimasi/total biaya, dan riwayat tiket oleh pelanggan menggunakan nomor tiket tanpa login.
7. **Dashboard & Laporan Ekspor (`?page=laporan`):** Ringkasan metrik operasional, filter laporan pendapatan per periode & metode bayar, rekap servis per teknisi, ekspor **Excel**, serta **Cetak / PDF**.
8. **REST API JSON:** Endpoint JSON untuk kebutuhan integrasi data tiket dan suku cadang.

---

## Cara Instalasi & Menjalankan di Lokal (XAMPP)

1. **Clone Repositori**
   ```bash
   git clone [https://github.com/](https://github.com/)[username-github]/[nama-repo-simaservis].git
   cd [nama-repo-simaservis]
