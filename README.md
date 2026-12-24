# StudyBuddy SMP — Pendamping Fokus, Kuis Cepat & Catatan Kelas 9

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-4f46e5?style=for-the-badge)](https://trihatmojo.github.io/studybuddy-smp/)
[![Algonova Holiday Challenge 2026](https://img.shields.io/badge/AlgoHC_2026-Future_Innovators-10b981?style=for-the-badge)](https://coding-competition.algonova.com)

> **Peserta:** Bagas Trihatmojo (`HC26-1412`) — Kelas 9, SMP Puspita Tangerang  
> **Kategori:** Future Innovators (Tema: *My World, My Code*)  
> **Aplikasi Live:** https://trihatmojo.github.io/studybuddy-smp/  
> **Video Presentasi (3 menit 56 detik):** https://drive.google.com/file/d/1IMva6Iuy5eMclQzWbONuOW0rB0Nu1I7q/view

---

## 1. Masalah & Target Pengguna

Siswa SMP kelas 9 sering kesulitan menjaga konsistensi belajar mandiri menjelang ujian:
- Mudah terdistraksi notifikasi HP saat belajar sendiri.
- Latihan soal dan catatan ringkas tersebar di banyak tempat, sehingga sulit mengulang materi yang masih sering salah.
- Aplikasi belajar yang berat atau wajib login sering membuat malas memulai.

**StudyBuddy SMP** dirancang sebagai aplikasi web **ringan, single-file, zero-CDN, dan offline-first** yang bisa langsung dibuka di browser HP maupun laptop tanpa akun.

---

## 2. Fitur Utama (v2.0)

1. **Timer Fokus Pomodoro & Gamifikasi (`⏱ Fokus`)**
   - Pilihan mode **Fokus 25m**, **Istirahat 5m**, dan **Istirahat 15m** untuk 4 mata pelajaran kelas 9 (*Matematika, IPA, Informatika, Bahasa Inggris*).
   - Lingkaran progres SVG real-time, bunyi *chime* via **Web Audio API**, +25 XP per sesi, sistem kenaikan level otomatis, dan sinkronisasi misi harian.
2. **Kuis Kilat 20 Soal + Mode Ulangi Soal Salah (`🧠 Kuis`)**
   - 20 soal SMP kelas 9 (5 Matematika, 5 IPA, 5 Informatika, 5 Bahasa Inggris) dengan pembahasan langsung dan +20 XP per jawaban benar.
   - **Adaptive Review (`Ulangi Salah`)**: soal yang dijawab belum tepat otomatis tersimpan di daftar ulang dan terhapus otomatis setelah berhasil dijawab benar.
3. **Catatan Materi Anti-XSS (`📝 Catatan`)**
   - Tambah catatan (+10 XP), filter per mata pelajaran, pencarian cepat, sematkan catatan penting (*pin*), dan sanitasi teks dengan `escapeHtml()`.
4. **Dasbor Progres, Misi Harian & Backup JSON (`📊 Progres`)**
   - Grafik batang menit belajar per mata pelajaran, akurasi kuis, daftar misi belajar yang bisa ditambah sendiri, serta **Ekspor / Impor Backup `.json`** lengkap dengan validasi struktur file dan penanganan error.

---

## 3. Arsitektur Data (Input → Proses → Output)

| Tahap | Mekanisme di `index.html` |
| --- | --- |
| **Input** | Pilihan mode waktu & mapel, jawaban kuis, form catatan & misi, atau unggahan file `.json` backup. |
| **Proses** | `renderTimer()` menghitung rasio lingkaran SVG (`CIRCUMFERENCE * (1 - fraction)`), `completeFocusSession()` & `answerQuestion()` memperbarui XP/Level/daftar salah, `escapeHtml()` mensterilkan input teks, dan `saveState()` / `loadState()` menyimpan data lokal dalam blok `try...catch`. |
| **Output** | Pembaruan DOM real-time (ring SVG, badge XP/Level, grafik progres, toast notifikasi), bunyi *chime* Web Audio API, dan file unduhan `studybuddy-smp-backup.json`. |

### Fungsi Inti
- `renderTimer()` — menghitung proporsi sisa waktu terhadap total detik mode aktif dan memperbarui `strokeDashoffset` pada lingkaran SVG.
- `completeFocusSession()` — menghentikan interval timer, memutar bunyi *chime*, menambahkan +25 XP & 25 menit pada mapel aktif, menandai misi harian `m1`, lalu menyimpan state.
- `loadState()` & `saveState()` — membaca dan menulis JSON ke `localStorage` (`STORAGE_KEY = 'studybuddy_smp_v1'`) di dalam `try...catch`, termasuk migrasi otomatis dari kunci lama agar aplikasi tidak crash pada mode privasi atau data rusak.
- `escapeHtml(str)` — mengubah karakter `&`, `<`, `>`, `"`, dan `'` menjadi entitas HTML aman untuk mencegah injeksi skrip (XSS) pada fitur catatan dan misi.
- `exportData()` & `importData(file)` — mengekspor dan memulihkan progres belajar dalam format JSON dengan validasi ukuran serta struktur data.

---

## 4. Cara Menjalankan Secara Lokal

Tidak memerlukan `npm install`, server backend, atau koneksi internet:
1. Unduh atau clone repositori ini:
   ```bash
   git clone https://github.com/trihatmojo/studybuddy-smp.git
   ```
2. Buka file `index.html` langsung di browser (Chrome/Edge/Safari/browser HP).

---

## 5. Transparansi Penggunaan AI

Sesuai ketentuan **Algonova Holiday Challenge 2026**, proyek ini dikembangkan secara transparan:
- **Peran Peserta (Bagas Trihatmojo):** Menentukan masalah nyata siswa SMP kelas 9, merancang 4 fitur utama & alur gamifikasi, menguji seluruh fitur langsung di browser HP, memilih konten materi kelas 9, serta memahami dan memverifikasi fungsi inti kode.
- **Peran AI:** Digunakan sebagai asisten belajar untuk membantu mempercepat penulisan struktur HTML/CSS/JavaScript, memperbaiki bug tampilan mobile, dan merapikan dokumentasi.

---

## 6. Rencana Pengembangan Berikutnya

1. **Sinkronisasi Cloud & Mode PWA** agar bisa diinstal di layar utama HP dan progres tetap sinkron antar-perangkat.
2. **Penambahan Bank Soal & Tingkat Kesulitan** mencakup lebih banyak mata pelajaran kelas 9 (Bahasa Indonesia, IPS, PPKn) dengan mode simulasi ujian berwaktu.
3. **Statistik Tren Mingguan & Pengingat Harian** untuk membangun kebiasaan belajar konsisten jangka panjang.
