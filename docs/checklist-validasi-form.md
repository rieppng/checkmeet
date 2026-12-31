# Checklist Validasi Form CheckMeet

**Sumber utama:** `PRD.md` bagian 4, 6, 7, dan 8. **Versi 1.0 — 31 Desember 2026.**

- **Kode Dokumen:** DOC-VAL-01
- **Target Pembaca:** Agent A dan Agent B
- **Rujukan skema:** `docs/data-skema-Tabel-database.md`
- **Rujukan API dan error code:** `docs/API_CONTRACT.md`
- **Rujukan aturan bisnis:** `docs/business-rule-booking.md`, `docs/business-rule-checkin.md`

> Dokumen ini adalah acuan validasi form dan payload. Nama endpoint, bentuk request/response, dan daftar error code ada di `docs/API_CONTRACT.md`; jangan menduplikasi kontrak di tempat lain. Tanda `[ASUMSI]` = belum final.

---

## 1. Pemetaan Form ke Tabel

| Form | Tabel target | Bagian yang divalidasi di server |
|---|---|---|
| Login | `users` | `email`, `password`, `is_active`, `role` |
| Form booking | `bookings`, `room_blocks`, `rooms`, `room_qr_codes` | `room_id`, `title`, `start_time`, `end_time`, `booking_method`, `qr_token` (jika `qr`), bentrok, booking aktif, ruangan aktif/blokir |
| Booking Saya / pembatalan | `bookings`, `booking_status_histories` | kepemilikan, status, `cancel_reason` |
| Approval Admin HR | `bookings`, `booking_status_histories`, `audit_logs` | transisi `pending_approval`, `start_time`, `rejection_reason` |
| Aset dan log | `room_assets`, `asset_maintenance_logs` | `name`, `quantity`, `status`, deskripsi, waktu |
| Blokir slot | `room_blocks` | `room_id`, `start_time`, `end_time`, `reason`, tabrakan booking aktif |
| User dan ruangan | `users`, `rooms` | field user/room, role, `is_active` |
| Geofence | `room_geofences` | `mode`, data wajib per mode |
| QR | `room_qr_codes` | `type`, `is_active` |
| Pendaftaran wajah | `face_profiles` | persetujuan, status `pending`, review `approved`/`rejected` |
| Verifikasi wajah | `face_verifications` | booking, user, token sekali pakai 2 menit |
| Check-in | `bookings`, `checkin_attempts` | status, jendela waktu, token wajah, QR check-in, lokasi, `is_mock`, akurasi |
| Settings | `app_settings` | 5 key pengaturan waktu/akurasi |

---

## 2. Matriks Validasi Form

### A. Login dan Role

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| `email`, `password` | Wajib | Validasi input; kredensial salah ditolak | `VALIDATION_ERROR` / `UNAUTHENTICATED` `[ASUMSI]` |
| Akses endpoint di luar role | Wajib | RBAC 4 role: `user`, `admin_hr`, `maintenance`, `superadmin` | `FORBIDDEN` |
| Akun nonaktif | Wajib | `users.is_active` diperiksa | `FORBIDDEN` `[ASUMSI]` |

### B. Form Booking (Flutter/User)

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| `room_id` | Wajib | Ruangan ada dan aktif; QR booking mengisi otomatis | `VALIDATION_ERROR`, `NOT_FOUND`, `ROOM_BLOCKED` |
| `title` | Wajib | Teks tidak kosong `[ASUMSI]` | `VALIDATION_ERROR` |
| `start_time`, `end_time` | Wajib | ISO 8601; `end_time > start_time`; jadwal lampau ditolak | `VALIDATION_ERROR` |
| `booking_method` | Wajib | `qr` atau `manual` | `VALIDATION_ERROR` |
| `qr_token` | Wajib jika `booking_method = qr` | Token QR `booking` aktif milik ruangan yang dipilih; tidak disimpan di `bookings`; tidak dipakai untuk `manual` `[ASUMSI]` | `VALIDATION_ERROR` (kosong), `QR_INVALID` (salah/nonaktif/beda ruangan) |
| Anti-bentrok | Server | Overlap dengan booking lain pada ruangan sama | `SLOT_CONFLICT` |
| Satu booking aktif | Server | User tidak sedang punya booking `pending_approval`, `approved`, `checked_in`, `cancelled_requested` | `ACTIVE_BOOKING_EXISTS` |
| Ruangan diblokir | Server | Rentang beririsan `room_blocks` | `ROOM_BLOCKED` |
| Booking manual | Server | `booking_method = manual`; kirim email ke semua `maintenance` | - |
| QR booking | Server | QR benar, aktif, ruangan sesuai | `QR_INVALID` |

Catatan: lock user lalu room dalam satu DB transaction (lihat `docs/business-rule-booking.md`).

### C. Form Approval dan Pembatalan

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| Approve | Server | Hanya `admin_hr`; hanya dari `pending_approval` sebelum `start_time` | `INVALID_STATE_TRANSITION`, `FORBIDDEN` |
| Reject | Wajib | `rejection_reason` wajib; hanya `admin_hr`; hanya dari `pending_approval` sebelum `start_time` | `VALIDATION_ERROR`, `INVALID_STATE_TRANSITION` |
| Cancel user | Server | Hanya pemilik; `pending_approval` -> `cancelled`; `approved` -> `cancelled_requested`; `checked_in` tidak bisa batal `[ASUMSI]` | `FORBIDDEN`, `INVALID_STATE_TRANSITION` |
| Cancel approve/reject | Server | Hanya `admin_hr`; hanya dari `cancelled_requested` | `INVALID_STATE_TRANSITION`, `FORBIDDEN` |

### D. Form Aset, Log, dan Blokir Slot (Maintenance)

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| `name` aset | Wajib | Nama aset (proyektor, AC, TV, kursi, dll.) | `VALIDATION_ERROR` |
| `quantity` | Wajib | Bilangan bulat sesuai jumlah aset | `VALIDATION_ERROR` |
| `status` aset | Wajib | `ready`, `in_maintenance`, `damaged` | `VALIDATION_ERROR` |
| Log perbaikan | Wajib | `description`, `performed_by`, `started_at`, `finished_at` | `VALIDATION_ERROR` |
| Blokir: `room_id`, `start_time`, `end_time`, `reason` | Wajib | `end_time > start_time`; blokir yang menabrak booking aktif ditolak `[ASUMSI]` | `VALIDATION_ERROR`, `SLOT_CONFLICT` |
| Role | Server | Hanya `maintenance` | `FORBIDDEN` |

### E. Form User dan Ruangan (Superadmin)

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| User: `name`, `email`, `password`, `role`, `is_active` | Wajib saat buat | `role` salah satu `user`, `admin_hr`, `maintenance`, `superadmin` | `VALIDATION_ERROR` |
| Room: `code`, `name`, `floor`, `capacity`, `is_active` | Wajib saat buat | Ruangan nonaktif tidak bisa di-booking | `VALIDATION_ERROR` |
| Role | Server | Hanya `superadmin` | `FORBIDDEN` |

### F. Form Geofence dan QR (Superadmin)

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| `mode` | Wajib | `none`, `radius`, atau `polygon` | `VALIDATION_ERROR` |
| `latitude`, `longitude`, `radius_m` | Wajib untuk `radius` | `radius_m > 0` | `VALIDATION_ERROR` |
| `polygon` | Wajib untuk `polygon` | Minimal 3 titik, GeoJSON `[lng, lat]` | `VALIDATION_ERROR` |
| `type` QR | Wajib | `booking` atau `checkin` (dua QR berbeda) | `VALIDATION_ERROR` |
| Ganti QR | Server | QR lama langsung `is_active = false` | - |
| Role | Server | Hanya `superadmin` | `FORBIDDEN` |

### G. Form Wajah dan Check-in (User)

| Field / Aksi | Status | Aturan | Error code |
|---|---|---|---|
| Persetujuan pendaftaran wajah | Wajib | User setuju sebelum enroll `[ASUMSI]` | `VALIDATION_ERROR` |
| Data wajah enroll/verify | Wajib | Dikirim ke face service internal; embedding tidak dikembalikan | `VALIDATION_ERROR`, `FACE_SERVICE_UNAVAILABLE` |
| Status wajah | Server | Harus `approved` untuk check-in terverifikasi | `FACE_NOT_ENROLLED` |
| Verifikasi wajah | Server | 1:1 + liveness dasar `[ASUMSI]`; lulus -> token 2 menit | `FACE_MISMATCH` |
| Token wajah check-in | Wajib | Sekali pakai, belum kedaluwarsa, terikat user dan booking | `FACE_TOKEN_INVALID` |
| QR check-in | Wajib | QR tipe `checkin` ruangan yang benar dan aktif | `QR_INVALID` |
| Status booking | Server | Hanya `approved` | `INVALID_STATE_TRANSITION` |
| Jendela check-in | Server | 15 menit sebelum `start_time` `[ASUMSI]` sampai 15 menit sesudah `start_time` | `CHECKIN_WINDOW_CLOSED` |
| `latitude`, `longitude` | Wajib jika geofence `radius`/`polygon` | Validasi Haversine/polygon | `OUT_OF_GEOFENCE`, `VALIDATION_ERROR` |
| `is_mock` | Server | Tolak mock pada `radius`/`polygon` `[ASUMSI]` | `LOCATION_UNRELIABLE` |
| `accuracy_m` | Server | Tolak jika > `gps_max_accuracy_m` pada `radius`/`polygon` `[ASUMSI]` | `LOCATION_UNRELIABLE` |
| `mode = none` | Server | Lokasi tidak diperiksa | - |

---

## 3. Logika Validasi Lintas Field

1. **State machine.** Transisi di luar diagram ditolak `INVALID_STATE_TRANSITION`; lihat `docs/ARCHITECTURE.md`.
2. **Kepemilikan.** User hanya bisa melihat/membatalkan booking miliknya; akses lain `FORBIDDEN`.
3. **Selama `cancelled_requested`.** Check-in manual dan otomatis tidak berjalan.
4. **Check-in otomatis.** Booking `approved` setelah `start_time` + 15 menit menjadi `checked_in` `auto` dengan catatan "tanpa melakukan check-in".
5. **Pembatalan ditolak setelah telat.** Jika ditolak setelah `start_time` + 15 menit, scheduler langsung menjalankan check-in otomatis.
6. **Blokir slot.** Booking pada rentang blokir ditolak; blokir yang menabrak booking aktif ditolak `[ASUMSI]`.
7. **Settings.** Nilai default `app_settings` mengikuti `docs/data-skema-Tabel-database.md`; perubahan hanya `superadmin`.
8. **Format error.** `{ "code": "...", "message": "...", "errors": {} }`; daftar lengkap di `docs/API_CONTRACT.md`.

---

## 4. Matriks Skenario Test Case Validasi

| Test ID | Skenario | Input | Hasil yang Diharapkan | Status |
|---|---|---|---|---|
| TC-VAL-01 | Booking QR valid | QR ruangan aktif (`qr_token` valid), slot bebas | `201`, status `pending_approval`, `booking_method = qr` | [ ] |
| TC-VAL-02 | Booking manual valid | `booking_method = manual`, slot bebas | `201`, email ke semua `maintenance` | [ ] |
| TC-VAL-03 | Jadwal lampau | `start_time` sudah lewat | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-04 | `end_time` sebelum `start_time` | Rentang terbalik | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-05 | Ruangan nonaktif | `is_active = false` | `409 ROOM_BLOCKED` | [ ] |
| TC-VAL-06 | Slot bentrok | Booking lain beririsan | `409 SLOT_CONFLICT` | [ ] |
| TC-VAL-07 | Booking aktif sudah ada | User punya booking aktif | `409 ACTIVE_BOOKING_EXISTS` | [ ] |
| TC-VAL-08 | Reject tanpa alasan | `rejection_reason` kosong | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-09 | Transisi ilegal | Approve booking `rejected`/`expired` | `409 INVALID_STATE_TRANSITION` | [ ] |
| TC-VAL-10 | Batal booking orang lain | User lain memanggil cancel | `403 FORBIDDEN` | [ ] |
| TC-VAL-11 | Status aset tidak valid | `status = rusak` | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-12 | Geofence radius tanpa `radius_m` | `mode = radius`, `radius_m` kosong | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-13 | Geofence polygon < 3 titik | 2 titik | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-14 | QR check-in salah | QR booking dipakai untuk check-in | `422 QR_INVALID` | [ ] |
| TC-VAL-15 | Wajah belum approved | Status `pending`/`rejected` | `422 FACE_NOT_ENROLLED` | [ ] |
| TC-VAL-16 | Token wajah kedaluwarsa/dipakai ulang | Token > 2 menit atau sudah dipakai | `422 FACE_TOKEN_INVALID` | [ ] |
| TC-VAL-17 | Check-in di luar jendela | Sebelum 15 menit / setelah +15 menit | `409 CHECKIN_WINDOW_CLOSED` | [ ] |
| TC-VAL-18 | Lokasi di luar geofence | Radius/polygon tidak terpenuhi | `422 OUT_OF_GEOFENCE` | [ ] |
| TC-VAL-19 | Mock location | `is_mock = true` pada radius/polygon | `422 LOCATION_UNRELIABLE` | [ ] |
| TC-VAL-20 | Akurasi GPS buruk | `accuracy_m` > `gps_max_accuracy_m` | `422 LOCATION_UNRELIABLE` | [ ] |
| TC-VAL-21 | Face service tidak merespons | Timeout/error service | `503 FACE_SERVICE_UNAVAILABLE` | [ ] |
| TC-VAL-22 | Role salah | `maintenance` akses endpoint `superadmin` | `403 FORBIDDEN` | [ ] |
| TC-VAL-23 | Token auth tidak valid | Token rusak/kedaluwarsa | `401 UNAUTHENTICATED` | [ ] |
| TC-VAL-24 | Booking QR tanpa `qr_token` | `booking_method = qr`, `qr_token` kosong | `422 VALIDATION_ERROR` | [ ] |
| TC-VAL-25 | Booking QR dengan `qr_token` salah | Token salah/nonaktif/QR check-in/beda ruangan | `422 QR_INVALID` | [ ] |
