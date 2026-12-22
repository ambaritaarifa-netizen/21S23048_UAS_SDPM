# Draft Portofolio LinkedIn — Prediksi Kegagalan Mesin (AI4I 2020)

> Status: Draft untuk pemeriksaan UAS (belum dipublikasikan ke akun LinkedIn).

![Dashboard Evaluasi Model](Screenshot%202026-12-22%20214948.png)

Pada proyek UAS Sains Data & Pembelajaran Mesin, saya menyusun dashboard evaluasi model untuk membantu penentuan prioritas inspeksi mesin berbasis dataset sintetis AI4I 2020 (2.000 run data uji, 68 kasus gagal). Model terpilih RandomForest dengan fitur rekayasa (ambang 0,48) mencatat PR-AUC 0,9137 (ROC-AUC 0,9837) dan F1-score 87,69%, dengan cakupan 94,1% (64 dari 68 kasus gagal terjangkau) pada skenario inspeksi top 10% (200 run), sementara simulasi 20% (400 run) menjangkau 66 kasus (97,1%) dengan trade-off beban pemeriksaan yang meningkat. Angka ini bersifat evaluatif dan simulatif pada data sintetis tanpa stempel waktu, sehingga tetap membutuhkan validasi lapangan, aturan perawatan fisik (seperti keausan alat), serta pengawasan teknisi.

- Dashboard & ringkasan: https://sites.google.com/view/dashboardevaluasimodelkeputusa?usp=sharing
- Notebook Colab: https://colab.research.google.com/drive/13LkNZm2sLvVyIKhGdksrzCPO-3nMKTqD
- Video demonstrasi: https://youtu.be/-zaO4Td4rp8
- Repository GitHub: https://github.com/ambaritaarifa-netizen/21S23048_UAS_SDPM

#PredictiveMaintenance #DataScience #MachineLearning #DecisionIntelligence #EngineeringManagement
