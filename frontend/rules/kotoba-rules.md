## 1. Halaman kotoba

- display kotoba dengan opsi [per lesson, semua]
- default display = lesson 1
- opsi display [card, table, flashcard(seperti quizlet)]
- untuk display flashcard front side berupa kanji dan furigana saja, backside berupa artinya saja
- display table&card berupa [Kanji, furigana, arti, contoh_percakapan]
- setiap data contoh_percakapan yang mengandung format <kanji:furigana>
  tolong ubah agak furigananya berada diatas kanji sebagaimana mestinya
- di setiap opsi tampilan card berikan tombol untuk "lihat detail" yang akan
  trigger modal box, tombol tersebut terletak di bagian paling bawah kiri dari card
  isi dari modal box adalah seluruh data dari kotobanya, buat serapih mungkin
- berikan juga tombol "lihat detail" di setiap baris data dengan opsi tampilan
  table seperti pada opsi tampilan card, akan tetapi letak tombolnya di kolom paling kanan
- opsi sorting data yang ditampilkan
  [default (ini berarti sesuai urutan data yang diambil dulu), acak]
- pagination hanya berlaku ketika display kotoba = semua
- opsi untuk hide kanji, furigana, arti, contoh_percakapan
- fitur search berdasarkan [kanji, furigana, arti]
- setiap kotoba punya tombol toggle "lupa" di tampilan card, table, dan flashcard
- kotoba yang ditandai ditampilkan pada panel ringkasan berisi jumlah serta daftar kotoba
- tombol "latihan kotoba ditandai" pada panel mengarah ke halaman tebak kotoba dengan
  sumber soal "kotoba ditandai"
- tombol latihan nonaktif jika belum ada kotoba yang ditandai

### 1.1 Penanda kotoba lupa (sementara)

- tombol tandai berupa toggle (tandai lupa / batal tandai)
- kotoba yang ditandai hanya disimpan sementara di frontend menggunakan sessionStorage,
  tanpa backend dan tanpa mengubah data kotoba
- yang disimpan cukup id kotoba, data lengkap diambil dari data yang sudah dimuat
- penanda hilang otomatis ketika tab/browser ditutup
- id kotoba yang tidak ditemukan pada data saat dimuat diabaikan
- kotoba yang ditandai bisa dihapus satu per satu atau seluruhnya dari panel ringkasan
- kotoba yang ditandai dapat dijadikan soal melalui halaman tebak kotoba
  (sumber soal: kotoba ditandai)

### 1.2 Halaman dokkai

- pada halaman ini terdapat dokkai berupa cerita pendek yang memuat seluruh kotoba perlessonnya.
  data diambil dari data/dokkai/kotoba/[lesson].json
- opsi untuk hide kanji
- data paragraf berformat <kanji:kana:arti>, dimana kana dan
  arti muncul ketika klik 2 kali, gunakan floating-ui untuk fitur ini
- trigger dismiss toast dari floating-ui ketika klik dimanapun
- Format paragraf tanpa spasi antar kata, mengikuti gaya penulisan bahasa Jepang

### 1.3 Halaman tebak kotoba

#### A. Pengaturan sesi & filter

- Pemilihan Multi-Lesson: Pengguna dapat memilih satu atau
  beberapa lesson sekaligus sebagai sumber soal latihan.
- Keterangan Total Kotoba: Antarmuka menampilkan jumlah
  kotoba yang tersedia pada lesson terpilih saat ini
  (serta total keseluruhan kotoba sebagai informasi tambahan).
- Opsi Jumlah Pertanyaan per Batch: Pengguna dapat menentukan
  ukuran batch soal (misalnya 5, 10, 20, atau Semua kotoba pada filter terpilih).
  Jika jumlah kotoba hasil filter lebih sedikit dari ukuran batch yang dipilih,
  jumlah soal dalam batch otomatis menyesuaikan ke jumlah kotoba yang tersedia.

#### B. Mode Koreksi & Navigasi Skip

##### B1. Opsi Mode Koreksi ("Langsung Koreksi"):

- ON: Jawaban langsung dievaluasi (betul/salah) segera setelah
  pengguna memilih atau mengirimkan jawaban.
- OFF: Evaluasi betul/salah tidak ditampilkan per soal,
  melainkan ditampilkan sekaligus pada halaman rekap di akhir batch.

##### B2. Fitur Skip & Kembali ke Soal yang Di-skip :

- Pengguna dapat menekan tombol Skip pada soal yang sedang tampil
  (tersedia pada mode Langsung Koreksi = ON maupun OFF).
- Soal yang di-skip ditandai sebagai belum dijawab / ditunda (tidak langsung dihitung salah).
- Pengguna dapat kembali mengerjakan soal yang di-skip melalui tombol "sebelumnya" atau
  soal tersebut akan otomatis dimunculkan kembali sebelum batch dinyatakan selesai.

#### C. Pengaturan Tampilan Teks (Kanji & Furigana)

##### C1. Persistensi State Toggle

Status Hide Kanji dan Hide Furigana disimpan secara persisten (misalnya menggunakan localStorage)
dan tetap dipertahankan saat pengguna berpindah soal, melakukan refresh halaman, maupun
berpindah menu/sesi, hingga diubah kembali secara manual oleh pengguna.

##### C2. Toggle Hide Kanji

- OFF: Menampilkan kanji seperti biasa.
- ON: Menyembunyikan kanji sehingga hanya menampilkan bacaan kana/furigana.

##### C3. Toggle Hide Furigana

- ON: Menyembunyikan teks furigana/bacaan bantu.
- OFF: Menampilkan teks furigana/bacaan bantu.

##### C4. Aturan Kombinasi Toggle

Apabila Hide Kanji = ON dan Hide Furigana = ON secara bersamaan, soal tetap ditampilkan
dalam bentuk kana murni (hiragana/katakana tanpa anotasi furigana) agar soal tetap dapat dibaca

##### C5. Aturan Otomatis untuk Tanggal / Mengandung Angka

- Jika kotoba yang ditanyakan berupa tanggal atau mengandung angka (baik angka Arab maupun
  kanji angka/penanggalan), tampilan kanji pada soal tersebut otomatis disembunyikan
  hanya untuk soal tersebut.
- Aturan otomatis ini tidak mengubah state toggle global, sehingga pada soal
  berikutnya tampilan kembali mengikuti pengaturan manual terakhir pengguna.

#### D. Mekanisme Pilihan Ganda (A–D) & Distraktor

##### D1. Struktur Opsi

Setiap soal pilihan ganda menampilkan 4 pilihan jawaban (A–D) yang terdiri dari 1 jawaban benar dan 3 distraktor.

##### D2. Aturan Pemilihan Distraktor

- 3 distraktor diambil dari entri terdekat sebelum dan sesudah kotoba target
  berdasarkan urutan data/indeks pada lesson atau dataset aktif (bukan acak murni).

- Kandidat distraktor yang memiliki arti identik dengan jawaban benar dilewati
  untuk mencegah opsi ganda yang ambigu.

- Jika jumlah kotoba di sekitar indeks target tidak mencukupi (misalnya berada
  di awal/akhir daftar atau setelah melewati duplikat makna), kekurangannya
  diambil dari kotoba lain yang tersedia pada pool soal aktif.

##### D3. Pengacakan Posisi Opsi

Posisi jawaban benar di antara pilihan A–D diacak pada setiap soal agar tidak selalu muncul pada huruf yang sama.

### 1.4 Halaman CRUD kotoba

- input "buku" tipe select dengan pilihan [minna no nihonggo 1, minna no nihonggo 2]
- opsi bulk input (csv,excel,json) yang ditransformasi ke format data/format/kotoba.json
- opsi untuk bulk delete
- input contoh contoh_percakapan bisa lebih dari 1
