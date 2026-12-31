# Rincian Issue per FR — CheckMeet

**Sumber utama:** `PRD.md` bagian 4. **Versi 1.1 — 31 Desember 2026.**

Dokumen ini adalah daftar issue per FR dengan owner per layer (`Backend`, `Web`, `Mobile`, `Face service`). Agent A memiliki seluruh backend Laravel dan halaman React Admin HR; Agent B memiliki seluruh Flutter, setup awal React/Maintenance/Superadmin/review wajah, dan face service. Pembagian task, dependensi, Gate 1, dan definition of done ada di `docs/TASKS.md` (satu sumber task). Kontrak endpoint ada di `docs/API_CONTRACT.md`; skema ada di `docs/data-skema-Tabel-database.md`.

**Status:** seluruh issue belum mulai `[ ]`.

---

## FR-01 — Login dan RBAC

- **Owner:** Backend: Agent A; Web: Agent B (shell/login); Mobile: Agent B
- **Kriteria selesai (PRD):** Token Sanctum; akses di luar role ditolak `403`.
- **Dependensi:** `A-00`, `A-01`; `B-00` untuk shell/login React; `B-05` untuk login Flutter
- **Task terkait:** `A-00`, `A-01`, `A-18`, `B-00`, `B-05`

**Keterangan:** Role `user`, `admin_hr`, `maintenance`, `superadmin`. Akses di luar role ditolak `FORBIDDEN`.

---

## FR-02 — Kelola user dan ruangan

- **Owner:** Backend: Agent A; Web: Agent B (halaman Superadmin)
- **Kriteria selesai (PRD):** Superadmin dapat tambah, ubah, nonaktifkan; ruangan nonaktif tidak bisa di-booking.
- **Dependensi:** `A-01`, `A-02`, `B-00`
- **Task terkait:** `A-03`, `B-03`

---

## FR-03 — QR booking

- **Owner:** Backend: Agent A; Mobile: Agent B (scanner + form booking)
- **Kriteria selesai (PRD):** Tiap ruangan punya QR booking; scan membuka form dengan ruangan terisi otomatis; tersimpan `booking_method = qr`.
- **Dependensi:** `A-04`, `A-13`, `B-00`
- **Task terkait:** `A-04`, `A-13`, `B-05`, `B-06`

---

## FR-04 — Booking manual

- **Owner:** Backend: Agent A (form manual + email); Mobile: Agent B
- **Kriteria selesai (PRD):** Tersedia sebagai alternatif, bukan pilihan utama; tersimpan `booking_method = manual`; email ke semua user `maintenance`.
- **Dependensi:** `A-04`, `A-12`, `B-00`
- **Task terkait:** `A-04`, `A-12`, `B-05`

---

## FR-05 — Anti-bentrok

- **Owner:** Backend: Agent A
- **Kriteria selesai (PRD):** Dua request bersamaan untuk slot yang beririsan menghasilkan tepat satu sukses; jadwal lampau ditolak.
- **Dependensi:** `A-02`, `A-04`
- **Task terkait:** `A-04`, `A-19`

---

## FR-06 — Satu booking aktif

- **Owner:** Backend: Agent A
- **Kriteria selesai (PRD):** Request kedua ditolak selama ada booking `pending_approval`, `approved`, `checked_in`, atau `cancelled_requested`.
- **Dependensi:** `A-04`
- **Task terkait:** `A-04`

---

## FR-07 — Approval Admin HR

- **Owner:** Backend: Agent A; Web: Agent A (halaman Admin HR)
- **Kriteria selesai (PRD):** Approve atau reject hanya dari `pending_approval` sebelum `start_time`; reject wajib beralasan.
- **Dependensi:** `A-04`, `B-00` (shell React)
- **Task terkait:** `A-05`, `A-17`

---

## FR-08 — Peringatan dan expired

- **Owner:** Backend: Agent A
- **Kriteria selesai (PRD):** Email ke semua `admin_hr` 20 menit sebelum `start_time` (bisa diatur), sekali per booking; jika diajukan kurang dari 20 menit sebelum mulai, email langsung dikirim; pada `start_time` yang masih pending menjadi `expired`.
- **Dependensi:** `A-04`, `A-11`, `A-12`
- **Task terkait:** `A-11`, `A-12`

---

## FR-09 — Batal saat pending

- **Owner:** Backend: Agent A; Mobile: Agent B
- **Kriteria selesai (PRD):** Langsung `cancelled` tanpa persetujuan.
- **Dependensi:** `A-04`, `B-00`
- **Task terkait:** `A-06`, `B-05`

---

## FR-10 — Batal saat approved

- **Owner:** Backend: Agent A; Web: Agent A (Admin HR); Mobile: Agent B
- **Kriteria selesai (PRD):** `cancelled_requested`; disetujui `cancelled`, ditolak kembali `approved`.
- **Dependensi:** `A-04`, `B-00`
- **Task terkait:** `A-06`, `A-12`, `A-17`, `B-05`, `B-07`

---

## FR-11 — Booking Saya

- **Owner:** Backend: Agent A; Mobile: Agent B
- **Kriteria selesai (PRD):** User melihat booking aktif, riwayat, status, dan alasan penolakan.
- **Dependensi:** `A-04`, `A-05`, `B-00`
- **Task terkait:** `A-07`, `B-05`

---

## FR-12 — Kalender okupansi

- **Owner:** Backend: Agent A; Web: Agent A (Admin HR), Agent B (halaman Maintenance/Superadmin)
- **Kriteria selesai (PRD):** Admin HR melihat slot terpakai per ruangan per hari/minggu.
- **Dependensi:** `A-04`, `B-00`
- **Task terkait:** `A-07`, `A-17`, `B-02`, `B-03`

---

## FR-13 — Aset dan perbaikan

- **Owner:** Backend: Agent A; Web: Agent B (halaman Maintenance)
- **Kriteria selesai (PRD):** CRUD aset (proyektor, AC, TV, kursi, dll.); status `ready`, `in_maintenance`, `damaged`; log perbaikan.
- **Dependensi:** `A-02`, `B-00`
- **Task terkait:** `A-08`, `B-02`

---

## FR-14 — Blokir slot

- **Owner:** Backend: Agent A; Web: Agent B (halaman Maintenance)
- **Kriteria selesai (PRD):** Maintenance memblokir rentang waktu; booking pada rentang itu ditolak; blokir yang menabrak booking aktif ditolak `[ASUMSI]`.
- **Dependensi:** `A-04`, `B-00`
- **Task terkait:** `A-04`, `A-09`, `B-02`

---

## FR-15 — Pendaftaran wajah

- **Owner:** Backend: Agent A; Web: Agent B (review wajah); Mobile: Agent B; Face service: Agent B
- **Kriteria selesai (PRD):** User mendaftar sekali, Admin HR menyetujui; tanpa wajah `approved` tidak bisa check-in terverifikasi `[ASUMSI]`.
- **Dependensi:** `A-02`, `A-04`, `B-00`, `B-01`
- **Task terkait:** `A-15`, `A-18`, `B-01`, `B-04`, `B-06`

---

## FR-16 — Verifikasi wajah 1:1

- **Owner:** Backend: Agent A; Mobile: Agent B; Face service: Agent B
- **Kriteria selesai (PRD):** Dilakukan sebelum scan QR; lulus menghasilkan token sekali pakai berlaku 2 menit, terikat user dan booking; ada liveness dasar `[ASUMSI]`.
- **Dependensi:** `A-04`, `A-15`, `B-00`, `B-01`
- **Task terkait:** `A-15`, `A-18`, `B-01`, `B-06`

---

## FR-17 — Check-in QR dan lokasi

- **Owner:** Backend: Agent A; Mobile: Agent B
- **Kriteria selesai (PRD):** Hanya booking `approved`, dari 15 menit sebelum `[ASUMSI]` sampai 15 menit sesudah `start_time`; butuh token wajah, QR check-in ruangan yang benar, lokasi valid; hasil `checked_in`, `verified`.
- **Dependensi:** `A-04`, `A-13`, `A-14`, `A-15`, `B-00`
- **Task terkait:** `A-14`, `A-16`, `B-06`

---

## FR-18 — Check-in otomatis

- **Owner:** Backend: Agent A (scheduler + notifikasi); Mobile: Agent B (penanganan push)
- **Kriteria selesai (PRD):** Masih `approved` setelah `start_time` + 15 menit menjadi `checked_in`, `checkin_method = auto`, catatan "tanpa melakukan check-in"; notifikasi push dan email ke user.
- **Dependensi:** `A-04`, `A-12`, `B-00`
- **Task terkait:** `A-11`, `A-12`, `B-07`

---

## FR-19 — Notifikasi akhir

- **Owner:** Backend: Agent A (scheduler + push); Mobile: Agent B (penanganan push)
- **Kriteria selesai (PRD):** Push 10 menit sebelum `end_time`, sekali per booking `checked_in`.
- **Dependensi:** `A-04`, `A-12`, `B-00`
- **Task terkait:** `A-11`, `A-12`, `B-07`

---

## FR-20 — Selesai otomatis

- **Owner:** Backend: Agent A
- **Kriteria selesai (PRD):** `checked_in` menjadi `completed` pada `end_time`.
- **Dependensi:** `A-04`
- **Task terkait:** `A-11`

---

## FR-21 — Mode lokasi

- **Owner:** Backend: Agent A; Web: Agent B (halaman Superadmin)
- **Kriteria selesai (PRD):** Superadmin mengatur `none`, `radius`, atau `polygon` per ruangan.
- **Dependensi:** `A-02`, `B-00`
- **Task terkait:** `A-14`, `B-03`

---

## FR-22 — Kelola QR

- **Owner:** Backend: Agent A; Web: Agent B (halaman Superadmin)
- **Kriteria selesai (PRD):** Superadmin membuat, mencetak, dan mengganti QR booking serta QR check-in (dua QR berbeda); QR lama langsung tidak berlaku.
- **Dependensi:** `A-02`, `B-00`
- **Task terkait:** `A-13`, `B-03`

---

## FR-23 — Audit log

- **Owner:** Backend: Agent A (pencatatan); Web: Agent B (halaman audit Superadmin)
- **Kriteria selesai (PRD):** Aksi ubah data dan perubahan status tercatat (pelaku, waktu, nilai sebelum/sesudah).
- **Dependensi:** `A-01`, `A-02`, `B-00`
- **Task terkait:** `A-05`, `A-10`, `B-03`

---

## FR-24 — Notifikasi status

- **Owner:** Backend: Agent A (trigger + pengiriman email/push); Mobile: Agent B (menerima/menampilkan push)
- **Kriteria selesai (PRD):** User mendapat push saat booking di-approve, ditolak, expired, atau keputusan pembatalan keluar `[ASUMSI]`.
- **Dependensi:** `A-04`, `A-12`, `B-00`
- **Task terkait:** `A-12`, `B-07`
