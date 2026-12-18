# Sistem Presensi Wajah Otomatis (OpenCV + Gradio)

Prototipe sistem absensi mahasiswa berbasis pengenalan wajah yang dijalankan di lingkungan **Jupyter Notebook** menggunakan **Python**, **OpenCV (Haar Cascade + LBPH)**, dan antarmuka web interaktif **Gradio**.

## Fitur Utama
- **Face Detection (Haar Cascade):** Mendeteksi posisi wajah secara cepat tanpa memerlukan unduhan model eksternal.
- **Face Recognition (LBPH):** Mengenali identitas wajah berdasarkan histogram tekstur lokal (*Local Binary Patterns Histograms*) menggunakan `cv2.face`.
- **Visualisasi Border & Label:** Menampilkan kotak *border* bersudut beserta label nama, skor jarak LBPH, dan kode warna status (biru saat deteksi, hijau saat dikenali, merah saat *Unknown*).
- **Pendaftaran Wajah (*Enrollment*) Fleksibel:** Mendukung pengambilan foto langsung dari webcam (*cekrek*) maupun penambahan foto manual ke folder `dataset/`.
- **Log Kehadiran Otomatis:** Mencatat waktu, ID/NIM, nama, dan skor LBPH ke berkas CSV (`data_wajah/riwayat_absensi.csv`) dengan jeda pencatatan (*cooldown*) 60 detik per orang.

## Teknologi yang Digunakan
- **Python 3**
- **OpenCV (`opencv-contrib-python` 5.1.0):** Haar Cascade Classifier & LBPH Face Recognizer
- **NumPy:** Pengolahan array citra
- **Gradio:** Antarmuka web 2 tab (*Cekrek Enroll & Dataset* dan *Face Recognition*)

## Struktur Direktori
```text
proyek_absensi/
├── absensi_opencv.ipynb        # Notebook utama (Setup, Inti Haar+LBPH, UI Gradio)
├── dataset/                    # Foto wajah mentah per mahasiswa (format: ID_Nama/)
│   └── 101_Budi/
│       └── cekrek_20261218.jpg
├── data_wajah/                 # Hasil pelatihan & log absensi
│   ├── lbph_model.yml          # Model LBPH terlatih
│   ├── label_map.json          # Pemetaan label ke ID & Nama
│   └── riwayat_absensi.csv     # Catatan kehadiran otomatis
└── README.md
