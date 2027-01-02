# pusatscan — Runner Forex GitHub 1 (`fast_lane` · Always-On 24/5 Hardened · `VPS_ONLY`) & Ping DB 2

Repository ini adalah **GitHub Actions Runner (0-kode `.py`)** untuk [christianjh01/pusatscan-core](https://github.com/christianjh01/pusatscan-core) dengan Role Guard `vars.FOREX_WORKER_ROLE == 'fast'` (fallback repo `christianjh01/pusatscan`).

## Daftar Worker & Fungsinya
| Workflow | Fungsi Utama | Jadwal Otomatis | Database |
| :--- | :--- | :--- | :--- |
| **Forex Fast Worker (`forex-fast-worker.yml`)** | **Always-On 24/5 Hardened (NOL Auto-Disable)** sesi 300 menit (`timeout-minutes: 330`) + Self-Chain Relay + Cron Watchdog 30m. Saat `FOREX_EXECUTION_MODE=VPS_ONLY` (Single Authority): validasi Lapisan 0–3 `AUTO_BUY`, menulis antrean baru `READY_FOR_VPS` ke DB 2 (Read-Only terhadap order `PENDING`/`OPEN`), memantau heartbeat `vps_mifx_main`, dan Mutual Watchdog ke `anakbakti70-byte/scan3`. | `5,35 * * * 0-5` + Self-Chain Relay 24/5 (DST-aware NY Sun `17:00` → Fri `17:15`) | **DB 2 (`cflwuubcxsmjqmctvfgs`)** & **DB 3 (`kexgmlmkjzixwfdqtgjs`)** |
| **Keepalive Ping DB 2 (`keepalive-db2.yml`)** | Menjaga database Forex Live (`scan2`) tetap aktif (ping `GET /rest/v1/forex_worker_heartbeat?select=id&limit=1`) | Otomatis **tiap 2 menit** (24/7) | **DB 2 (`scan2`)** |
