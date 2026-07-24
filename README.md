# 6.0 CSS Colors

Latihan ini membahas cara memberi warna pada elemen HTML menggunakan CSS, baik dengan **nama warna** (contoh: `antiquewhite`) maupun dengan **kode warna hexadecimal** (contoh: `#C58940`).

Dokumen ini menjelaskan kode di `index.html` secara detail agar mudah dipahami, terutama bagi yang baru belajar CSS.

---

## 1. Struktur Dasar HTML

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>Colors</title>
  <style>
    /* CSS ditulis di sini */
  </style>
</head>

<body>
  <h1>Hello</h1>
  <h2>World</h2>
</body>

</html>
```

Penjelasan singkat tiap bagian:

| Bagian | Fungsi |
|---|---|
| `<!DOCTYPE html>` | Memberitahu browser bahwa ini adalah dokumen HTML5. |
| `<html lang="en">` | Elemen pembungkus seluruh halaman, `lang="en"` menandakan bahasa halaman adalah Inggris. |
| `<head>` | Berisi informasi "belakang layar" halaman, seperti judul tab dan style CSS. Tidak tampil langsung di halaman. |
| `<meta charset="UTF-8">` | Mengatur agar karakter (huruf, simbol, dll) ditampilkan dengan benar. |
| `<title>Colors</title>` | Judul yang muncul di tab browser. |
| `<style>...</style>` | Tempat menulis kode CSS untuk mengatur tampilan halaman. |
| `<body>` | Berisi konten yang benar-benar terlihat di halaman, misalnya teks `Hello` dan `World`. |

---

## 2. Penjelasan CSS Baris per Baris

CSS di dalam tag `<style>` mengatur tampilan elemen `body`, `h1`, dan `h2`.

### a. `body` — Latar Belakang Halaman

```css
body {
  background-color: antiquewhite;
}
```

- `body` adalah **selector**, artinya aturan ini berlaku untuk seluruh halaman (karena `<body>` membungkus semua konten yang tampil).
- `background-color` adalah **properti** untuk mengatur warna latar belakang.
- `antiquewhite` adalah **nilai** dari properti tersebut, yaitu salah satu dari 140+ nama warna standar yang dikenali oleh CSS (mirip warna putih gading/krem).

### b. `h1` — Judul Utama

```css
h1 {
  color: whitesmoke;
  background-color: darkseagreen;
}
```

- `h1` menargetkan elemen `<h1>Hello</h1>`.
- `color` mengatur warna **teks/tulisan** (bukan latar belakang). Di sini tulisan "Hello" akan berwarna `whitesmoke` (putih keabu-abuan).
- `background-color` mengatur warna **latar belakang di balik teks** tersebut, yaitu `darkseagreen` (hijau pudar seperti daun laut).
- Perhatikan: satu elemen bisa punya beberapa properti CSS sekaligus, dipisahkan dengan titik koma (`;`).

### c. `h2` — Judul Kedua (dengan Kode Hex)

```css
h2 {
  color: #FAF8F1;
  background-color: #c58940;
}
```

- `h2` menargetkan elemen `<h2>World</h2>`.
- Kali ini warnanya ditulis dalam format **hexadecimal (hex code)**, bukan nama warna.
- `#FAF8F1` → warna teks, mendekati putih gading.
- `#c58940` → warna latar belakang, coklat keemasan (seperti karamel/perunggu).

#### Apa itu kode hex warna?

Kode hex diawali tanda pagar (`#`) diikuti 6 karakter, yang terbagi menjadi 3 pasang:

```
#RRGGBB
  ↑ ↑ ↑
  │ │ └── Blue  (biru)
  │ └──── Green (hijau)
  └────── Red   (merah)
```

Setiap pasang bernilai `00` (paling gelap/tidak ada warna) sampai `FF` (paling terang/penuh warna), dalam sistem bilangan heksadesimal (basis 16, menggunakan angka 0–9 dan huruf A–F).

Contoh `#c58940`:
- `c5` → jumlah merah
- `89` → jumlah hijau
- `40` → jumlah biru

Kombinasi ketiganya menghasilkan warna coklat keemasan. Huruf pada kode hex **tidak case-sensitive**, jadi `#C58940` sama saja dengan `#c58940`.

> **Tips:** Nama warna (seperti `antiquewhite`) lebih mudah dibaca manusia, tapi jumlahnya terbatas. Kode hex memungkinkan jutaan kombinasi warna yang lebih presisi, dan biasa dipakai saat kamu perlu warna yang sangat spesifik (misalnya dari desain di Figma).

---

## 3. `color` vs `background-color`

Dua properti ini sering tertukar oleh pemula, jadi penting dibedakan:

| Properti | Mengatur warna apa? |
|---|---|
| `color` | Warna **teks/tulisan** di dalam elemen |
| `background-color` | Warna **latar belakang** di balik elemen |

Contoh pada `h1`: tulisan "Hello" berwarna `whitesmoke` (`color`), sedangkan kotak di belakangnya berwarna `darkseagreen` (`background-color`).

---

## 4. Instruksi Latihan (Sesuai Komentar di Kode)

Kode ini awalnya berisi instruksi (dalam bentuk komentar `/* ... */`) sebagai tugas yang harus dikerjakan:

1. Buat latar belakang halaman menjadi `antiquewhite` ✅
2. Buat warna teks `h1` menjadi `whitesmoke` ✅
3. Buat latar belakang `h1` menjadi `darkseagreen` ✅
4. Buat warna teks `h2` menjadi `#FAF8F1` ✅
5. Buat latar belakang `h2` menjadi `#C58940` ✅

Semua poin di atas sudah diterapkan dengan benar pada `index.html`, dan hasilnya sudah sesuai dengan `solution.html` (file kunci jawaban).

---

## 5. Struktur File di Folder Ini

| File | Keterangan |
|---|---|
| `index.html` | File tempat kamu menulis dan mengerjakan latihan. |
| `solution.html` | File kunci jawaban untuk membandingkan hasil pekerjaanmu. |
| `goal.png` | Gambar contoh tampilan akhir yang seharusnya dihasilkan. |

---

## 6. Cara Melihat Hasilnya

1. Buka file `index.html` menggunakan browser (klik dua kali, atau klik kanan → **Open with** → pilih browser).
2. Bandingkan tampilannya dengan gambar `goal.png` untuk memastikan warnanya sudah sesuai.

---

## 7. Istilah CSS yang Perlu Diingat

| Istilah | Penjelasan |
|---|---|
| **Selector** | Penentu elemen HTML mana yang akan diberi gaya (contoh: `body`, `h1`, `h2`). |
| **Property (properti)** | Aspek yang ingin diubah (contoh: `color`, `background-color`). |
| **Value (nilai)** | Nilai yang diberikan pada properti (contoh: `antiquewhite`, `#FAF8F1`). |
| **Declaration** | Satu pasang properti dan nilai, diakhiri titik koma. Contoh: `color: whitesmoke;` |
| **Rule/Ruleset** | Kumpulan declaration di dalam kurung kurawal `{ }` untuk satu selector. |

Selamat belajar dan semoga latihan CSS Colors ini membantu memperkuat pemahamanmu tentang cara memberi warna pada halaman web! 🎨
