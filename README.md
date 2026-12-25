# pusatscan — Runner Forex Worker #1 & Ping DB 2

Repository ini adalah **GitHub Actions Runner** untuk [christianjh01/pusatscan-core](https://github.com/christianjh01/pusatscan-core).

## Daftar Worker & Fungsinya
| Workflow | Fungsi Utama | Jadwal Otomatis (WIB) | Database |
| :--- | :--- | :--- | :--- |
| **Forex Worker #1 (Cloud Screener 24/5)** | Scan Grup A (8 Major + Emas `XAUUSD`) & Grup B (16 Cross FX) memakai **Forex Master v6** (7-Gate Anti Late-Entry `5m–1D`, Bidirectional BUY/SELL, Turtle Position Sizing), Broadcast `< 1 detik`, dan Auto-Stop (`HOLIDAY_STANDBY`) saat pasar diam/libur | **Senin `00:00` – Jumat `23:59 WIB`** (early-wake Minggu `23:45 WIB`, **OFF penuh Sabtu–Minggu WIB**) | **DB 2 (`scan2`)** & **DB 3 (`scan3`)** |
| **Keepalive Ping DB 2** | Menjaga database Forex Live & Backtest tetap aktif (anti-sleep) | Otomatis **tiap 2 menit** (24/7) | **DB 2 (`scan2`)** |
