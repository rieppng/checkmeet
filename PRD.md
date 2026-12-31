# PRD: CheckMeet (Sistem Booking Ruang Meeting)

- Repository: `checkmeet`
- Path lokal: `D:\Projects\Sistem_Booking_Ruang_Meeting`
- Tanggal: 31 Desember 2026
- Status: single source of truth. Jika dokumen lain bertentangan dengan PRD ini, PRD ini yang berlaku.
- Tanda **[ASUMSI]** = belum dikonfirmasi pemilik produk, lihat bagian 10.

## 1. Executive Summary & Tujuan

CheckMeet adalah sistem booking ruang meeting dengan approval Admin HR dan check-in terverifikasi (wajah, QR statis, lokasi).

### 1.1 Tujuan
1. Tidak ada dua booking yang tumpang tindih pada ruangan yang sama.
2. Pengajuan booking mudah lewat scan QR ruangan.
3. Kehadiran dapat dibedakan antara check-in terverifikasi dan otomatis.
4. Kondisi aset ruangan tercatat dan ruangan bermasalah bisa diblokir.

### 1.2 Stack
| Komponen | Teknologi | Pengguna |
|---|---|---|
| Backend | Laravel, REST API `/api/v1`, Sanctum, Queue, Scheduler | Semua |
| Web dashboard | React JS | Admin HR, Maintenance Ruangan, Superadmin |
| Mobile | Flutter | User Biasa |
| Face service | Python/FastAPI, model pre-trained, tanpa retraining per user **[ASUMSI]** | Internal (dipanggil Laravel) |
| Push notification | Firebase Cloud Messaging **[ASUMSI]** | User Biasa |
| Database | Ikuti yang sudah ada di repository; jika belum ada, MySQL 8 **[ASUMSI]** | Backend |

### 1.3 MVP (wajib)
Semua FR di bagian 4.

### 1.4 Out of Scope / Fase Lanjutan
- Booking berulang (recurring).
- Integrasi Google/Outlook Calendar.
- Lebih dari satu booking aktif per user.
- Alur sistem untuk pemeriksaan QR rusak (dikerjakan manual di luar sistem).
- Anti-spoofing tingkat lanjut (deteksi 3D/depth).

## 2. Personas & RBAC Matrix

| Role (`users.role`) | Persona | Platform |
|---|---|---|
| `user` | User Biasa: mengajukan booking dan check-in | Flutter |
| `admin_hr` | Admin HR: memproses pengajuan dan pembatalan | React JS |
| `maintenance` | Maintenance Ruangan: mengelola aset dan perbaikan | React JS |
| `superadmin` | Superadmin: mengelola user, ruangan, lokasi, QR | React JS |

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

User biasa melihat ketersediaan slot tanpa identitas pemesan lain. Akun dibuat oleh Superadmin **[ASUMSI]**.

## 3. End-to-End User Flows

### 3.1 Booking sampai selesai
```mermaid
flowchart TD
    A[User ingin booking] --> B{QR ruangan bisa discan?}
    B -- Ya --> C[Scan QR booking, ruangan terisi otomatis]
    B -- Tidak --> D[Isi form manual, email ke Maintenance]
    C --> E{Punya booking aktif atau slot bentrok?}
    D --> E
    E -- Ya --> F[Pengajuan ditolak sistem]
    E -- Tidak --> G[pending_approval, slot terkunci]
    G --> H{Sebelum start_time}
    H -- User membatalkan --> I[cancelled]
    H -- Admin HR menolak --> J[rejected]
    H -- Tidak diproses --> K[expired]
    H -- Admin HR menyetujui --> L[approved]
    L --> M{Check-in sampai start_time + 15 menit?}
    M -- Ya --> N[Face recognition, lalu scan QR check-in dan lokasi]
    N --> O[checked_in, verified]
    M -- Tidak --> P[checked_in, auto]
    O --> Q[Notifikasi 10 menit sebelum end_time]
    P --> Q
    Q --> R[completed]
```

### 3.2 Booking manual (QR rusak atau hilang)
1. User memilih ruangan dan mengisi form manual.
2. Booking tersimpan dengan `booking_method = manual`, status `pending_approval`.
3. Sistem mengirim email ke role `maintenance` untuk memeriksa QR.
4. **Di luar sistem:** Maintenance memeriksa QR dan memberi tahu Admin HR.
5. Jika QR ternyata baik, Admin HR menolak dengan alasan bahwa QR tidak rusak dan booking harus dilakukan dengan scan QR di ruangan.
6. Jika QR rusak, Admin HR memproses seperti biasa.

Sistem **tidak** menyimpan hasil pemeriksaan QR dan **tidak** menahan tombol approve. Pengajuan yang belum diproses sampai `start_time` tetap `expired`.

### 3.3 Pembatalan setelah approved
1. User mengajukan pembatalan, status `cancelled_requested`, slot tetap terkunci.
2. Admin HR menyetujui (`cancelled`, slot dilepas) atau menolak (kembali `approved`).

## 4. Functional Requirements

| ID | Requirement | Acceptance Criteria | Owner |
|---|---|---|---|
| FR-01 | Login dan RBAC | Token Sanctum; akses di luar role ditolak `403` | Backend: A; Web: B; Mobile: B |
| FR-02 | Kelola user dan ruangan | Superadmin dapat tambah, ubah, nonaktifkan; ruangan nonaktif tidak bisa di-booking | Backend: A; Web: B |
| FR-03 | QR booking | Tiap ruangan punya QR booking; scan membuka form dengan ruangan terisi otomatis; tersimpan `booking_method = qr` | Backend: A; Mobile: B |
| FR-04 | Booking manual | Tersedia sebagai alternatif, bukan pilihan utama; tersimpan `manual`; email ke semua user `maintenance` | Backend: A; Mobile: B |
| FR-05 | Anti-bentrok | Dua request bersamaan untuk slot yang beririsan menghasilkan tepat satu sukses; jadwal lampau ditolak | Backend: A |
| FR-06 | Satu booking aktif | Request kedua ditolak selama ada booking `pending_approval`, `approved`, `checked_in`, atau `cancelled_requested` | Backend: A |
| FR-07 | Approval Admin HR | Approve atau reject hanya dari `pending_approval` sebelum `start_time`; reject wajib beralasan | Backend: A; Web: A |
| FR-08 | Peringatan dan expired | Email ke semua `admin_hr` 20 menit sebelum `start_time` (bisa diatur), sekali per booking; jika diajukan kurang dari 20 menit sebelum mulai, email langsung dikirim; pada `start_time` yang masih pending menjadi `expired` | Backend: A |
| FR-09 | Batal saat pending | Langsung `cancelled` tanpa persetujuan | Backend: A; Mobile: B |
| FR-10 | Batal saat approved | `cancelled_requested`; disetujui `cancelled`, ditolak kembali `approved` | Backend: A; Web: A; Mobile: B |
| FR-11 | Booking Saya | User melihat booking aktif, riwayat, status, dan alasan penolakan | Backend: A; Mobile: B |
| FR-12 | Kalender okupansi | Admin HR melihat slot terpakai per ruangan per hari/minggu | Backend: A; Web: A (Admin HR), B (Maintenance/Superadmin) |
| FR-13 | Aset dan perbaikan | CRUD aset (proyektor, AC, TV, kursi, dll.); status `ready`, `in_maintenance`, `damaged`; log perbaikan | Backend: A; Web: B |
| FR-14 | Blokir slot | Maintenance memblokir rentang waktu; booking pada rentang itu ditolak; blokir yang menabrak booking aktif ditolak **[ASUMSI]** | Backend: A; Web: B |
| FR-15 | Pendaftaran wajah | User mendaftar sekali, Admin HR menyetujui; tanpa wajah `approved` tidak bisa check-in terverifikasi **[ASUMSI]** | Backend: A; Web: B; Mobile: B; Face service: B |
| FR-16 | Verifikasi wajah 1:1 | Dilakukan sebelum scan QR; lulus menghasilkan token sekali pakai berlaku 2 menit, terikat user dan booking; ada liveness dasar **[ASUMSI]** | Backend: A; Mobile: B; Face service: B |
| FR-17 | Check-in QR dan lokasi | Hanya booking `approved`, dari 15 menit sebelum **[ASUMSI]** sampai 15 menit sesudah `start_time`; butuh token wajah, QR check-in ruangan yang benar, lokasi valid; hasil `checked_in`, `verified` | Backend: A; Mobile: B |
| FR-18 | Check-in otomatis | Masih `approved` setelah `start_time` + 15 menit menjadi `checked_in`, `checkin_method = auto`, catatan "tanpa melakukan check-in"; notifikasi push dan email ke user | Backend: A; Mobile: B |
| FR-19 | Notifikasi akhir | Push 10 menit sebelum `end_time`, sekali per booking `checked_in` | Backend: A; Mobile: B |
| FR-20 | Selesai otomatis | `checked_in` menjadi `completed` pada `end_time` | Backend: A |
| FR-21 | Mode lokasi | Superadmin mengatur `none`, `radius`, atau `polygon` per ruangan | Backend: A; Web: B |
| FR-22 | Kelola QR | Superadmin membuat, mencetak, dan mengganti QR booking serta QR check-in (dua QR berbeda); QR lama langsung tidak berlaku | Backend: A; Web: B |
| FR-23 | Audit log | Aksi ubah data dan perubahan status tercatat (pelaku, waktu, nilai sebelum/sesudah) | Backend: A; Web: B |
| FR-24 | Notifikasi status | User mendapat push saat booking di-approve, ditolak, expired, atau keputusan pembatalan keluar **[ASUMSI]** | Backend: A; Mobile: B |

## 5. Booking State Machine

Nama enum `bookings.status` harus persis seperti berikut.

| Status | Arti | Mengunci slot | Booking aktif |
|---|---|---|---|
| `pending_approval` | Menunggu Admin HR | Ya | Ya |
| `approved` | Disetujui | Ya | Ya |
| `checked_in` | Sedang berlangsung | Ya | Ya |
| `cancelled_requested` | Menunggu keputusan pembatalan | Ya | Ya |
| `rejected` | Ditolak | Tidak | Tidak |
| `cancelled` | Dibatalkan | Tidak | Tidak |
| `expired` | Tidak diproses sampai mulai | Tidak | Tidak |
| `completed` | Selesai | Tidak | Tidak |

```mermaid
stateDiagram-v2
    [*] --> pending_approval
    pending_approval --> approved: Admin HR approve
    pending_approval --> rejected: Admin HR reject
    pending_approval --> cancelled: user batal
    pending_approval --> expired: start_time tercapai
    approved --> checked_in: verified atau auto
    approved --> cancelled_requested: user ajukan batal
    cancelled_requested --> cancelled: disetujui
    cancelled_requested --> approved: ditolak
    cancelled_requested --> completed: end_time tanpa keputusan
    checked_in --> completed: end_time
```

Aturan tambahan:
1. Transisi di luar diagram ditolak `INVALID_STATE_TRANSITION`.
2. Selama `cancelled_requested`, check-in manual dan otomatis tidak berjalan.
3. Jika pembatalan ditolak setelah `start_time` + 15 menit, scheduler langsung menjalankan check-in otomatis.
4. Permintaan batal yang belum diputuskan sampai `end_time` menjadi `completed` dengan catatan **[ASUMSI]**.
5. Booking `checked_in` tidak bisa dibatalkan **[ASUMSI]**.

## 6. Data Model & Geofence

Semua tabel memiliki `id`, `created_at`, `updated_at`.

| Tabel | Kolom utama | Owner |
|---|---|---|
| `users` | name, email, password, role, is_active | A |
| `rooms` | code, name, floor, capacity, is_active | A |
| `bookings` | user_id, room_id, title, start_time, end_time, status, booking_method (`qr`,`manual`), checkin_method (`verified`,`auto`, null), checked_in_at, note, rejection_reason, cancel_reason, processed_by, processed_at, expiry_warning_sent_at, end_reminder_sent_at | A |
| `booking_status_histories` | booking_id, from_status, to_status, actor_id (null = sistem), reason | A |
| `room_assets` | room_id, name, quantity, status (`ready`,`in_maintenance`,`damaged`) | A |
| `asset_maintenance_logs` | asset_id, description, performed_by, started_at, finished_at | A |
| `room_blocks` | room_id, start_time, end_time, reason, created_by | A |
| `audit_logs` | actor_id, action, entity_type, entity_id, before, after | A |
| `app_settings` | key, value | A |
| `room_geofences` | room_id (unik), mode, latitude, longitude, radius_m, polygon | A |
| `room_qr_codes` | room_id, type (`booking`,`checkin`), token, is_active | A |
| `face_profiles` | user_id, embedding (terenkripsi), status (`pending`,`approved`,`rejected`), reviewed_by | A |
| `face_verifications` | user_id, booking_id, passed, score, token_hash, expires_at, used_at | A |
| `checkin_attempts` | booking_id, latitude, longitude, accuracy_m, is_mock, success, error_code | A |
| `device_tokens` | user_id, token, platform | A |
| `notifications` | user_id, booking_id, type, channel (`push`,`email`), sent_at, status | A |

Pengaturan default `app_settings`:

| Key | Default |
|---|---|
| `hr_expiry_warning_minutes` | 20 |
| `checkin_open_before_minutes` | 15 |
| `checkin_late_minutes` | 15 |
| `end_reminder_minutes` | 10 |
| `gps_max_accuracy_m` | 50 |

### 6.1 Geofence Modes
| Mode | Data wajib | Validasi |
|---|---|---|
| `none` | - | Lokasi tidak diperiksa |
| `radius` | latitude, longitude, radius_m > 0 | Jarak Haversine ≤ radius_m |
| `polygon` | Minimal 3 titik, format GeoJSON `[lng, lat]` | Point-in-polygon (ray casting); titik di tepi dianggap di dalam |

Untuk `radius` dan `polygon`: tolak mock location dan akurasi GPS lebih buruk dari `gps_max_accuracy_m` **[ASUMSI]**. GPS tidak dipakai untuk membedakan lantai.

## 7. High-Level API Contract & Error Codes

Base path `/api/v1`. Waktu dalam ISO 8601, zona waktu tampilan `Asia/Jakarta` **[ASUMSI]**.

| Method & Path | Role | Owner |
|---|---|---|
| `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` | Semua | A |
| `GET /rooms`, `GET /rooms/{id}/availability` | Semua | A |
| `POST /rooms`, `PATCH /rooms/{id}` | superadmin | A |
| `GET/POST /users`, `PATCH /users/{id}` | superadmin | A |
| `POST /qr/resolve` | user | A |
| `POST /bookings`, `GET /bookings/mine` | user | A |
| `GET /bookings`, `GET /calendar` | admin_hr (calendar: juga maintenance, superadmin) | A |
| `POST /bookings/{id}/approve`, `/reject` | admin_hr | A |
| `POST /bookings/{id}/cancel` | user | A |
| `POST /bookings/{id}/cancel-approve`, `/cancel-reject` | admin_hr | A |
| `GET/POST /rooms/{id}/assets`, `PATCH/DELETE /assets/{id}` | maintenance | A |
| `GET/POST /assets/{id}/logs`, `POST/DELETE /room-blocks` | maintenance | A |
| `GET /audit-logs`, `GET/PATCH /settings` | superadmin | A |
| `POST /face/enroll`, `POST /bookings/{id}/face-verify` | user | A |
| `POST /face-profiles/{id}/review` | admin_hr | A |
| `POST /bookings/{id}/check-in` | user | A |
| `GET/PUT /rooms/{id}/geofence` | superadmin | A |
| `GET/POST /rooms/{id}/qr-codes` | superadmin | A |
| `POST /device-tokens` | user | A |

Format error: `{ "code": "SLOT_CONFLICT", "message": "...", "errors": {} }`

| Code | HTTP | Kondisi |
|---|---|---|
| `UNAUTHENTICATED` | 401 | Token tidak valid |
| `FORBIDDEN` | 403 | Role atau kepemilikan tidak sesuai |
| `NOT_FOUND` | 404 | Data tidak ditemukan |
| `VALIDATION_ERROR` | 422 | Input tidak valid |
| `SLOT_CONFLICT` | 409 | Slot beririsan |
| `ACTIVE_BOOKING_EXISTS` | 409 | User masih punya booking aktif |
| `ROOM_BLOCKED` | 409 | Ruangan diblokir atau nonaktif |
| `INVALID_STATE_TRANSITION` | 409 | Status tidak mengizinkan aksi |
| `QR_INVALID` | 422 | QR salah, nonaktif, atau beda ruangan |
| `FACE_NOT_ENROLLED` | 422 | Wajah belum terdaftar/disetujui |
| `FACE_MISMATCH` | 422 | Verifikasi wajah gagal |
| `FACE_TOKEN_INVALID` | 422 | Token habis, terpakai, atau bukan miliknya |
| `CHECKIN_WINDOW_CLOSED` | 409 | Di luar jendela check-in |
| `OUT_OF_GEOFENCE` | 422 | Di luar area |
| `LOCATION_UNRELIABLE` | 422 | Mock location atau akurasi buruk |
| `FACE_SERVICE_UNAVAILABLE` | 503 | Face service tidak merespons |

## 8. Non-Functional Requirements

### 8.1 Anti-race condition
1. Pembuatan booking memakai satu DB transaction.
2. `lockForUpdate` pada baris user, lalu baris room (urutan selalu sama), baru cek booking aktif, overlap, dan blokir.
3. Overlap: `existing.start_time < new.end_time` dan `existing.end_time > new.start_time`.
4. Blokir slot dan perubahan status juga memakai lock. Scheduler harus idempoten.

### 8.2 Anti-spoofing dasar
Liveness dasar, penolakan mock location, token wajah sekali pakai, rate limit pada verifikasi dan check-in, semua validasi di server.

### 8.3 Privasi
Simpan embedding terenkripsi, bukan foto mentah. Embedding tidak pernah dikirim ke client atau ditulis ke log. Ada persetujuan user saat pendaftaran dan penghapusan saat akun dihapus. Face service hanya dapat diakses dari jaringan internal.

### 8.4 Keamanan QR statis
Token acak tanpa data sensitif, bisa diganti Superadmin. QR dapat difoto, sehingga QR saja tidak pernah cukup untuk check-in pada mode `radius`/`polygon`. Mode `none` tidak membuktikan lokasi.

### 8.5 Keandalan **[ASUMSI]**
Scheduler berjalan tiap menit; email dan push lewat queue dengan retry; API umum p95 di bawah 1 detik, verifikasi wajah di bawah 5 detik.

## 9. Ownership, Gate 1 & Handoff

| Area | Agent A | Agent B |
|---|---|---|
| Backend | Seluruh Laravel REST API `/api/v1`: auth/RBAC, user, ruangan, booking, approval, pembatalan, aset, blokir, audit, settings, QR, geofence, wajah, check-in, notifikasi, queue, scheduler, migrasi dan seed seluruh tabel, kontrak dan pemanggil face service internal | Tidak ada; seluruh backend Laravel milik Agent A |
| React JS | Halaman Admin HR (approval/reject, pembatalan, kalender okupansi, daftar booking) | Setup awal React (kerangka, routing, layout, login bersama, API client), halaman Maintenance, Superadmin, review wajah (`admin_hr`) |
| Flutter | — | Seluruh aplikasi Flutter: login, form booking (QR/manual), Booking Saya, pembatalan, scanner QR, pendaftaran dan verifikasi wajah, check-in GPS, penanganan push |
| Scheduler | Seluruh scheduler (peringatan HR, expired, completed, check-in otomatis, reminder akhir) | — |
| Face service | Kontrak internal: pemanggil Laravel lewat jaringan internal, respons verifikasi 1:1, model pre-trained tanpa retraining per user `[ASUMSI]` | Python/FastAPI: model pre-trained, enroll, verify 1:1, liveness dasar `[ASUMSI]`, hanya jaringan internal |

- Agent A pemilik seluruh tabel database Laravel (`users`, `rooms`, `bookings`, `booking_status_histories`, `room_assets`, `asset_maintenance_logs`, `room_blocks`, `audit_logs`, `app_settings`, `room_geofences`, `room_qr_codes`, `face_profiles`, `face_verifications`, `checkin_attempts`, `device_tokens`, `notifications`).
- Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A (`/api/v1/bookings`); face service tidak pernah mengubah data atau status booking.
- Layar React buatan Agent B (setup awal, Maintenance, Superadmin, review wajah `admin_hr`) dan seluruh aplikasi Flutter memakai API milik Agent A.
- Agent A memanggil face service milik Agent B lewat kontrak internal yang didokumentasikan (`docs/API_CONTRACT.md` bagian 13, `[ASUMSI]`).
- Perubahan kontrak/API memakai `docs/HANDOFF.md`.
- Gate 1: Struktur project Laravel/React/Flutter; auth & RBAC berjalan; migrasi dan seed `users`, `rooms`, `bookings`, `app_settings`; booking service beserta test; `API_CONTRACT.md` untuk auth/rooms/bookings disetujui kedua agent.
- Sebelum Gate 1 selesai, Agent B boleh mengerjakan face service, struktur/setup awal React dan Flutter, dan UI dengan mock.

### 9.1 Gate 1 (wajib selesai sebelum integrasi Agent B)
1. Struktur project Laravel, React, Flutter.
2. Auth dan RBAC berjalan.
3. Migrasi dan seed `users`, `rooms`, `bookings`, `app_settings`.
4. Booking service (transisi status) beserta test.
5. `API_CONTRACT.md` untuk auth, rooms, bookings disetujui kedua agent.

Sebelum Gate 1 selesai, Agent B boleh mengerjakan face service, struktur/setup awal React dan Flutter, dan UI dengan mock.

### 9.2 Handoff Rules
1. Perubahan schema atau API milik agent lain harus diminta lewat `HANDOFF.md`.
2. Tiap handoff mencatat: tanggal, pengirim, penerima, perubahan, file terdampak, cara uji, status.
3. Perubahan kontrak diperbarui di `API_CONTRACT.md` sebelum kode.
4. Migrasi yang sudah di-merge tidak diubah; buat migrasi baru.

## 10. Open Questions / Assumptions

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
| 11 | Database, push provider, face service, zona waktu? | Lihat bagian 1.2 dan 7 |
| 12 | Definisi Gate 1 dan target performa? | Lihat bagian 9.1 dan 8.5 |
