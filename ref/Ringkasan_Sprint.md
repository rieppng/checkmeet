# Ringkasan Fase dan Target Agent — CheckMeet

**Sumber utama:** `PRD.md` dan `docs/TASKS.md`. `PRD.md` tidak mendefinisikan jadwal sprint; dokumen ini merangkum fase berdasarkan Gate 1 dan pembagian task Agent A/Agent B. Detail task dan definition of done ada di `docs/TASKS.md`.

---

## Fase 1 — Gate 1 (wajib selesai sebelum integrasi Agent B)

**Tujuan:** fondasi project dan booking service siap untuk integrasi.

| Agent | Target yang Diselesaikan |
|---|---|
| Agent A | Struktur project Laravel (`A-00`), Auth Sanctum + RBAC (`A-01`), migrasi dan seed `users`, `rooms`, `bookings`, `app_settings` beserta seluruh tabel Laravel (`A-02`), booking service dengan state machine, anti-bentrok, satu booking aktif, lock, validasi `qr_token`, dan test (`A-04`), persetujuan `API_CONTRACT.md` auth/rooms/bookings (`A-18`); kontrak internal face service bagian 13 ditinjau bersama Agent B sebelum implementasi wajah |
| Agent B | Struktur project Flutter dan setup awal React (`B-00`) untuk melengkapi kriteria struktur project; boleh bekerja paralel sebelum Gate 1: face service internal sesuai kontrak bagian 13 (`B-01`) dan UI dengan mock |

**Kriteria selesai Gate 1:**
1. Struktur project Laravel, React, Flutter.
2. Auth dan RBAC berjalan.
3. Migrasi dan seed `users`, `rooms`, `bookings`, `app_settings`.
4. Booking service (transisi status) beserta test.
5. `API_CONTRACT.md` untuk auth, rooms, bookings disetujui kedua agent.

---

## Fase 2 — Setelah Gate 1 (paralel Agent A dan Agent B)

| Agent | Target yang Diselesaikan |
|---|---|
| Agent A | API user/ruangan, approval, pembatalan, Booking Saya, kalender, aset, log perbaikan, blokir slot, audit log, settings; API QR, geofence, wajah, check-in; layanan notifikasi email/push; scheduler peringatan HR, expired, completed, check-in otomatis, reminder akhir; React halaman Admin HR; test integrasi backend (`A-03`, `A-05` s.d. `A-17`, `A-19`) |
| Agent B | Halaman React Maintenance (`B-02`), Superadmin (`B-03`), review wajah `admin_hr` (`B-04`); Flutter auth/booking (`B-05`), scanner QR/wajah/check-in GPS (`B-06`), penanganan push/device token (`B-07`); test integrasi UI + face service (`B-08`) |

---

## Fase 3 — Integrasi dan Pengujian

| Agent | Target yang Diselesaikan |
|---|---|
| Agent A | Integrasi Laravel dengan face service Agent B lewat kontrak internal `docs/API_CONTRACT.md` bagian 13; dukungan halaman React B yang memakai API A; test alur end-to-end backend |
| Agent B | Integrasi React/Flutter dengan API Laravel A dan face service; test end-to-end UI; dukungan UAT |

Acuan pengujian:
- Validasi form: `docs/checklist-validasi-form.md`
- UAT per FR: `docs/dokumen-skenario-uat.md`
- Handoff lintas agent: `docs/HANDOFF.md`

---

## Ringkasan Pembagian FR per Layer

| FR | Backend | Web | Mobile | Face service |
|---|---|---|---|---|
| FR-01 | A | B | B | - |
| FR-02 | A | B | - | - |
| FR-03 | A | - | B | - |
| FR-04 | A | - | B | - |
| FR-05 | A | - | - | - |
| FR-06 | A | - | - | - |
| FR-07 | A | A | - | - |
| FR-08 | A | - | - | - |
| FR-09 | A | - | B | - |
| FR-10 | A | A | B | - |
| FR-11 | A | - | B | - |
| FR-12 | A | A (Admin HR), B (Maintenance/Superadmin) | - | - |
| FR-13 | A | B | - | - |
| FR-14 | A | B | - | - |
| FR-15 | A | B | B | B |
| FR-16 | A | - | B | B |
| FR-17 | A | - | B | - |
| FR-18 | A | - | B | - |
| FR-19 | A | - | B | - |
| FR-20 | A | - | - | - |
| FR-21 | A | B | - | - |
| FR-22 | A | B | - | - |
| FR-23 | A | B | - | - |
| FR-24 | A | - | B | - |

Detail task, dependensi, dan definition of done: `docs/TASKS.md`.
