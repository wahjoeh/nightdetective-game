# Night Detective · The Museum Files (SMA English Edition)

Game detektif untuk belajar bahasa Inggris tingkat SMA (Kelas X–XII). Saat gala malam di
Nusantara Grand Museum, lampu padam dua menit dan sebuah benda berharga hilang. Pencurinya
bersembunyi di antara para tamu. Pemain menginterogasi staf, menjawab soal grammar, membaca
papan informasi museum, menyelidiki barang bukti, lalu menuduh pencuri sebelum matahari terbit.

Dibuat dengan HTML, CSS, dan JavaScript murni. Tidak perlu build, tidak perlu library.

## Cara menjalankan

Buka `index.html` lewat server lokal (agar font dan suara berjalan normal):

```powershell
python -m http.server 8770
```

Lalu buka http://localhost:8770 di browser. Untuk deploy, unggah seluruh folder ke Vercel,
Netlify, atau GitHub Pages (static site, tanpa pengaturan tambahan).

## Kontrol

| Aksi | Keyboard | HP / tablet |
|---|---|---|
| Berjalan | WASD / panah | joystick (sentuh di mana saja) |
| Tunjukkan jalan | G | tombol **Show way** |
| Bicara / periksa | E / Spasi | tombol **E** |
| Lampu UV | F | tombol UV |
| Buku catatan | N | ikon buku catatan |
| Papan kasus | B | ikon puzzle |
| Peta | M | ketuk peta kecil |
| Handbook grammar | H | ikon buku |
| Terjemahan Indonesia | T | tombol "Terjemahkan" |

Waktu hanya berjalan saat detektif bergerak, jadi siswa bisa membaca dengan tenang.

Di HP, game bisa dimainkan tegak maupun mendatar. Saat pertama kali bermain muncul panduan
4 halaman berbahasa Indonesia (bisa dilewati, dan bisa dibuka lagi lewat **Cara main** atau menu jeda).

**Tujuan sekarang** selalu tertulis di bawah HUD ("temui staf", "buka pintu terkunci", "pergi ke
Lobi" dan seterusnya). Tombol **Show way** menggambar jejak titik di lantai menuju target terdekat.

## Alur satu kasus

1. **Briefing**: berkas kasus (bisa didengarkan dengan text-to-speech), lalu **cutscene
   pembuka**: lampu berkedip, padam, kaca pecah, dan benda pameran hilang (bisa dilewati).
2. **Staf museum (!)**: setiap staf memberi satu soal grammar dulu. Jawaban salah = −10 detik dan soal baru.
3. **Decode the clue**: kesaksian staf ditulis dengan grammar sesuai kelas. Siswa harus
   memahami artinya (misalnya *"She can't have been wearing a hat"* → pencuri tidak memakai topi).
4. **Barang bukti (✨)**: rekaman CCTV, serat kain di bawah mikroskop, jejak sepatu (lampu UV),
   pesan suara (listening), tinta tak terlihat (UV), chat / email / surat sobek (reading).
5. **Papan informasi museum**: 27 teks bacaan (descriptive, report, recount, narrative,
   announcement, procedure, biography, news item, explanation, dll.) dengan 3 soal masing-masing
   (+5 detik per jawaban benar). Pintu terkunci membutuhkan kode angka yang ada di teks ini.
6. **Pemadaman listrik** (kasus tertentu): perbaiki sekring dengan membaca teks prosedur
   (sequence words untuk Kelas XI, *before/after* untuk Kelas XII).
7. **Papan kasus**: bandingkan tamu dengan petunjuk, coret tersangka, tandai kesaksian bohong.
8. **Tuduh pencuri → Konfrontasi**: tersangka membela diri dengan alasan berbahasa Inggris
   (grammar sesuai kelas, misalnya *"I had already taken my coat off before the lights went
   out"*). Siswa harus menunjukkan petunjuk yang membantah alasan itu. Setiap bantahan tepat
   memunculkan stempel **GOTCHA!** dan menurunkan "composure" tersangka. Jika yang dituduh
   ternyata tidak bersalah, dia akan protes dengan fakta tentang dirinya. Siswa harus
   membandingkan dengan petunjuk lalu mencabut tuduhan (−15 detik).
9. **Kejar-kejaran**: setelah mengaku, pencuri kabur ke pintu darurat. Kejar, tabrak, lalu jawab
   satu soal grammar berbatas waktu untuk memborgolnya. Jawaban salah atau terlambat membuat
   pencuri lolos lagi. Pencuri menjatuhkan rintangan (papan "wet floor", vas pecah, buku).
10. Isi **laporan kasus** (rumpang grammar, dua versi per kelas, berbeda jika pencuri lolos).
11. **Layar hasil**: bintang beranimasi, daftar syarat bintang yang tercapai atau belum, topik yang
   perlu dilatih, lencana baru, tombol kasus berikutnya / ulangi, lalu halaman depan koran
   *The Nusantara Times* dengan statistik dan XP.

Setiap kasus diacak ulang setiap kali dimainkan (tersangka, petunjuk, posisi saksi, bukti),
jadi siswa tidak bisa sekadar menghafal jawaban.

## Kasus dan materi

| Kelas | Kasus | Fitur baru |
|---|---|---|
| X | 1 The Golden Mask, 2 The Giant Pearl, 3 The Diamond Necklace | dasar, lampu UV |
| XI | 4 The Golden Paintbrush, 5 The Royal Keris, 6 The Panji Mask | pintu berkode, pemadaman listrik, saksi pembohong |
| XII | 7 The Star Stone, 8 The Dragon's Tooth, 9 The Crown of the Sea Queen | semua fitur + kaki tangan pencuri |

Kasus pertama tiap kelas terbuka; kasus berikutnya terbuka setelah kasus sebelumnya selesai.

**Topik grammar (276 soal, 12 per topik, 4 tipe: pilihan ganda, cari kesalahan, susun kata, isian):**

- **Kelas X**: Simple Past, Past Continuous vs Simple Past, Present Perfect, Future
  (will / be going to), Comparative & Superlative, Describing People & Places, Pronouns,
  Expressions (congratulating, compliments, intentions).
- **Kelas XI**: Passive Voice, Conditional 1 & 2, Modals (must / have to / should), Suggestions &
  Offers, Gerund & To-Infinitive, Cause & Effect, Opinions.
- **Kelas XII**: Conditional 3, Past Perfect, Reported Speech, Relative Clauses, Modals of
  Deduction (must have / can't have), Causative (have / get something done), Wish, Concession
  (although / despite / even though).

Kesaksian staf juga memakai grammar sesuai kelas, dan kesalahan dicatat per topik.

## Fitur pendukung

- **Practise mistakes**: setiap soal yang salah (tantangan staf, borgol, Training Room, papan
  informasi, decode petunjuk, laporan kasus) masuk daftar latihan. Soal hilang dari daftar setelah
  dijawab benar dua kali berturut-turut. Tidak memengaruhi bintang.
- **Penjelasan jawaban salah** dalam bahasa Indonesia, termasuk untuk barang bukti, konfrontasi,
  kotak sekering, dan kode pintu. Urutan pilihan jawaban selalu diacak.
- **Aksesibilitas**: benar/salah ditandai dengan warna **dan** simbol, fokus keyboard terlihat,
  pembaca layar membacakan dialog dan umpan balik, zoom cubit tidak dimatikan, dan pengaturan
  "kurangi gerakan" di perangkat dihormati.
- **Grammar Handbook**: ringkasan materi setiap topik dalam bahasa Indonesia, rumus,
  contoh kalimat (bisa didengarkan), dan tips.
- **Training Room**: latihan 10 soal per ronde tanpa kasus, per kelas atau per topik.
- **Terjemahan**: semua teks penting punya terjemahan bahasa Indonesia (tombol T).
- **Suara**: efek suara, musik jazz noir prosedural, hujan di taman, dan text-to-speech.
- **Combo**: jawaban benar berturut-turut memunculkan 🔥 combo. Mulai combo 3x, setiap jawaban
  benar memberi +2 detik dan XP ekstra. Jawaban salah memutus combo.
- **Pangkat detektif & XP**: 8 pangkat dari *Rookie* sampai *Legend of Nusantara*, dengan
  animasi naik pangkat. XP didapat dari jawaban benar, kasus selesai, bintang, kejar-kejaran,
  dan lencana (Training Room juga memberi XP).
- **16 lencana** (badge): misalnya *Gotcha!*, *Hot Pursuit*, *Grammar Master*, *Lie Detector*,
  *Kelas X Graduate*. Bisa dilihat dari tombol Badges di layar judul.
- **Mochi, kucing museum**: bersembunyi di ruangan gelap (matanya menyala). Jika ditemukan,
  dia memberi +15 detik, mengikuti detektif, dan mengeong di dekat barang bukti.
- Detak jantung terdengar saat waktu tinggal sedikit, dan kilat menerangi museum.
- Progres (bintang, XP, lencana, nama detektif, pengaturan) disimpan otomatis di browser
  (`localStorage`).

## Struktur file

```
index.html      layar dan HUD
style.css       tampilan (tema noir)
js/core.js      utilitas, simpan data, suara, musik, text-to-speech
js/bank.js      topik grammar, materi handbook, 276 soal
js/exhibits.js  27 teks bacaan museum + soal + kode pintu
js/people.js    atribut tersangka dan gambar karakter
js/world.js     peta museum, properti, pencahayaan statis
js/cases.js     9 kasus, generator tersangka & petunjuk, dokumen, laporan, koran
js/ui.js        dialog, soal, bukti, teka-teki, papan kasus, hasil
js/drama.js     XP, pangkat, combo, lencana, cutscene, konfrontasi, kejar-kejaran, kucing Mochi
js/art.js       gambar SVG buatan sendiri: ikon, barang curian, papan pameran, pangkat, lencana
js/review.js    daftar latihan kesalahan (Practise mistakes)
js/coach.js     tujuan sekarang, Show way, panduan pertama, confetti
js/game.js      game loop, gerakan, kamera, cahaya senter, UV, minimap
```

Untuk menambah soal, tambahkan objek baru ke `BANK` di `js/bank.js` dengan `topic` yang sudah
ada. Untuk soal susun kata, tulis urutan lain yang juga benar di `alt`, dan beri `end: '?'`
untuk kalimat tanya. Jika file JS diubah setelah deploy, naikkan angka `?v=` di `index.html` agar browser
memuat versi terbaru.
