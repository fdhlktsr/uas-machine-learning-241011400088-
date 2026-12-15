# UAS Machine Learning – K-Means, PCA, & Q-Learning

| | |
|---|---|
| **Nama** | Muh Fadhl Kautsar |
| **NIM** | 241011400088 |
| **Kelas** | Reg B |
| **`random_state`** | `RANDOM_STATE = 88` |

Semua model dan metrik (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. `scikit-learn` hanya dipakai pada soal bonus untuk perbandingan.

## Isi Repositori

```
├── README.md
├── tugas_UAS.ipynb      
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Ringkasan Hasil

### Bagian A – K-Means (Kopi_Data.csv, 120 pelanggan)
- Sensitivitas inisialisasi (K=4, 10 seed): **3 nilai inertia berbeda**, yaitu 23,69; 45,20; dan 105,25 (local minimum). `kmeans_best` (n_init=10) selalu mendapat 23,69.
- **K terpilih = 4**: elbow dan silhouette sepakat (silhouette tertinggi **0,6325**, inertia **23,69**).

| Cluster | Nama | Kunjungan/bln | Belanja (rb Rp) | Jumlah |
|---|---|---|---|---|
| 0 | Pelanggan jarang & hemat | 4,5 | 47 | 30 |
| 1 | Penikmat premium | 10,3 | 122 | 24 |
| 2 | Pelanggan reguler | 13,9 | 76 | 31 |
| 3 | Pelanggan harian hemat | 21,8 | 28 | 35 |

- Pelanggan baru P1–P5 → cluster 3, 0, 1, 2, 1. **P5 paling meragukan** (jarak ke centroid 1 = 0,83 vs centroid 2 = 1,00).

### Bagian B – PCA + K-Means (Smartphone_Data.csv, 120 HP × 7 fitur)
- Explained variance: PC1 **44,52%**, PC2 **34,43%**, 2 komponen = **78,95%**; **3 komponen** dibutuhkan untuk ≥ 80% (85,81%).
- PC1 = level spesifikasi/harga (Harga, RAM, Storage, Kamera); PC2 = dimensi fisik & daya tahan (Berat, Baterai, Layar).
- **K terpilih = 4** (silhouette pada data PCA **0,7101**). Dibanding K-Means tanpa PCA, hanya **2 dari 120** HP (1,67%) yang dikelompokkan berbeda.
- Segmen: **Entry-level** (30), **Mid-range kamera** (32), **Performa & baterai jumbo** (30), **Flagship** (28).
- Prediksi HP baru: H1 → Entry-level, H2 → Flagship, H3 → Performa & baterai jumbo, H4 → Mid-range kamera. Tanpa scaling, keempat HP salah masuk ke cluster yang sama.

### Bagian C – Q-Learning (Maze_Map.csv, 7 × 9, ada lumpur)
- Jalur manual: lewat lumpur 8 langkah (total reward **4**), memutar 10 langkah (total reward **11**).
- Random agent (1000 episode): 5,2% goal, 93,1% lubang, 1,7% time out.
- Training (500 episode): rata-rata reward 50 episode pertama **−45,20** → 50 terakhir **+8,40**. Agent hampir selalu mencapai G mulai sekitar episode 150.
- **Jalur yang dipelajari (reward lumpur −10):** `S ↓ ↓ → → ↓ ↓ ← ← ↓ ↓ G`, **10 langkah, total reward 11, tidak melewati lumpur**.
- Eksperimen reward lumpur: −1 dan −2 → lewat lumpur (8 langkah); −5 dan −10 → memutar (10 langkah). Total reward kedua jalur sama pada **−3** (pada 500 episode kelima seed memilih jalur memutar, tetapi dengan 3000 episode semuanya lewat lumpur sesuai solusi optimal).
- `alpha = 0,01` gagal mencapai G dalam 500 episode. `epsilon_decay = 0,999` membuat reward training rendah (−25,3), tetapi policy akhirnya tetap benar.

### Bagian D & Bonus
- Jawaban konsep D1–D5 ada di notebook (D5 dilengkapi eksperimen reward langkah +1).
- Bonus: hasil implementasi sendiri **sama dengan scikit-learn** (scaler, inertia, silhouette, explained variance, loading). Selisih kecil pada K-Means di ruang PCA berasal dari inisialisasi `k-means++` dengan `n_init=10` (inertia 57,9853 vs 57,9624).
- Jawaban konsep D1–D5 ada di notebook (D5 dilengkapi eksperimen reward langkah +1).
- Bonus: hasil implementasi sendiri **sama dengan scikit-learn** (scaler, inertia, silhouette, explained variance, loading). Selisih kecil pada K-Means di ruang PCA berasal dari inisialisasi `k-means++` dengan `n_init=10` (inertia 57,9853 vs 57,9624).
