# Tasks CheckMeet — Agent A dan Agent B

**Sumber utama:** `PRD.md` bagian 4, 9, dan 10. Dokumen ini adalah satu sumber pembagian task, dependensi, Gate 1, dan definition of done. Kontrak endpoint ada di `docs/API_CONTRACT.md`; skema ada di `docs/data-skema-Tabel-database.md`.

Batas owner terbaru: **Agent A** = seluruh backend Laravel (semua endpoint, migrasi/tabel, service, scheduler, queue, notifikasi, QR, geofence, check-in) + React halaman Admin HR. **Agent B** = seluruh aplikasi Flutter + setup awal React, halaman Maintenance/Superadmin/review wajah (`admin_hr`) + face service Python/FastAPI.

---

## 1. Definition of Done (berlaku untuk semua task)

1. Implementasi sesuai FR terkait dan `PRD.md`; tidak menambah fitur di luar PRD.
2. Nama status, tabel, role, endpoint, dan error code persis seperti PRD serta `docs/API_CONTRACT.md`.
3. Semua validasi dan otorisasi dilakukan di server; role di luar akses ditolak `FORBIDDEN`.
4. Untuk perubahan status booking: hanya lewat booking service milik Agent A, tercatat di `booking_status_histories` dan `audit_logs`.
5. Test otomatis/lokal untuk alur utama dan kasus error lulus.
6. Perubahan schema/API milik agent lain diminta lewat `docs/HANDOFF.md`; kontrak diperbarui di `docs/API_CONTRACT.md` sebelum kode.
7. Migrasi yang sudah di-merge tidak diubah; perubahan schema memakai migrasi baru.
8. Tidak ada embedding wajah, foto mentah, token, password, atau `.env` di log/kode/dokumen.
9. Asumsi yang belum final tetap ditandai `[ASUMSI]`.
10. Task terkait UI wajib memakai API nyata atau mock yang kontraknya sama dengan `docs/API_CONTRACT.md`; React/Flutter dan face service tidak mengakses database Laravel secara langsung.
11. Face service hanya diakses Laravel lewat kontrak internal `docs/API_CONTRACT.md` bagian 13; face service tidak mengubah status booking.

---

## 2. Gate 1 (wajib selesai sebelum integrasi Agent B)

Gate 1 selesai jika seluruh poin berikut terpenuhi:

1. Struktur project Laravel, React, Flutter.
2. Auth dan RBAC berjalan.
3. Migrasi dan seed `users`, `rooms`, `bookings`, `app_settings`.
4. Booking service (transisi status) beserta test.
5. `API_CONTRACT.md` untuk auth, rooms, bookings disetujui kedua agent.

Task Gate 1: `A-00`, `A-01`, `A-02`, `A-04`, `A-18`, `B-00`.
Sebelum Gate 1 selesai, Agent B boleh mengerjakan struktur/setup awal React dan Flutter (`B-00`), face service (`B-01`), dan UI dengan mock (bagian React/Flutter pada `B-02` s.d. `B-07`).

---

## 3. Task Agent A (Backend Laravel + React Admin HR)

| ID | Task | FR | Layer | Dependensi | Gate 1 | DoD khusus |
|---|---|---|---|---|---|---|
| `A-00` | Siapkan struktur project Laravel (`backend/`), routing dasar `/api/v1`, konfigurasi environment | FR-01 | Backend | - | Ya | Struktur folder sesuai `docs/ARCHITECTURE.md`; aplikasi dapat dijalankan; tidak ada kode fitur di luar kerangka. Struktur React/Flutter disiapkan Agent B lewat `B-00` |
| `A-01` | Auth Sanctum, login/logout/me, middleware RBAC 4 role | FR-01 | Backend | `A-00` | Ya | Token Sanctum; akses di luar role `FORBIDDEN`; test role |
| `A-02` | Migrasi dan seed seluruh tabel Laravel (16 tabel): `users`, `rooms`, `bookings`, `app_settings` untuk Gate 1, lalu `booking_status_histories`, `room_assets`, `asset_maintenance_logs`, `room_blocks`, `audit_logs`, `room_geofences`, `room_qr_codes`, `face_profiles`, `face_verifications`, `checkin_attempts`, `device_tokens`, `notifications` | FR-01 s.d. FR-24 (tabel terkait) | Backend | `A-00` | Ya (4 tabel awal) | Skema sesuai `docs/data-skema-Tabel-database.md`; seed default 5 `app_settings`; role dan ruangan awal |
| `A-03` | API kelola user dan ruangan: `GET/POST /users`, `PATCH /users/{id}`, `GET /rooms`, `GET /rooms/{id}/availability`, `POST /rooms`, `PATCH /rooms/{id}` | FR-02 | Backend | `A-01`, `A-02` | Tidak | Mutasi hanya `superadmin`; ruangan nonaktif tidak bisa di-booking |
| `A-04` | Booking service: state machine, pembuatan booking, anti-bentrok, satu booking aktif, cek blokir, lock order user lalu room; wajib `qr_token` jika `booking_method = qr` dan validasi terhadap `room_qr_codes` | FR-03, FR-04, FR-05, FR-06, FR-14 | Backend | `A-01`, `A-02` | Ya | Satu DB transaction; `lockForUpdate` user lalu room; overlap `existing.start_time < new.end_time && existing.end_time > new.start_time`; transisi di luar diagram `INVALID_STATE_TRANSITION`; test konkurensi/transisi; `qr_token` kosong saat `qr` -> `VALIDATION_ERROR`, token salah/nonaktif/beda ruangan -> `QR_INVALID` |
| `A-05` | API approval/reject Admin HR + pencatatan alasan, status history, audit | FR-07, FR-23 | Backend | `A-04` | Tidak | Hanya `admin_hr`; hanya dari `pending_approval` sebelum `start_time`; reject wajib alasan |
| `A-06` | API pembatalan: user batal saat pending, ajukan batal saat approved, approve/reject pembatalan | FR-09, FR-10 | Backend | `A-04` | Tidak | `pending_approval` -> `cancelled`; `approved` -> `cancelled_requested` -> `cancelled`/`approved`; booking `checked_in` tidak bisa dibatalkan `[ASUMSI]` |
| `A-07` | API Booking Saya, daftar booking Admin HR, kalender okupansi | FR-11, FR-12 | Backend | `A-04` | Tidak | `GET /bookings/mine` hanya milik user; kalender untuk `admin_hr`, `maintenance`, `superadmin` |
| `A-08` | API aset ruangan dan log perbaikan | FR-13 | Backend | `A-02` | Tidak | CRUD aset; status `ready`/`in_maintenance`/`damaged`; log perbaikan; hanya `maintenance` |
| `A-09` | API blokir slot: `GET /room-blocks`, `POST /room-blocks`, `DELETE /room-blocks/{id}` | FR-14 | Backend | `A-04` | Tidak | Rentang waktu; booking pada rentang ditolak; blokir yang menabrak booking aktif ditolak `[ASUMSI]`; lock; path `DELETE /room-blocks/{id}` dan `GET /room-blocks` sesuai review (perlu sinkron PRD) |
| `A-10` | API audit log dan settings | FR-23 | Backend | `A-01`, `A-02` | Tidak | Hanya `superadmin`; audit pelaku/waktu/nilai sebelum-sesudah; settings 5 key |
| `A-11` | Scheduler Laravel: peringatan HR, expired, completed, check-in otomatis, reminder akhir | FR-08, FR-18, FR-19, FR-20 | Backend | `A-04`, `A-05`, `A-06`, `A-12` | Tidak | Berjalan tiap menit `[ASUMSI]`; idempoten; peringatan sekali per booking (`expiry_warning_sent_at`); email langsung jika diajukan < batas; `pending_approval` -> `expired`; `checked_in` -> `completed`; `cancelled_requested` di `end_time` -> `completed` `[ASUMSI]`; check-in otomatis hanya untuk `approved` setelah `start_time` + `checkin_late_minutes`, lewati `cancelled_requested`; reminder 10 menit sebelum `end_time` sekali per booking `checked_in` (`end_reminder_sent_at`) |
| `A-12` | Layanan notifikasi Laravel: email, push FCM `[ASUMSI]`, queue retry, `POST /device-tokens`, catat `notifications`, trigger event booking manual ke `maintenance`, peringatan HR, check-in otomatis, reminder akhir, perubahan status/pembatalan | FR-04, FR-08, FR-18, FR-19, FR-24 | Backend | `A-02`, `A-04` | Tidak | Semua pengiriman lewat queue; `sent_at`/status tercatat; dedup sesuai booking; tidak mengubah status booking langsung |
| `A-13` | API QR: `POST /qr/resolve`, `GET/POST /rooms/{id}/qr-codes`, kelola QR `booking` dan `checkin` (dua QR berbeda, QR lama langsung tidak berlaku), generator token acak; validasi `qr_token` untuk `A-04` | FR-03, FR-22 | Backend | `A-02`, `A-04` | Tidak | Hanya `superadmin` untuk kelola; `user` untuk resolve; `QR_INVALID` untuk salah/nonaktif/beda ruangan/tipe salah; token tanpa data sensitif |
| `A-14` | API geofence `GET/PUT /rooms/{id}/geofence` + engine geofence `none`, `radius` (Haversine), `polygon` (ray casting, tepi di dalam), validasi GeoJSON, mock location, akurasi | FR-17, FR-21 | Backend | `A-02` | Tidak | Hanya `superadmin` untuk atur; unit test ketiga mode, titik tepi, mock location, akurasi buruk |
| `A-15` | API wajah: `POST /face/enroll`, `GET /face/me`, `GET /face-profiles`, `POST /face-profiles/{id}/review`, `POST /bookings/{id}/face-verify`; klien kontrak internal face service; enkripsi embedding; token sekali pakai 2 menit terikat user dan booking; rate limit | FR-15, FR-16 | Backend | `A-02`, `A-04` | Tidak | Embedding terenkripsi; status `pending`/`approved`/`rejected`; `FACE_NOT_ENROLLED`, `FACE_MISMATCH`, `FACE_TOKEN_INVALID`, `FACE_SERVICE_UNAVAILABLE`; respons daftar/profil sendiri tanpa embedding; tidak mencatat gambar/embedding/token di log |
| `A-16` | API check-in: `POST /bookings/{id}/check-in` dengan token wajah, QR `checkin`, validasi geofence dan jendela waktu, update status lewat booking service, catat `checkin_attempts`, rate limit | FR-17 | Backend | `A-04`, `A-13`, `A-14`, `A-15` | Tidak | Hanya booking `approved`; jendela check-in; semua validasi server; error code sesuai kontrak; hasil `checked_in`, `checkin_method = verified`; rate limit |
| `A-17` | React Admin HR: approval/reject, pembatalan, kalender okupansi, daftar booking; memakai API Laravel A dan shell/setup awal React dari B | FR-07, FR-10, FR-12 | Web | `A-05`, `A-06`, `A-07`, `B-00` | Tidak | Role-aware `admin_hr`; semua aksi memakai API; error code ditampilkan sesuai kontrak |
| `A-18` | Finalisasi dan persetujuan `docs/API_CONTRACT.md` bagian auth, rooms, bookings; tinjau kontrak internal face service bagian 13 bersama Agent B sebelum implementasi wajah | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-10, FR-11, FR-12, FR-15, FR-16 | Dokumentasi | `A-01`, `A-02`, `A-04` | Ya (auth/rooms/bookings) | Bagian auth, rooms, bookings disetujui kedua agent sebelum integrasi; bagian 13 disepakati sebelum `A-15`/`B-01` dianggap selesai |
| `A-19` | Test integrasi backend: seluruh endpoint, scheduler idempoten, klien face service (stub/mock), QR, geofence, check-in, notifikasi | FR-01 s.d. FR-24 | Backend | `A-03` s.d. `A-16`, `B-01` | Tidak | Mencakup happy path dan error code kontrak; bukti hasil uji dicatat |

---

## 4. Task Agent B (Flutter + Setup Awal React/Maintenance/Superadmin/Review Wajah + Face Service)

| ID | Task | FR | Layer | Dependensi | Gate 1 | DoD khusus |
|---|---|---|---|---|---|---|
| `B-00` | Siapkan struktur project Flutter (`mobile/`) dan setup awal React (`web/`: kerangka, routing, layout, login bersama, API client `/api/v1`); placeholder halaman role | FR-01 | Web, Mobile | - | Ya | Struktur folder sesuai `docs/ARCHITECTURE.md`; aplikasi React/Flutter dapat dijalankan; belum ada fitur di luar kerangka; login bersama memakai API `A-01` |
| `B-01` | Face service Python/FastAPI: implementasi kontrak internal `docs/API_CONTRACT.md` bagian 13 (`GET /internal/v1/health`, `POST /internal/v1/enroll`, `POST /internal/v1/verify`), model pre-trained, liveness dasar `[ASUMSI]`, hanya jaringan internal, tanpa penyimpanan gambar/embedding | FR-15, FR-16 | Face service | - (boleh sebelum Gate 1; kontrak bagian 13) | Tidak | Tidak retraining per user; tidak menyimpan foto mentah/embedding; tidak mencatat gambar/embedding ke log; test layanan dan error mapping |
| `B-02` | React Maintenance: kelola aset, log perbaikan, blokir slot (`GET/POST /room-blocks`, `DELETE /room-blocks/{id}`), kalender okupansi; memakai API A | FR-12, FR-13, FR-14 | Web | `A-07`, `A-08`, `A-09`, `B-00` | Tidak | Role-aware `maintenance`; error code sesuai kontrak; tidak mengakses DB langsung |
| `B-03` | React Superadmin: kelola user, role, ruangan, geofence/lokasi, QR, audit log, settings; memakai API A | FR-02, FR-12, FR-21, FR-22, FR-23 | Web | `A-03`, `A-07`, `A-10`, `A-13`, `A-14`, `B-00` | Tidak | Role-aware `superadmin`; dua QR terlihat terpisah; form geofence sesuai mode; tidak mengakses DB langsung |
| `B-04` | React review wajah untuk role `admin_hr`: daftar `GET /face-profiles`, approve/reject `POST /face-profiles/{id}/review` | FR-15 | Web | `A-15`, `B-00` | Tidak | Hanya role `admin_hr` sesuai FR-15/RBAC; tanpa embedding di tampilan |
| `B-05` | Flutter auth dan booking: login, form booking (QR terisi otomatis + manual alternatif), Booking Saya, pembatalan | FR-01, FR-03, FR-04, FR-05, FR-06, FR-09, FR-10, FR-11 | Mobile | `B-00`, `A-01`, `A-03`, `A-04`, `A-06`, `A-07`, `A-13` | Tidak | Form manual sebagai alternatif; QR mengisi ruangan otomatis dan mengirim `qr_token` saat `booking_method = qr`; status dan alasan penolakan tampil; penanganan error code kontrak |
| `B-06` | Flutter scanner QR (booking dan check-in), pendaftaran dan verifikasi wajah, check-in GPS | FR-03, FR-15, FR-16, FR-17 | Mobile | `B-05`, `A-13`, `A-15`, `A-16` | Tidak | Scan QR mengisi ruangan; check-in mengirim token wajah, QR `checkin`, lokasi; penanganan error code kontrak |
| `B-07` | Flutter penanganan push dan registrasi device token (`POST /device-tokens`), tampilan status/notifikasi | FR-18, FR-19, FR-24 | Mobile | `B-05`, `A-12` | Tidak | Push FCM diterima dan ditampilkan; token perangkat terdaftar; tidak ada token sensitif di log |
| `B-08` | Test integrasi UI React/Flutter + kontrak face service + dukungan UAT | FR-01 s.d. FR-24 | Web, Mobile, Face service | `B-01` s.d. `B-07`, Gate 1 | Tidak | Mencakup happy path dan error code kontrak; bukti hasil uji dicatat |

---

## 5. Ketergantungan Lintas Agent

| Kebutuhan | Dari | Untuk | Mekanisme |
|---|---|---|---|
| Seluruh API `/api/v1` dan data Laravel | A | B | Kontrak `docs/API_CONTRACT.md`; perubahan lewat `docs/HANDOFF.md` |
| Panggilan face service (enroll/verify/health) | A | B | Kontrak internal `docs/API_CONTRACT.md` bagian 13; perubahan lewat `docs/HANDOFF.md` |
| Ubah status booking dari React/Flutter | B | A | API Laravel milik A; booking service A; tidak ada akses DB langsung |
| Layanan notifikasi email/push | A | B | A mengirim lewat queue; Flutter B mendaftarkan device token (`POST /device-tokens`) dan menampilkan push |
| Shell/setup awal React (layout, login, API client) | B | A | A membangun halaman Admin HR di atas shell React milik B |
| Halaman Superadmin/Maintenance/review wajah | B | A | Memakai API Laravel milik A |
| Audit seluruh aksi | A | - | Laravel A mencatat `audit_logs` untuk semua aksi API; UI audit log di React B |
| Perubahan schema/API/kontrak | salah satu | pemilik | `docs/HANDOFF.md`, kontrak diperbarui sebelum kode |

---

## 6. Urutan Pengerjaan yang Disarankan

1. Agent A mengerjakan Gate 1 (`A-00`, `A-01`, `A-02`, `A-04`, `A-18`); Agent B menyiapkan struktur/setup awal React dan Flutter (`B-00`) untuk melengkapi kriteria struktur project.
2. Paralel sebelum Gate 1: Agent B mengerjakan face service (`B-01`) dan UI dengan mock.
3. Setelah Gate 1: Agent A melanjutkan `A-03`, `A-05` s.d. `A-17`, `A-19`; Agent B melanjutkan `B-02` s.d. `B-08`.
4. Integrasi lintas agent mengikuti `docs/HANDOFF.md` dan kontrak di `docs/API_CONTRACT.md`.
