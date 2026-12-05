# Perhitungan Suara Pilkades — Kasomalang Kulon 2026

Aplikasi web perhitungan suara e-voting Pilkades Desa Kasomalang Kulon 2026.
Satu file HTML saja — tanpa build step, tanpa database, tanpa dependensi eksternal.
Data tersimpan otomatis di browser (localStorage), jadi aman kalau halaman di-refresh.

## Calon

| No Urut | Nama |
|--------:|------|
| 1 | USEP UJU TARJUDIN |
| 2 | SANSAN SUMARSANA |
| 3 | MAMAN |

Foto calon masih placeholder (nomor urut + inisial, latar merah seperti foto resmi).
Ganti lewat tombol **📷 Ganti Foto** di kartu masing-masing calon — foto tersimpan di perangkat.

## Cara membuka

**Paling gampang:** double-click file `index.html` — langsung jalan di browser
(Chrome / Edge / Firefox / Safari, HP maupun laptop, bisa offline).

**Deploy online (opsional):**

- **Vercel:** import repo ini → framework preset "Other" → deploy. Tidak ada build command.
- **GitHub Pages:** Settings → Pages → Source: Deploy from a branch → branch `main`, folder `/ (root)`.

## Cara memakai

1. **Isi hasil per bilik** — di bawah papan hasil, ada form per bilik:
   TPS 1 (5 bilik, DPT 2.266), TPS 2 (3 bilik, DPT 1.342), TPS 3 (5 bilik, DPT 2.158).
   Tiap bilik diisi 4 angka: Suara No 1, Suara No 2, Suara No 3, dan Golput.
   Begitu diketik, subtotal bilik dan papan hasil di atas langsung berubah.
   Tiap kartu bilik menampilkan DPT-nya, dan otomatis menghitung: Nyoblos
   (No 1 + No 2 + No 3), Golput, dan Belum Memilih (DPT − Nyoblos − Golput).
   Angka yang sama juga tampil per TPS, di rekap, dan di total keseluruhan.
2. **Simpan per bilik** — tekan tombol **💾 Simpan** di kartu bilik.
   Bilik berubah status menjadi **✓ Terisi** dan dihitung ke progres (x / 13).
   Kalau total bilik melebihi DPT bilik itu, muncul peringatan dan bilik tidak bisa disimpan.
3. **Pantau papan live** — di atas ada total suara masuk vs DPT 5.766, jumlah golput,
   jumlah belum memilih, progres bilik, dan kartu tiap calon (suara, persen, bar).
   Calon yang unggul mendapat lencana **★ UNGGUL**. Rekap per TPS ada di tabel
   di bawah form input. Kartu calon bisa dimiringkan 3D dengan sentuhan/kursor.
4. **Umumkan pemenang** — tombol **🎉 Umumkan Pemenang** aktif setelah ke-13 bilik
   terisi dan tersimpan. Setelah konfirmasi, muncul layar perayaan: hanya foto
   pemenang yang tampil besar di tengah dalam bingkai emas, lengkap dengan nama,
   nomor urut, jumlah suara dan persen, ringkasan DPT / Nyoblos / Golput /
   Belum Memilih, plus kembang api, confetti, kelopak bunga, dan sparkle.
   Ada tombol **Tutup** dan **↩ Kembali ke Penghitungan** (membatalkan status pengumuman).
5. **Reset** — tombol **↺ Reset Semua** menghapus seluruh hasil dan foto (dengan konfirmasi dulu).

## Catatan

- Semua angka awal 0 / kosong — tidak ada angka suara bawaan.
- Batas DPT per bilik: TPS 1 = 452 / 452 / 453 / 453 / 456; TPS 2 = 447 / 447 / 448;
  TPS 3 = 431 / 431 / 431 / 431 / 434. Total DPT 5.766.
- Data hanya tersimpan di browser perangkat yang dipakai mengisi — kalau dibuka
  dari perangkat/browser lain, datanya mulai dari nol lagi.
