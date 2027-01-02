# scanearly — Runner Saham IDX (Daily Swing) & Ping DB 1

Repository ini adalah **GitHub Actions Runner (0-byte `.py`)** untuk [bisalahjadi/scanearly-core](https://github.com/bisalahjadi/scanearly-core).

## Daftar Worker & Fungsinya
| Workflow | Fungsi Utama | Jadwal Otomatis (WIB) | Database |
| :--- | :--- | :--- | :--- |
| **EarlyScan IDX Daily Swing (`earlyscan-parallel-session.yml`)** | Menjalankan 2 job terpisah: (1) `daily-swing-postmarket-scan` (16:30 WIB EOD scanner 56 emiten), (2) `daily-swing-intraday-monitor` (polling presisi `09:00–12:00`/`11:30` Jum & `13:30`/`14:00` Jum–`15:49` WIB + Fast-Exit 0 req saat Breadth OFF & 0 posisi) | Senin–Jumat `08:55`, `13:25` (`13:55` Jum), & `16:30 WIB` (auto-stop saat libur BEI) | **DB 1 (Saham IDX)** |
| **Keepalive Ping DB 1 + IDX Daily Swing Auto-Orchestrator** | Ping `paper_account` DB 1 anti-sleep + pemicu `workflow_dispatch` Daily Swing jika cron GitHub telat/terlewat | Otomatis **tiap 5 menit** (`*/5 * * * *`, 24/7) | **DB 1 (Saham IDX)** |
