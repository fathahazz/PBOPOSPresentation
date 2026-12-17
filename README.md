# Naskah & Panduan Scene Presentasi — Sistem Kasir Mini Market (PBO)

**Estimasi durasi:** 5–7 menit  
**Persiapan sebelum maju:**
- Buka ke-5 file di tab NetBeans urut dari kiri ke kanan: `Produk.java` → `ProdukBiasa.java` → `ProdukDiskon.java` → `KeranjangBelanja.java` → `Main.java`.
- Perbesar font editor NetBeans (`Alt + Scroll Up`) supaya dosen dan teman-teman di belakang bisa membaca kode dengan jelas.
- Pastikan jendela **Output** di bagian bawah cukup lebar untuk menampilkan struk.

---

## Scene 1 — Pembukaan & Gambaran Umum (30 detik)

**Yang ditampilkan di layar:**  
Panel **Projects** di kiri NetBeans (perlihatkan struktur `package kasir` yang berisi 5 file).

**Naskah:**
> "Assalamu'alaikum / Selamat pagi Bapak/Ibu dosen dan teman-teman. Hari ini saya akan mempresentasikan tugas PBO tentang **Sistem Kasir Mini Market**.  
> Aplikasi ini dibuat menggunakan Java berbasis console di NetBeans, dengan tujuan menghitung total belanja sekaligus mendemonstrasikan konsep **Abstraksi, Enkapsulasi, Pewarisan, dan Polimorfisme**.  
> Di dalam package `kasir`, saya membagi program menjadi 5 class: `Produk`, `ProdukBiasa`, `ProdukDiskon`, `KeranjangBelanja`, dan `Main`."

---

## Scene 2 — Abstract Class, Enkapsulasi & Validasi (1 menit)

**Yang ditampilkan di layar:**  
Buka tab `Produk.java`.
- **Sorot baris 3–6** saat menjelaskan `abstract class` dan `private`.
- **Sorot baris 8–21** saat menjelaskan validasi constructor.
- **Sorot baris 35** saat menjelaskan `abstract double hitungHarga()`.

**Naskah:**
> "Pertama, kita masuk ke `Produk.java`. Class ini saya buat sebagai **abstract class** karena 'Produk' adalah konsep umum yang belum punya cara hitung harga yang pasti—nanti diturunkan ke produk biasa dan produk diskon.  
> Di baris 4 sampai 6, atribut `nama`, `harga`, dan `kategori` saya set `private` sebagai penerapan **enkapsulasi**, jadi datanya hanya bisa dibaca lewat getter di bawahnya.  
> Di constructor baris 8 sampai 21, saya pasang **validasi**: nama dan kategori tidak boleh kosong, dan harga tidak boleh negatif. Kalau ada input tidak valid, program langsung melempar `IllegalArgumentException`.  
> Terakhir di baris 35, ada method `abstract double hitungHarga()` yang wajib diisi oleh setiap class turunannya."

---

## Scene 3 — Inheritance & Method Overriding (1 menit)

**Yang ditampilkan di layar:**  
1. Buka tab `ProdukBiasa.java` — sorot baris 3 (`extends Produk`) dan baris 9–12 (`@Override hitungHarga()`).
2. Pindah ke tab `ProdukDiskon.java` — sorot baris 4 (`private double diskon`), baris 8–10 (validasi 0–100), dan baris 18–21 (`@Override hitungHarga()`).

**Naskah:**
> "Selanjutnya adalah pewarisan atau **inheritance**. Di `ProdukBiasa.java`, class ini mewarisi `Produk` menggunakan `extends Produk`. Constructor-nya memanggil `super(...)` untuk meneruskan data ke induknya, lalu meng-override `hitungHarga()` dengan mengembalikan harga normal apa adanya.  
> Sedangkan di `ProdukDiskon.java`, saya tambahkan atribut `private double diskon` dalam persen, lengkap dengan validasi di constructor bahwa diskon harus antara 0 sampai 100. Lalu pada `@Override hitungHarga()`, rumusnya adalah `harga - (harga * diskon / 100)`."

---

## Scene 4 — Inti Polimorfisme & Dynamic Binding (1,5 menit) ⭐ *Bagian Paling Penting*

**Yang ditampilkan di layar:**  
Buka tab `KeranjangBelanja.java`.
- **Sorot baris 8** (`ArrayList<Produk> daftarProduk`).
- **Sorot baris 14–19** (`tambahProduk` menolak `null`).
- **Sorot baris 32–38** (`hitungTotal()` — arahkan kursor tepat ke `p.hitungHarga()`).
- **Sorot baris 21–26** (`hapusProduk(int nomor)`).

**Naskah:**
> "Nah, bagian inti dari soal ini ada di `KeranjangBelanja.java`.  
> Di baris 8, keranjang menyimpan semua barang dalam satu `ArrayList<Produk>`. Walaupun objek aslinya berbeda—ada `ProdukBiasa` dan ada `ProdukDiskon`—semuanya bisa masuk lewat method `tambahProduk(Produk p)` yang juga menolak input `null`.  
> Sekarang perhatikan method `hitungTotal()` di baris 32 sampai 38. Di sini hanya ada satu perulangan yang menjumlahkan `p.hitungHarga()`. **Tidak ada `if` atau `instanceof`** untuk mengecek apakah barang ini produk biasa atau produk diskon.  
> Inilah **polimorfisme** dengan *dynamic binding*: saat program berjalan, Java otomatis memanggil `hitungHarga()` milik `ProdukBiasa` jika objek aslinya produk biasa, dan memanggil `hitungHarga()` milik `ProdukDiskon` jika objek aslinya produk diskon.  
> Keuntungannya, kalau ke depan minimarket menambah jenis produk baru—misalnya `ProdukGrosir` atau `ProdukPromoMember`—kita cukup membuat class turunan baru dari `Produk` tanpa perlu mengubah kode di `KeranjangBelanja`.  
> Selain itu, saya juga menambahkan fitur `hapusProduk(int nomor)` jika pembeli batal memesan barang, berdasarkan nomor urut yang tampil di struk."

---

## Scene 5 — Demo Program di Output NetBeans (1,5 menit)

**Yang ditampilkan di layar:**  
Buka `Main.java`, jalankan program (**Run File / `Shift + F6`**), lalu fokuskan layar ke jendela **Output**.

**Urutan aksi & naskah:**

1. **Tunjukkan data contoh sesuai soal:**
   - Ketik `3` lalu Enter (*Muat Data Contoh*).
   - Ketik `5` lalu Enter (*Tampilkan Struk & Total*).
   > "Di `Main.java`, saya membuat menu interaktif menggunakan `Scanner` agar kasir bisa langsung input lewat Output NetBeans. Pertama saya pilih menu 3 untuk memuat 4 data contoh dari soal, lalu menu 5 untuk mencetak struk. Bisa dilihat, Beras Rp75.000, Minyak Goreng diskon 10% jadi Rp18.000, Sabun Rp5.000, dan Biskuit diskon 25% jadi Rp9.000. Totalnya tepat **Rp107.000** dalam format Rupiah."

2. **Tunjukkan validasi input berjalan:**
   - Ketik `2` lalu Enter (*Tambah Produk Diskon*).
   - Isi contoh: Nama `Keripik`, Kategori `Makanan`, Harga `15000`, Diskon `150`.
   > "Sekarang saya coba tes validasinya dengan memasukkan produk diskon tapi diskonnya 150%. Bisa dilihat, program tidak crash dan langsung menampilkan pesan `Input ditolak: Diskon harus berada di antara 0 sampai 100`."

3. **Tunjukkan tambah produk manual & hapus produk batal beli:**
   - Ketik `1` lalu Enter (*Tambah Produk Biasa*), isi misal `Gula 1 kg`, `Sembako`, `18000`.
   - Ketik `4` lalu Enter (*Hapus Produk*) → struk bernomor muncul → ketik nomor `2` (`Minyak Goreng 1 L`) lalu Enter.
   - Ketik `5` lalu Enter (*Tampilkan Struk & Total*).
   > "Kalau ada barang tambahan bisa langsung diinput lewat menu 1 atau 2. Dan kalau pembeli tidak jadi membeli salah satu barang, kita pilih menu 4, lihat nomornya di struk—misalnya nomor 2 Minyak Goreng—lalu hapus. Saat struk dicetak lagi, nomor urut dan total bayarnya langsung menyesuaikan secara otomatis."

4. **Keluar:**
   - Ketik `0` lalu Enter.

---

## Scene 6 — Penutup (20 detik)

**Yang ditampilkan di layar:**  
Tampilan akhir Output atau kode `KeranjangBelanja.java`.

**Naskah:**
> "Sekian presentasi sistem kasir mini market dari saya. Semua fitur—mulai dari enkapsulasi, validasi, polimorfisme tanpa pengecekan tipe produk, hingga input dan hapus produk interaktif—sudah berjalan dengan baik. Jika ada pertanyaan atau masukan dari Bapak/Ibu dosen dan teman-teman, saya persilakan. Terima kasih."

---

## Antisipasi Pertanyaan Dosen (Q&A)

1. **"Kenapa `Produk` dibuat `abstract class`, bukan `class` biasa?"**  
   > Karena secara konsep tidak ada barang yang hanya 'Produk' tanpa jenis perhitungan harga. Dengan `abstract`, kita mencegah orang membuat objek `new Produk(...)` secara langsung dan memaksa semua class turunan mengimplementasikan `hitungHarga()`.

2. **"Apa bedanya kalau di `hitungTotal()` pakai `if (p instanceof ProdukDiskon)`?"**  
   > Kalau pakai `instanceof`, itu melanggar prinsip polimorfisme. Setiap kali ada jenis produk baru (misalnya `ProdukGrosir`), kita harus terus membongkar dan mengedit `KeranjangBelanja`. Dengan polimorfisme, `KeranjangBelanja` tidak perlu diubah sama sekali.

3. **"Kenapa pakai `IllegalArgumentException` di constructor, bukan cuma `System.out.println`?"**  
   > Kalau cuma `println`, objek produk dengan data salah (misalnya harga minus atau diskon 200%) tetap akan terbuat dan masuk ke keranjang. Dengan `throw new IllegalArgumentException`, pembuatan objek langsung dibatalkan sehingga data di keranjang selalu dijamin valid.

4. **"Kenapa di `hapusProduk(int nomor)` ditulis `daftarProduk.remove(nomor - 1)`?"**  
   > Karena nomor yang dilihat pengguna di struk dimulai dari `1`, sedangkan index `ArrayList` di Java dimulai dari `0`, jadi perlu dikurangi `1`.
