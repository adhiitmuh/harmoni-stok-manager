# Harmoni Stok Manager

Stok toko/gudang, modal (HPP), nota & harga supplier. Vanilla JS: `index.html` + `js/app.js` (ES module) + `css/style.css`.
Auth lewat Portal (`harmoni-indonesia`, compat SDK, `window._harmoniAuthApp`, akses `apps.harmoni_stok`).
Data utama di project **harmoni-stok** (modular SDK, `js/firebase-config.js`, rules terbuka).
Aturan kerja lintas app: lihat `harmoni-indonesia/CLAUDE.md`. Naikkan `?v=` di link CSS bila CSS berubah.

## Koleksi (harmoni-stok)
- `products/{SKU}` — sku, name, variant_names, category, lokasi[], stock_qty_toko/gudang, buy_price_toko/gudang (modal), pos_sell_price, supplier (utama), modal_baru_olsera (tanda modal naik >10%)
- `nota` — {supplier, tanggal, no_invoice, jenis:'nota'|'penawaran'|'catatan', items:[{nama_barang, sku?, qty, harga_satuan}]}
- `supplier/{ID}` — {nama, lama (hari kirim), wa, catatan, asal (kota)}
- `nota_dihapus/{id nota}` — arsip nota yang dihapus (isi asli + alasan_hapus, dihapus_oleh, dihapus_at); dari tombol 🧹 Nota dobel di Banding Harga (Owner): kunci = supplier+tanggal+no_invoice+jenis+isi barang, yang paling awal diinput disimpan
- `cocok_nota/{kunci nama}` — {nama, sku|null, status:'cocok'|'otomatis'|'abaikan'} jawaban konfirmasi nama nota ↔ produk (tidak ditanya lagi)
- `kualitas/{SKU__SUP}` — {sku, supplier, nilai 1–5, catatan}
- `musim/{id}` — {nama, mulai:'MM-DD', selesai:'MM-DD', faktor, ingat (minggu), mode:'faktor'|'tahunlalu', kata:'A, B', sku[], catatan}. Mode `tahunlalu` (seragam sekolah): sejak masa persiapan, target belanja = total terjual di bulan musim 12 bulan terakhir × faktor (minimal kebutuhan biasa); template Tahun ajaran = 06-01..07-31, disiapkan 34 minggu (±8 bln). berulang tiap tahun; sejak `ingat` minggu sebelum mulai s/d selesai, laku barang cocok (sku/kata di nama+kategori) = max(laku, laku bulan biasa × faktor) di Daftar Belanja + kartu pengingat Dashboard. "Cari dari data penjualan" = barang yang terjual ≥1,5× di bulan musim (riwayat `penjualan_operator`, label bulan 'Nov-26').
- `opname` — {tanggal, lokasi, area, oleh, status:'menunggu'|'disetujui'|'ditolak', catatan, items:[{id, sku, nama, sistem, hitung, modal, dipakai, stok_baru}], selisih_rp, alasan_tolak}. Hitung buta (staff tidak melihat stok sistem); Owner (`window._harmoniIsOwner`, UI saja — rules harmoni-stok terbuka) menyetujui: stok baru = hitung + (stok kini − sistem saat hitung), set `products.opname_toko/gudang` = tanggal, sinkron stok_fisik; CSV untuk disesuaikan di Olsera. Draf hitung di localStorage `op_draf`.
- `riwayat_modal` — {sku, nama, lokasi, lama, baru, sumber, status:'terdeteksi'|'diisi'|'dipakai'|'diabaikan'|'diubah', oleh, tgl} — setiap perubahan modal (upload Olsera di Analitik/Stok Manager, Isi HPP, Pakai/Abaikan, nota barang datang). Modal Olsera berbeda berapa pun → `modal_baru_olsera` (+`modal_baru_lama`, `modal_baru_lokasi`) ditandai, modal tidak ditimpa sampai Owner Pakai/Abaikan. 🕘 di Update Stok = riwayat per barang.
- `hut_daerah/{id}` — {daerah, provinsi, tgl:'MM-DD', tahun, pakaian, kata, catatan, nonaktif} HUT kabupaten/kota (gabung dengan `HUT_BAWAAN` di app.js — hanya tanggal terverifikasi). ≤30 hari → 🔔 di kartu Belanja & Dashboard (siapkan stok & iklan ke daerahnya). Template acara nasional bertanggal tetap di `TEMPLATE_MUSIM` (pilih di form Kalender musim).
- `po` — {supplier, tanggal, lama, perkiraan_datang, status:'dipesan'|'datang'|'batal', items:[{sku, nama, nama_sup, qty, harga}], total, terima[], nota_id}
- `resep_custom/{id}` — {kata:'US KECIL, …', bahan:[{sku, nama, qty per pcs}]} bahan barang custom. Jenis custom (dari `penjualan_custom_ringkas/{YYYY-MM}` project harmoni-indonesia, ditulis Analitik tab 🧵) dicocokkan ke resep dengan kata kunci terpanjang yang terkandung di nama jenis; kebutuhan bahan/bln = rata-rata qty jenis (N bulan pilihan Belanja) × qty per pcs → ditambahkan ke laku/bln bahan di Daftar Belanja (tag 🧵). Kartu "🧵 Bahan barang custom" di halaman Belanja.

## Pesanan outlet (project harmoni-indonesia `outlet_pesanan`)
- Kartu "📥 Pesanan dari outlet" di Belanja: pesanan cabang/titik (dibuat di Analitik mode outlet) → Kirim (qty kirim, opsi kurangi stok gudang lalu toko HQ) / Tolak (alasan). Qty pesanan yang masih `diajukan` ditambahkan ke kebutuhan Daftar Belanja (tag 📥). Rules: staf HQ = akses harmoni_stok tanpa `apps.harmoni_analitik.outlet`.

## Sinkron dengan Analitik (project harmoni-indonesia `settings/*`)
- Simpan stok / upload Olsera → `stok_fisik`; upload stok di Analitik → menulis `products` (hanya yang berubah; modal manual tidak ditimpa 0).
- Dashboard / simpan HPP / supplier / kualitas → `modal_produk` (m, s, sup, h).
- Laku/bln dibaca dari `penjualan_operator` (rata-rata 3 bulan; 6 bulan untuk "barang mati").

## Halaman
Dashboard (ringkasan keputusan: penjualan hilang, toko kosong gudang ada, modal tertahan, modal naik, margin tipis) ·
Input Nota/Harga (jenis, tempel daftar harga, pilih produk) · Isi HPP · Upload Olsera · Update Stok (filter kondisi, supplier per barang, set massal) ·
Supplier (asal, lama kirim, usulan dari nota, rata-rata kualitas) · Banding Harga (antrean konfirmasi, harga per supplier + asal, tren harga ▲▼ vs harga berbeda sebelumnya & 📈 riwayat dari semua nota, kualitas, jadikan utama) ·
Belanja (baris barang: kotak Margin = (jual−beli)÷jual, hijau ≥30% kuning ≥15% merah; beli ≥ 2× jual → tag "⚠️ cek satuan harga beli" (nota per lusin/kodi) & margin tidak dihitung; 📊 rincian per kategori `rincianKategoriBl` + hitungan cek satuan/tidak untung/margin<15%/tanpa harga jual: total belanja, nilai jual, potensi untung bila semua terjual, margin = untung ÷ nilai jual, ketuk = filter kategori; opsi "hanya barang yang diisi di 🛒 Pesan" `bl-hanyafinal`; link `#belanja&kat=…&final=1` dari Ringkasan Pesanan Analitik; budget → prioritas kosong&laku lalu untung/Rp modal; butuh = laku×lama stok + laku selama kirim − stok − sudah di-PO, atau Final Order; supplier rekomendasi/utama/tercepat; PO per supplier via link WA + cetak; Barang datang → nota + stok + modal) · Rekonsiliasi.
Opname (hitung, scan +1, setujui/tolak, lama belum dihitung). Kalender musim (persiapan diisi dalam bulan, disimpan minggu `ingat`; template Tahun ajaran 10 bulan) & 🗓️ Kalender laku (pola laku Jan–Des per kata kunci/kategori dari riwayat Analitik, puncak = bulan tertinggi + tetangga ≥1,5× rata-rata, tombol Jadikan musim; 🤖 Deteksi musim otomatis = pola per kategori, kategori musiman bila puncak ≥1,8× rata-rata & porsi bulan ramai ≥30%, ≤4 bulan, butuh ≥12 bulan data) ada di halaman Belanja. Baris Belanja: angka dalam kotak `.bl-stat`. Menu bawah HP bisa digeser (10 menu).


## Uji UI (Playwright)
- File app dimuat lewat origin palsu `http://sm.test/` (route ke file lokal) — ES module tidak jalan dari `file://`. Stub: modul `firebase-firestore.js`/`firebase-app.js` (modular, data `window.__SM`) + `firebase-app-compat.js` (portal auth & `settings/*`, data `window.__HI`). Sapu semua halaman: kontras < 3 dan elemen melebihi lebar layar (390 px & 1280 px).
- Naikkan `?v=` di link `js/app.js` dan `css/style.css` setiap mengubah file itu.

## Harga penjahit seragam (Sistem Penjahit → Banding Harga & Belanja)
- Sumber: project harmoni-indonesia `harga_penjahit/harmoni_indonesia` {h:{produk:{ukuran:modal}}, updatedAt} (diterbitkan Sistem Penjahit). Masuk ke `_bh.harga[SKU]['SISTEM PENJAHIT (HI)']` jenis `penjahit` → tampil di Banding Harga, opsi supplier Belanja, `modal_produk.h`.
- Pencocokan per NAMA DASAR Olsera (`products.name`; varian = ukuran → 'No. 24' / 'S'): jawaban di `settings/cocok_penjahit` {m:{NAMA:{produk|'', status:'cocok'|'bukan'}}}. Tebakan (`tebakPj`): semua kata produk penjahit ada di nama Olsera, kata pembeda (`PEMBEDA_PJ`: Laricci, Katrina, Pembina, Pendek, Putih, …) harus sama, minimal satu ukuran cocok, tidak seri. Tebakan hanya SARAN — harga penjahit dipakai hanya untuk status `cocok` (disetujui), karena sebagian seragam dibeli dari toko lain ("✕ Bukan dari penjahit"). Kartu "🧵 Harga dari Sistem Penjahit" di Banding Harga hanya menawarkan seragam sekolah (SD/SMP/SMA/Pramuka).

## Hemat bacaan database (kuota harian paket gratis harmoni-stok)
- `produkSemua(opsi)`: produk disimpan di perangkat (IndexedDB `stok-manager-cache`). Buka ulang hanya membaca produk dengan `updated_at` > cap waktu server terbaru yang sudah dimiliki (presisi nanodetik). Penuh hanya bila belum ada salinan, salinan > 24 jam (menangkap produk terhapus), atau tombol "🔄 Muat ulang penuh" (sidebar). Dalam 60 dtk dipakai ulang tanpa ke server; `{paksa:true}` = cek perubahan sekarang.
- **WAJIB**: setiap penulisan ke `products` (di app ini maupun Analitik) menyertakan `updated_at: serverTimestamp()`, kalau tidak perubahan tidak ikut ke perangkat lain sampai muat penuh 24 jam.
- Jangan baca `getDocs(collection(db,'products'))` langsung — pakai `produkSemua()`. Nota: `notaSemua()` (cache per sesi; panggil `notaBasi()` setelah menambah/menghapus nota).
- Uji: scratchpad `sm/hemat.cjs` (hitung dokumen dibaca per koleksi).

## Supplier "PENJAHIT SERAGAM SEKOLAH" (dari Sistem Penjahit Seragam Sekolah)
- `SUP_PENJAHIT = 'PENJAHIT SERAGAM SEKOLAH'` (dulu 'SISTEM PENJAHIT (HI)' = `SUP_PJ_LAMA`). Halaman Supplier menawarkan mendaftarkannya (isi lama jahit → dipakai Analitik); "NAN"/kosong dari nota disembunyikan.
- Lama kirim penjahit = `harga_penjahit.lamaJahit.hari` (otomatis dari order → setoran di Sistem Penjahit), diterapkan di `muatSupplier` (menimpa isian manual; `lamaOtomatis`).
- Barang yang disetujui di kartu 🧵: `pasangSupplierPj(false)` memberi supplier utama penjahit bila belum punya supplier; tombol "⭐ Jadikan supplier utama" (`supplierUtamaPj`) menimpa supplier lain dengan konfirmasi.
- Modal (`settings/modal_produk.m`) untuk barang yang disetujui = harga penjahit (bukan beli Olsera); `bangunModalAnalitik(true)` dipanggil setelah persetujuan.
