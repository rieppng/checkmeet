# PROJECT CONTEXT: CheckMeet — Sistem Booking Ruang Meeting

**Versi 1.0 — 31 Desember 2026.** Sumber utama: `PRD.md`. Dokumen ini adalah ringkasan konteks CheckMeet untuk ditempel ke percakapan AI atau dibaca anggota tim sebelum mulai kerja.

> Jika ada perbedaan, `PRD.md` yang berlaku. Tanda `[ASUMSI]` = belum dikonfirmasi pemilik produk.

---

## 1. Ringkasan Proyek

- **Nama sistem:** CheckMeet (Sistem Booking Ruang Meeting)
- **Repository:** `checkmeet`
- **Path lokal:** `D:\Projects\Sistem_Booking_Ruang_Meeting`
- **Tujuan:**
  1. Tidak ada dua booking yang tumpang tindih pada ruangan yang sama.
  2. Pengajuan booking mudah lewat scan QR ruangan.
  3. Kehadiran dapat dibedakan antara check-in terverifikasi dan otomatis.
  4. Kondisi aset ruangan tercatat dan ruangan bermasalah bisa diblokir.
- **Status dokumen:** `PRD.md` adalah single source of truth.

---

## 2. Arsitektur & Tech Stack

| Komponen | Teknologi | Pengguna |
|---|---|---|
| Backend | Laravel, REST API `/api/v1`, Sanctum, Queue, Scheduler | Semua |
| Web dashboard | React JS | `admin_hr`, `maintenance`, `superadmin` |
| Mobile | Flutter | `user` |
| Face service | Python/FastAPI, model pre-trained, tanpa retraining per user `[ASUMSI]` | Internal (dipanggil Laravel) |
| Push notification | Firebase Cloud Messaging `[ASUMSI]` | `user` |
| Database | Ikuti yang sudah ada di repository; jika belum ada, MySQL 8 `[ASUMSI]` | Backend |

Repository saat ini baru berisi dokumentasi; struktur folder target dan detail arsitektur ada di `docs/ARCHITECTURE.md`.

---

## 3. Aktor & Hak Akses (`users.role`)

| Role | Persona | Platform |
|---|---|---|
| `user` | User Biasa: mengajukan booking dan check-in | Flutter |
| `admin_hr` | Admin HR: memproses pengajuan dan pembatalan | React JS |
| `maintenance` | Maintenance Ruangan: mengelola aset dan perbaikan | React JS |
| `superadmin` | Superadmin: mengelola user, ruangan, lokasi, QR | React JS |

RBAC:

| Aksi | user | admin_hr | maintenance | superadmin |
|---|---|---|---|---|
| Ajukan booking, check-in | Ya | Tidak | Tidak | Tidak |
| Batalkan / ajukan batal booking sendiri | Ya | Tidak | Tidak | Tidak |
| Approve / tolak booking dan pembatalan | Tidak | Ya | Tidak | Tidak |
| Lihat kalender okupansi | Tidak | Ya | Ya | Ya |
| Kelola aset, log perbaikan, blokir slot | Tidak | Tidak | Ya | Tidak |
| Kelola user, role, ruangan | Tidak | Tidak | Tidak | Ya |
| Atur mode lokasi, kelola QR | Tidak | Tidak | Tidak | Ya |
| Lihat audit log, ubah pengaturan waktu | Tidak | Tidak | Tidak | Ya |

User biasa melihat ketersediaan slot tanpa identitas pemesan lain. Akun dibuat oleh Superadmin `[ASUMSI]`.

---

## 4. Modul & Fitur (FR-01 s.d. FR-24)

- **FR-01** Login dan RBAC (backend A; UI login React/Flutter B; Sanctum; akses di luar role `403`).
- **FR-02** Kelola user dan ruangan (backend A; UI Superadmin B; ruangan nonaktif tidak bisa di-booking).
- **FR-03** QR booking (backend A; scanner/form Flutter B; scan mengisi ruangan otomatis; `booking_method = qr`).
- **FR-04** Booking manual (alternatif; `manual`; email ke semua `maintenance`).
- **FR-05** Anti-bentrok (dua request bersamaan tepat satu sukses; jadwal lampau ditolak).
- **FR-06** Satu booking aktif (`pending_approval`, `approved`, `checked_in`, `cancelled_requested`).
- **FR-07** Approval Admin HR (approve/reject hanya dari `pending_approval` sebelum `start_time`; reject wajib alasan).
- **FR-08** Peringatan dan expired (email ke semua `admin_hr` 20 menit sebelum `start_time`, dapat diatur, sekali per booking; booking mendadak langsung dikirim; `expired` pada `start_time`).
- **FR-09** Batal saat pending (langsung `cancelled`).
- **FR-10** Batal saat approved (`cancelled_requested`; disetujui `cancelled`, ditolak kembali `approved`).
- **FR-11** Booking Saya (aktif, riwayat, status, alasan penolakan).
- **FR-12** Kalender okupansi (per ruangan per hari/minggu).
- **FR-13** Aset dan perbaikan (CRUD aset; status `ready`, `in_maintenance`, `damaged`; log perbaikan).
- **FR-14** Blokir slot (rentang waktu; booking ditolak; blokir menabrak booking aktif ditolak `[ASUMSI]`).
- **FR-15** Pendaftaran wajah (user daftar sekali, Admin HR setuju; tanpa wajah approved tidak bisa check-in terverifikasi `[ASUMSI]`).
- **FR-16** Verifikasi wajah 1:1 sebelum QR; token sekali pakai 2 menit, terikat user dan booking; liveness dasar `[ASUMSI]`.
- **FR-17** Check-in QR dan lokasi (`approved`, 15 menit sebelum `[ASUMSI]` sampai 15 menit sesudah `start_time`; token wajah, QR check-in benar, lokasi valid; `checked_in` `verified`).
- **FR-18** Check-in otomatis (`approved` setelah `start_time` + 15 menit -> `checked_in` `auto`, catatan "tanpa melakukan check-in"; push dan email user).
- **FR-19** Notifikasi akhir (push 10 menit sebelum `end_time`, sekali per booking `checked_in`).
- **FR-20** Selesai otomatis (`checked_in` -> `completed` pada `end_time`).
- **FR-21** Mode lokasi (`none`, `radius`, `polygon` per ruangan).
- **FR-22** Kelola QR (buat, cetak, ganti QR `booking` dan `checkin`; dua QR berbeda; QR lama langsung tidak berlaku).
- **FR-23** Audit log (backend A mencatat pelaku, waktu, nilai sebelum/sesudah; halaman audit Superadmin B).
- **FR-24** Notifikasi status (push saat approved, ditolak, expired, atau keputusan pembatalan `[ASUMSI]`; backend A trigger + kirim; Flutter B menerima/menampilkan).

Detail aturan bisnis:
- Booking, approval, pembatalan, waktu: `docs/business-rule-booking.md`
- Wajah, QR, check-in, geofence, notifikasi: `docs/business-rule-checkin.md`
- Validasi form: `docs/checklist-validasi-form.md`
- Template notifikasi: `docs/template-notifikasi.md`

---

## 5. Entitas Data

Skema lengkap 16 tabel, kolom utama, enum, owner, dan default `app_settings` ada di `docs/data-skema-Tabel-database.md`. Ringkasan tabel:

- Area A (seluruh 16 tabel Laravel): `users`, `rooms`, `bookings`, `booking_status_histories`, `room_assets`, `asset_maintenance_logs`, `room_blocks`, `audit_logs`, `app_settings`, `room_geofences`, `room_qr_codes`, `face_profiles`, `face_verifications`, `checkin_attempts`, `device_tokens`, `notifications`.
- Area B: tidak ada tabel; React/Flutter mengakses data lewat API A, face service tidak menyimpan data bisnis.

Semua tabel memiliki `id`, `created_at`, `updated_at`.

---

## 6. Logika Bisnis Kunci

1. **Overlap:** `existing.start_time < new.end_time` dan `existing.end_time > new.start_time`.
2. **Booking aktif:** `pending_approval`, `approved`, `checked_in`, `cancelled_requested`.
3. **Lock:** dalam satu DB transaction, `lockForUpdate` baris user lalu baris room, baru cek booking aktif, overlap, dan blokir.
4. **State machine:** 8 status persis PRD; transisi di luar diagram ditolak `INVALID_STATE_TRANSITION`; selama `cancelled_requested` check-in manual dan otomatis tidak berjalan.
5. **Geofence:** `none` tanpa cek lokasi; `radius` Haversine ≤ `radius_m`; `polygon` point-in-polygon ray casting dengan tepi dianggap di dalam. Mode `radius`/`polygon` menolak mock location dan akurasi > `gps_max_accuracy_m` `[ASUMSI]`.
6. **Wajah:** embedding terenkripsi, bukan foto mentah; tidak pernah dikirim ke client atau log; token verifikasi sekali pakai 2 menit terikat user dan booking.
7. **Scheduler:** berjalan tiap menit `[ASUMSI]`, idempoten; peringatan HR, expired, completed, check-in otomatis, reminder akhir.
8. **Notifikasi:** email dan push lewat queue dengan retry `[ASUMSI]`; dicatat di `notifications`.

Kontrak lengkap endpoint, role, owner, request, response, dan error code ada di `docs/API_CONTRACT.md`.

---

## 7. Scope

**In-Scope (MVP):** semua FR di bagian 4.

**Out of Scope / Fase Lanjutan:**
- Booking berulang (recurring).
- Integrasi Google/Outlook Calendar.
- Lebih dari satu booking aktif per user.
- Alur sistem untuk pemeriksaan QR rusak (dikerjakan manual di luar sistem).
- Anti-spoofing tingkat lanjut (deteksi 3D/depth).

---

## 8. Ownership, Gate 1, dan Handoff

| Area | Agent A | Agent B |
|---|---|---|
| Backend | Seluruh Laravel REST API `/api/v1`: auth/RBAC, user, ruangan, booking, approval, pembatalan, aset, blokir, audit, settings, QR, geofence, wajah, check-in, notifikasi, queue, scheduler, migrasi dan seed seluruh tabel, kontrak dan pemanggil face service internal | Tidak ada; seluruh backend Laravel milik Agent A |
| React JS | Halaman Admin HR (approval/reject, pembatalan, kalender okupansi, daftar booking) | Setup awal React (kerangka, routing, layout, login bersama, API client), halaman Maintenance, Superadmin, review wajah (`admin_hr`) |
| Flutter | - | Seluruh aplikasi Flutter: login, form booking (QR/manual), Booking Saya, pembatalan, scanner QR, pendaftaran dan verifikasi wajah, check-in GPS, penanganan push |
| Scheduler | Seluruh scheduler Laravel: peringatan HR, expired, completed, check-in otomatis, reminder akhir | - |
| Face service | Kontrak internal dan pemanggil di Laravel lewat jaringan internal | Implementasi Python/FastAPI: model pre-trained, enroll, verify 1:1, liveness dasar `[ASUMSI]`, hanya jaringan internal |

- Agent A pemilik seluruh 16 tabel database Laravel.
- Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A; face service tidak pernah mengubah data/status booking.
- Layar React buatan Agent B dan seluruh Flutter memakai API milik Agent A.
- Agent A memanggil face service milik Agent B lewat kontrak internal `docs/API_CONTRACT.md` bagian 13.
- **Gate 1:** struktur project Laravel/React/Flutter; Auth dan RBAC berjalan; migrasi dan seed `users`, `rooms`, `bookings`, `app_settings`; booking service beserta test; `API_CONTRACT.md` untuk auth, rooms, bookings disetujui kedua agent.
- Sebelum Gate 1 selesai, Agent B boleh mengerjakan face service, struktur/setup awal React dan Flutter, dan UI dengan mock.
- Aturan dan template handoff: `docs/HANDOFF.md`.
- Daftar task: `docs/TASKS.md`.

---

## 9. Open Questions / Assumptions

Daftar lengkap semua `[ASUMSI]` beserta lokasi, dampak, dan keputusan sebelum Gate 1 ada di `docs/daftar-asumsi.md`.

| No | Pertanyaan | Asumsi saat ini |
|---|---|---|
| 1 | Siapa mendaftarkan wajah dan siapa menyetujui? | User mendaftar, Admin HR menyetujui |
| 2 | Perlu liveness? Berapa lama token berlaku? | Liveness dasar, 2 menit |
| 3 | Seberapa awal boleh check-in? | 15 menit sebelum mulai |
| 4 | Batas akurasi GPS dan penanganan lokasi palsu? | 50 m, lokasi palsu ditolak |
| 5 | Akun dibuat siapa? | Superadmin |
| 6 | Blokir maintenance menabrak booking aktif? | Blokir ditolak |
| 7 | Permintaan batal tidak diputuskan sampai selesai? | Menjadi `completed` |
| 8 | Boleh batal setelah check-in (termasuk otomatis)? | Tidak |
| 9 | Ada jam operasional, durasi maksimal, atau batas hari booking di muka? | Tidak dibatasi |
| 10 | Push saat status booking berubah? | Ya |
| 11 | Database, push provider, face service, zona waktu? | Lihat `PRD.md` bagian 1.2 dan 7 |
| 12 | Definisi Gate 1 dan target performa? | Lihat `PRD.md` bagian 9.1 dan 8.5 |

---

## 10. Prompt Awal untuk AI

```text
Kamu bekerja di repository CheckMeet (Sistem Booking Ruang Meeting).
Baca PRD.md sebagai single source of truth. Jangan menambah fitur di luar PRD.
Stack: Laravel REST API /api/v1 (Sanctum, Queue, Scheduler) milik Agent A; React JS
(Admin HR milik Agent A; setup awal, Maintenance, Superadmin, review wajah milik Agent B);
Flutter milik Agent B; face service Python/FastAPI internal milik Agent B (model
pre-trained, tanpa retraining per user [ASUMSI]); FCM [ASUMSI] milik backend A.
Gunakan nama status, tabel, role, endpoint, dan error code persis seperti PRD.
Rujuk docs/ARCHITECTURE.md, docs/API_CONTRACT.md, docs/data-skema-Tabel-database.md,
docs/TASKS.md, dan docs/HANDOFF.md. Jangan ubah migrasi yang sudah di-merge.
Agent A memanggil face service lewat kontrak internal docs/API_CONTRACT.md bagian 13.
Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A.
Tandai asumsi dengan [ASUMSI]. Sebutkan konflik dengan PRD sebelum mengubah apa pun.
```
