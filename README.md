# scanearly — Runner Saham IDX & Ping DB 1

Repository ini adalah **GitHub Actions Runner** untuk [bisalahjadi/scanearly-core](https://github.com/bisalahjadi/scanearly-core).

## Daftar Worker & Fungsinya
| Workflow | Fungsi Utama | Jadwal Otomatis (WIB) | Database |
| :--- | :--- | :--- | :--- |
| **EarlyScan IDX Parallel Workers** | Menjalankan 3 worker paralel Saham IDX: (1) Screener Day 1–3, (2) Backtest TP/SL, (3) Wait-Confirm Sniper | Senin–Jumat `08:30–12:00` (`11:30` Jumat) & `13:00–15:50 WIB` (auto-stop saat libur IDX) | **DB 1 (Saham IDX)** |
| **Keepalive Ping DB 1** | Menjaga database Saham IDX tetap aktif (anti-sleep) dengan ping otomatis | Otomatis **tiap 2 menit** (24/7) | **DB 1 (Saham IDX)** |
