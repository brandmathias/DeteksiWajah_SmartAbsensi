# 👁️‍🗨️ Smart Absensi — Face Attendance System
### _(Haar Cascade Classifier & Local Binary Pattern Histogram)_

Smart Absensi adalah sistem presensi berbasis **pengenalan wajah** yang memanfaatkan kombinasi:

- 🧠 Haar Cascade Classifier — untuk **deteksi wajah**
- 🧩 Local Binary Pattern Histogram (LBPH) — untuk **pengenalan / identifikasi wajah**

Proyek ini dikembangkan sebagai tugas project mata kuliah:

**Pengolahan Citra Digital — Semester 4**  
Program Studi **Teknik Informatika — Universitas Sam Ratulangi**

---

## 🎯 Tujuan Proyek

- 🔁 Mengotomatisasi proses presensi berbasis biometrik wajah  
- 🧾 Mengurangi potensi kecurangan presensi manual  
- ⚡ Meningkatkan efisiensi dan akurasi kehadiran  
- 🧠 Mengimplementasikan konsep pengolahan citra digital dan computer vision  
- 🎓 Menerapkan algoritma **Haar Cascade & LBPH** dalam aplikasi nyata

Berdasarkan hasil pengujian sistem pada laporan proyek:  
✔️ Wajah dinyatakan cocok apabila tingkat kemiripan ≥ 50%  
✖️ Jika < 50% maka wajah tidak dikenali

---

## 🧩 Metode yang Digunakan

### 🟡 Haar Cascade Classifier — Face Detection

Digunakan untuk:
- mendeteksi posisi wajah pada frame kamera
- membentuk kotak deteksi (bounding box)
- bekerja menggunakan Haar-like features & cascade classifier

Kelebihan:
- 🚀 cepat dan efisien
- 🎯 akurat untuk deteksi wajah real-time

---

### 🟢 LBPH — Local Binary Pattern Histogram

Digunakan untuk:
- mengekstraksi tekstur wajah
- membandingkan histogram ciri wajah
- menghitung nilai kemiripan (confidence score)

Kelebihan:
- stabil terhadap perubahan pencahayaan
- cocok untuk sistem presensi real-time

---

## 🚀 Fitur Utama

- 🧍 Pendaftaran pengguna & penyimpanan dataset wajah
- 🎥 Deteksi wajah melalui webcam
- 🟩 Tampilan persentase kecocokan (match score)
- 🟢 Presensi otomatis jika wajah dikenali
- 🔴 Penolakan absensi jika wajah tidak cocok

---

## 🖼️ Cuplikan Tampilan

> Simpan file screenshot di folder `asset/` agar path sesuai

### 📝 Form Pendaftaran & Rekam Wajah
![Form Pendaftaran](asset/DaftarUser.png)

### 🎥 Deteksi Wajah (Haar Cascade)
![Deteksi Wajah](asset/DeteksiWajah.png)

### ✅ Hasil Absensi (Persentase Kemiripan)
![Persentase Kemiripan](asset/PresentaseKemiripan.png)

---

## 🛠️ Teknologi yang Digunakan

- 🐍 Python
- 🎥 OpenCV
- 🧠 Haar Cascade Classifier (.xml)
- 🧩 LBPH Face Recognizer
- 🖥️ GUI Desktop (Python)

---

## 📂 Struktur Proyek (Ringkas)

```text
/Smart-Absensi-FaceRecognition
 ├── dataset/           # hasil rekam wajah
 ├── haarcascade/       # file classifier xml
 ├── training/          # model LBPH
 ├── src/               # kode program utama
 ├── asset/             # dokumentasi & screenshot
 └── README.md
```

> Struktur folder dapat menyesuaikan implementasi project.

---

## 👥 Anggota Kelompok

- BRANDO M. ZUSRIADI  
- JOACHIM J. KALANGI  
- NATHANAEL M. TUWAIDAN  
- SAVIO H. PALENDENG  
- VINCENT J. DAREDA  

Program Studi  
**Teknik Informatika — Universitas Sam Ratulangi**

---

## 📌 Status Proyek

🟢 Academic Project — Completed  

Fokus pengembangan:
- Computer Vision & Biometrics  
- Face Detection & Recognition  
- Implementasi algoritma Haar Cascade + LBPH  

---

## 📜 Lisensi Penggunaan

Proyek ini dibuat untuk keperluan akademik & pembelajaran.  
Penggunaan ulang diperbolehkan dengan mencantumkan atribusi yang sesuai.
