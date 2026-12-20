# Implementasi Intrusion Detection System (IDS) dengan Machine Learning

Proyek ini merupakan implementasi ulang sistem deteksi intrusi jaringan (*Intrusion Detection System*) menggunakan pendekatan *Machine Learning* untuk mengklasifikasikan lalu lintas jaringan ke dalam 5 kategori (`normal`, `dos`, `r2l`, `probe`, dan `u2r`). Untuk efisiensi waktu komputasi, pelatihan dan pengujian model dilakukan menggunakan subset dataset KDD/NSL-KDD yang terdiri dari **15.000 data latih** dan **3.000 data uji**.

## Alur Tahapan Pengerjaan
1. **Load & Sampling Data**: Mengambil sampel acak 15.000 baris dari `Train_data.csv` dan 3.000 baris dari `test_data.csv` dengan `random_state=42`.
2. **Preprocessing Data**: Mengubah atribut kategorikal (`protocol_type`) dan label target (`xAttack`) menjadi representasi numerik menggunakan `LabelEncoder`.
3. **Seleksi Fitur (Feature Selection)**:
   - Menghapus fitur dengan standar deviasi nol (`num_outbound_cmds`).
   - Memilih 12 fitur paling berpengaruh (*feature importance*) dari 4 model *ensemble* (*AdaBoost*, *Random Forest*, *Extra Trees*, dan *Gradient Boosting*).
   - Menghapus fitur yang memiliki korelasi tinggi/redundan berdasarkan matriks korelasi (*heatmap*).
4. **Pemodelan & Evaluasi**: Melatih dan membandingkan performa akurasi antara *Linear Regression*, *AdaBoost*, *Random Forest*, *Extra Trees*, *Gradient Boosting*, dan *MLP Neural Network*.

## Referensi
- Kaggle Notebook: [Understanding Intrusion Detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection/notebook)
