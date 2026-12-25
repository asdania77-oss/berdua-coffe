# Berdua Coffe — Contoh Tampilan Website

Website contoh **satu file** (`index.html`) untuk calon klien kedai kopi
**Berdua Coffe** (ejaan persis itu), Lombok.

> Status: **belum deal, belum diterbitkan.** Halaman ditandai jelas
> "Contoh Tampilan", tanpa rating/ulasan, dan tanpa harga menu.
> Jangan publish sebelum pemilik kedai menyetujui dan semua placeholder
> di bawah diganti data asli.

## Isi file

| File | Keterangan |
| --- | --- |
| `index.html` | Seluruh website: HTML + CSS + JavaScript murni dalam satu file, tanpa framework dan tanpa foto eksternal (ilustrasi memakai gradient + SVG inline, jadi tidak ada link gambar yang bisa mati). |
| `README.md` | Panduan ini. |

Bagian halaman: Beranda (hero), keunggulan, Menu, Pesan/Reservasi meja
(form membuka WhatsApp), Tentang, Lokasi & Jam Buka, ajakan penutup, footer
(pembuat: Duha / DWDA), dan tombol WhatsApp melayang.

Animasi: elemen muncul fade + naik + skala bertahap (stagger) saat scroll
memakai `IntersectionObserver`, parallax ringan pada ilustrasi hero, kartu
terangkat saat hover, navbar menyusut + garis progres scroll, strip teks
berjalan, serta menghormati `prefers-reduced-motion`. Tanpa JavaScript, isi
tetap terlihat. Animasi hanya memakai `opacity` dan `transform`.

---

## 1. Mengganti nomor WhatsApp tujuan

Nomor tujuan hanya ada di **satu tempat** di `index.html`. Cari baris ini
(di bagian `<script>` paling bawah):

```js
const WA_TUJUAN = "6281234567890";
```

Ganti `6281234567890` (placeholder) dengan nomor WhatsApp resmi kedai.

Format wajib:

- Diawali kode negara, untuk Indonesia `62`.
- Tanpa tanda `+`, tanpa spasi, tanpa tanda `-`.
- Contoh: nomor `0812-3456-7890` ditulis menjadi `6281234567890`.

Nomor ini dipakai form reservasi **dan** tombol WhatsApp melayang, jadi cukup
diganti sekali. Setelah diganti, uji dengan mengisi form dan memastikan
WhatsApp terbuka ke nomor yang benar dengan pesan yang rapi.

## 2. Mengganti menu

Menu ada di bagian `<!-- ================= MENU ================= -->`.
Setiap menu adalah satu blok:

```html
<article class="kartu-menu reveal" style="--tunda:0s">
  ...
  <div class="menu-isi">
    <h3>Kopi Susu</h3>
    <p>Deskripsi singkat menu.</p>
    <span class="menu-label">Paling dicari</span>
  </div>
</article>
```

- Ganti teks di `<h3>` (nama menu), `<p>` (deskripsi), dan
  `<span class="menu-label">` (label kecil).
- Menambah menu: salin satu blok `<article class="kartu-menu ...">` utuh,
  lalu ubah isinya. Menghapus menu: hapus bloknya.
- Nilai `--tunda` mengatur jeda animasi muncul (stagger), misalnya
  `0s`, `.1s`, `.2s` untuk tiga kartu sebaris.
- Warna latar ilustrasi diatur class `visual-kopi-susu`, `visual-espresso`,
  `visual-americano`, `visual-matcha`, `visual-camilan`, `visual-paket`
  di bagian `<style>`. Boleh dipakai ulang untuk menu baru.
- **Jangan lupa** samakan pilihan menu pada form reservasi:
  cari `<select id="inputMenu">` lalu sesuaikan `<option>`-nya dengan menu baru.
- Harga sengaja tidak ditampilkan pada contoh ini. Jika pemilik kedai ingin
  menampilkan harga, tambahkan elemen harga di dalam `.menu-isi` setelah deal.

## 3. Mengganti / menambah foto

Contoh ini sengaja memakai ilustrasi SVG inline agar tidak ada link mati.
Setelah ada foto asli kedai/menu, ada dua cara:

**Cara A — foto disimpan bersama website (disarankan untuk GitHub Pages):**

1. Buat folder `foto/` di samping `index.html`.
2. Masukkan file foto, misalnya `foto/kopi-susu.jpg`
   (kompres dulu, lebar ±1200px cukup, agar halaman tetap ringan).
3. Ganti isi `<div class="menu-visual ...">...</div>` dengan:

   ```html
   <div class="menu-visual">
     <img src="foto/kopi-susu.jpg" alt="Kopi susu Berdua Coffe"
          style="width:100%;height:100%;object-fit:cover">
   </div>
   ```

4. Untuk foto hero, ganti ilustrasi SVG di dalam `.hero-kartu` dengan
   `<img>` serupa (`object-fit:cover`, tinggi mengikuti kartu).

**Cara B — foto dari URL luar:** bisa, tetapi link bisa mati/berubah dan
halaman jadi bergantung layanan lain. Hindari bila memungkinkan.

Selalu isi atribut `alt` dengan deskripsi singkat foto.

## 4. Mengganti jam buka

Jam buka ada di bagian `<!-- ================= LOKASI & JAM BUKA ================= -->`,
pada tabel `<table class="tabel-jam">`. Ganti teks harinya dan jamnya, misalnya:

```html
<tr><td>Senin – Jumat</td><td>08.00 – 22.00 WITA</td></tr>
```

Tambah/hapus baris `<tr>` sesuai kebutuhan (misalnya hari libur: "Tutup").
Setelah jam asli terisi, hapus lencana
`<span class="tanda-placeholder">Placeholder — ganti jam asli</span>`.

## 5. Mengganti lokasi / alamat

Masih di bagian Lokasi, pada kartu "Alamat Kedai". Ganti alamat contoh
(`Jl. Contoh No. 00, ...`) dengan alamat asli, lalu hapus lencana
`<span class="tanda-placeholder">Placeholder — ganti alamat asli</span>`.

Menambah tombol Google Maps (opsional): ganti tombol "Reservasi Dulu"
atau tambahkan tombol baru di kartu alamat:

```html
<a class="tombol tombol-utama" href="https://maps.google.com/?q=ALAMAT+KEDAI"
   target="_blank" rel="noopener">Buka di Google Maps</a>
```

Ganti `ALAMAT+KEDAI` dengan alamat/nama kedai (spasi diganti `+`), atau pakai
tautan berbagi dari Google Maps pemilik kedai. Perbarui juga keterangan
alamat singkat di hero dan footer bila perlu.

## 6. Checklist sebelum publish (setelah deal)

- [ ] Nomor WhatsApp placeholder diganti nomor resmi (langkah 1) dan sudah diuji.
- [ ] Menu, deskripsi, dan pilihan menu di form sudah sesuai menu asli.
- [ ] Alamat, patokan, dan jam buka sudah data asli; lencana "Placeholder" dihapus.
- [ ] Teks Tentang disesuaikan cerita asli kedai; catatan "teks contoh" dihapus.
- [ ] Semua tulisan "Contoh Tampilan" dihapus (lencana hero, bagian ajakan,
      footer, dan judul tab `<title>`).
- [ ] Foto asli terpasang (bila ada) dan halaman diuji di HP: menu, form,
      tombol WhatsApp melayang, dan animasi scroll.
- [ ] Tidak ada rating/ulasan/harga yang belum disetujui pemilik kedai.

## 7. Langkah publish ke GitHub Pages

Lakukan hanya setelah checklist di atas selesai dan pemilik kedai setuju.

1. Masuk ke GitHub, buat repository baru, misalnya `berdua-coffe-web`
   (boleh publik; GitHub Pages gratis untuk repo publik).
2. Unggah `index.html` (dan folder `foto/` bila ada) ke repository itu.
   Cara termudah: tombol **Add file → Upload files**, seret file, lalu
   **Commit changes**. `index.html` harus berada di root repository.
3. Buka **Settings → Pages** di repository tersebut.
4. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
6. Tunggu ±1 menit, halaman akan tersedia di
   `https://<username>.github.io/berdua-coffe-web/`.
7. Buka alamat itu di HP dan komputer, uji semua tautan menu, form reservasi
   (pastikan membuka WhatsApp nomor resmi), dan tombol WhatsApp melayang.
8. Setiap perubahan berikutnya cukup unggah ulang `index.html` (commit baru);
   GitHub Pages memperbarui halaman otomatis dalam ±1 menit.

Catatan: domain khusus (misalnya `berduacoffe.id`) bisa dipasang belakangan
lewat **Settings → Pages → Custom domain** setelah domain dibeli pemilik kedai.

---

Pembuat contoh website: **Duha / DWDA**.
