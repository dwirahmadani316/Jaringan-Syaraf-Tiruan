Jaringan Syaraf Tiruan
1. DESKRIPSI
Proyek ini merupakan penelitian pengolahan citra digital dan kecerdasan buatan yang bertujuan untuk membandingkan beberapa metode ekstraksi fitur dalam mengidentifikasi penyakit dan gangguan pada daun Bayam Malabar (Basella alba) menggunakan Jaringan Saraf Tiruan (JST) Backpropagation.
Penelitian menggunakan tujuh skenario pengujian, yaitu:
Baseline: Menggunakan nilai piksel grayscale tanpa ekstraksi fitur khusus.
E1 (RGB): Ekstraksi fitur warna menggunakan ruang warna RGB.
E2 (HSV): Ekstraksi fitur warna menggunakan ruang warna HSV.
E3 (GLCM): Ekstraksi fitur tekstur menggunakan Gray-Level Co-occurrence Matrix.
E4 (LBP): Ekstraksi fitur tekstur menggunakan Local Binary Pattern.
E5 (Gabor Filter): Ekstraksi fitur tekstur menggunakan Gabor Filter.
E6 (Combined): Penggabungan seluruh fitur RGB, HSV, GLCM, LBP, dan Gabor Filter.
Dataset terdiri dari 5.868 citra yang dikelompokkan menjadi tiga kelas, yaitu Anthracnose Leaf Spot, Healthy, dan Straw Mite.
Model klasifikasi menggunakan Jaringan Saraf Tiruan Backpropagation dengan dua hidden layer. Evaluasi dilakukan menggunakan metrik Accuracy, Precision, Recall, F1-Score Macro, dan Confusion Matrix.

2.SUMBER DATASET
Dataset yang digunakan dalam penelitian ini adalah Malabar Spinach Dataset for Diseases Classification Using Deep Learning Approach versi 2.
Dataset merupakan data sekunder yang dipublikasikan oleh Rahman et al. (2023) melalui Mendeley Data.
Dataset terdiri dari 5.868 citra dengan tiga kategori:
Healthy: Daun Bayam Malabar dalam kondisi sehat.
Anthracnose Leaf Spot: Daun yang mengalami penyakit bercak antraknosa.
Straw Mite: Daun yang mengalami gangguan tungau.
Dataset digunakan sebagai data utama dalam proses preprocessing, ekstraksi fitur, pelatihan model Backpropagation, dan evaluasi hasil klasifikasi.
Sumber referensi dataset:
M. Rahman, A. Mukherjee, and M. H. H. Shanto, "Malabar Spinach dataset for diseases classification using deep learning approach," Mendeley Data, Version 2, 2023.

3.Struktur folder proyek:
Projek/
│
├── article/
│   └── (File artikel penelitian)
│
├── dataset/
│   └── (Dataset citra daun Bayam Malabar)
│       ├── Healthy/
│       ├── Anthracnose_leaf_spot/
│       └── Straw_mite/
│
└── notebook/
    └── (File Jupyter Notebook penelitian)
    └── README.txt

4. CARA MENJALANKAN
Sebelum menjalankan proyek, pastikan Python dan Jupyter Notebook sudah terinstal pada komputer.
Langkah-langkah menjalankan proyek:
Pastikan seluruh file proyek sudah berada dalam struktur folder yang sesuai.
Pastikan dataset citra daun Bayam Malabar sudah diekstrak dan ditempatkan pada folder dataset.
Buka folder proyek menggunakan Visual Studio Code.
Buka file Jupyter Notebook yang berada di dalam folder notebook.
Pastikan kernel Python sudah dipilih.
Pastikan seluruh library yang dibutuhkan sudah terinstal.
Jalankan seluruh cell notebook secara berurutan menggunakan fitur Run All.
Tunggu hingga seluruh proses preprocessing, ekstraksi fitur, pelatihan model, dan evaluasi selesai.
Amati hasil pengujian berupa tabel evaluasi, grafik, dan confusion matrix dari setiap eksperimen.
Catatan:
Pastikan path dataset pada kode program sudah sesuai dengan lokasi folder dataset di komputer. Apabila menggunakan path relatif, sesuaikan direktori kerja notebook agar seluruh citra dapat dibaca dengan benar.

5. DEPENDENSI
Proyek ini menggunakan bahasa pemrograman Python dengan bantuan beberapa library untuk pengolahan citra digital, ekstraksi fitur, pemodelan jaringan saraf tiruan, dan visualisasi data.
Teknologi dan library yang digunakan:
Python: Bahasa pemrograman utama.
NumPy: Operasi numerik dan manipulasi array citra.
Pandas: Pengolahan dan analisis data.
OpenCV (cv2): Membaca, mengubah ukuran, dan memproses citra digital.
Pillow (PIL): Membaca dan mengelola file gambar.
Scikit-image: Ekstraksi fitur tekstur menggunakan GLCM dan LBP.
SciPy: Operasi pemrosesan sinyal dan filter Gabor.
Scikit-learn: Pembagian dataset, perhitungan metrik evaluasi, dan confusion matrix.
TensorFlow/Keras: Membangun dan melatih model Jaringan Saraf Tiruan Backpropagation.
Matplotlib: Membuat grafik dan visualisasi hasil penelitian.
Seaborn: Membuat visualisasi data statistik.
Jupyter Notebook: Lingkungan untuk menjalankan dan mendokumentasikan kode Python.
Instalasi Library:
Sebelum menjalankan notebook, pastikan seluruh library yang dibutuhkan sudah terpasang.
Jalankan perintah berikut pada terminal Visual Studio Code:
pip install numpy pandas opencv-python pillow scikit-image scipy scikit-learn tensorflow matplotlib seaborn jupyter

Setelah proses instalasi selesai, proyek dapat dijalankan melalui Jupyter Notebook.
