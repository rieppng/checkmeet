# API Contract CheckMeet

**Sumber utama:** `PRD.md` bagian 7 dan 8. Dokumen ini adalah satu sumber untuk kontrak endpoint, role, owner, request, response, error code, dan kontrak internal face service. Skema tabel ada di `docs/data-skema-Tabel-database.md`.

Semua endpoint `/api/v1` di bawah dimiliki **Agent A** (Laravel). Agent B (React/Flutter) hanya memanggil API tersebut; implementasi face service Python/FastAPI milik Agent B dipanggil Laravel lewat kontrak internal di bagian 13.

- Base path: `/api/v1`
- Auth: Sanctum token
- Waktu: ISO 8601, zona waktu tampilan `Asia/Jakarta` `[ASUMSI]`
- Format error: `{ "code": "SLOT_CONFLICT", "message": "...", "errors": {} }`
- Bentuk sukses dan nama field yang tidak dirinci `PRD.md` ditandai `[ASUMSI]`.

## Daftar Error Code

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

## Bentuk Resource Bersama `[ASUMSI]`

Field mengikuti kolom di `docs/data-skema-Tabel-database.md`; field turunan yang tidak ada di PRD ditandai.

- **User:** `id`, `name`, `email`, `role`, `is_active` (tanpa `password`, tanpa embedding).
- **Room:** `id`, `code`, `name`, `floor`, `capacity`, `is_active`.
- **Booking:** `id`, `user_id`, `room_id`, `title`, `start_time`, `end_time`, `status`, `booking_method`, `checkin_method`, `checked_in_at`, `note`, `rejection_reason`, `cancel_reason`, `processed_by`, `processed_at`, `expiry_warning_sent_at`, `end_reminder_sent_at`.
- **Booking aktif:** status `pending_approval`, `approved`, `checked_in`, atau `cancelled_requested`.
- Semua endpoint terautentikasi dapat mengembalikan `UNAUTHENTICATED` (401); endpoint ber-role dapat mengembalikan `FORBIDDEN` (403). Kedua kode ini berlaku umum di bawah dan tidak selalu diulang.

---

## 1. Auth

### `POST /auth/login`
- **Role:** Semua
- **Owner:** A
- **Request:** `email`, `password` (mengikuti kolom `users`).
- **Response:** token Sanctum dan data User `[ASUMSI]`.
- **Error:** `VALIDATION_ERROR`; `UNAUTHENTICATED` untuk kredensial salah `[ASUMSI]`; `FORBIDDEN` jika akun nonaktif `[ASUMSI]`.

### `POST /auth/logout`
- **Role:** Semua
- **Owner:** A
- **Request:** tanpa body.
- **Response:** sukses tanpa isi `[ASUMSI]`.
- **Error:** `UNAUTHENTICATED`.

### `GET /auth/me`
- **Role:** Semua
- **Owner:** A
- **Request:** tanpa body.
- **Response:** User yang sedang login.
- **Error:** `UNAUTHENTICATED`.

---

## 2. Rooms

### `GET /rooms`
- **Role:** Semua
- **Owner:** A
- **Request:** query filter `[ASUMSI]` (mis. `is_active`).
- **Response:** daftar Room.
- **Error:** `VALIDATION_ERROR`.

### `GET /rooms/{id}/availability`
- **Role:** Semua
- **Owner:** A
- **Request:** path `id`; query rentang tanggal `[ASUMSI]`.
- **Response:** slot tersedia/terpakai per ruangan; untuk `user` tanpa identitas pemesan lain. Bentuk field `[ASUMSI]`.
- **Error:** `NOT_FOUND`, `VALIDATION_ERROR`.

### `POST /rooms`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** `code`, `name`, `floor`, `capacity`, `is_active`.
- **Response:** Room yang dibuat.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `PATCH /rooms/{id}`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** path `id`; field Room yang diubah (`code`, `name`, `floor`, `capacity`, `is_active`).
- **Response:** Room yang diperbarui. Ruangan nonaktif tidak bisa di-booking (FR-02).
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

---

## 3. Users

### `GET /users`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** query filter `[ASUMSI]`.
- **Response:** daftar User.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `POST /users`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** `name`, `email`, `password`, `role` (`user`, `admin_hr`, `maintenance`, `superadmin`), `is_active`. Akun dibuat oleh Superadmin `[ASUMSI]`.
- **Response:** User yang dibuat (tanpa `password`).
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `PATCH /users/{id}`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** path `id`; field User yang diubah termasuk `role` dan `is_active`.
- **Response:** User yang diperbarui.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

---

## 4. QR Resolve dan QR Codes

### `POST /qr/resolve`
- **Role:** `user`
- **Owner:** A
- **Request:** `token` hasil scan QR booking `[ASUMSI]`.
- **Response:** data ruangan untuk mengisi form booking otomatis dan jenis QR `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `QR_INVALID`, `VALIDATION_ERROR`.

### `GET /rooms/{id}/qr-codes`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** path `id`.
- **Response:** daftar `room_qr_codes` ruangan (`type`: `booking`/`checkin`, `is_active`; token acak tanpa data sensitif).
- **Error:** `FORBIDDEN`, `NOT_FOUND`.

### `POST /rooms/{id}/qr-codes`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** path `id`; `type` (`booking` atau `checkin`) `[ASUMSI]`.
- **Response:** QR baru untuk dicetak/diganti; QR lama langsung tidak berlaku. Bentuk field `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

---

## 5. Bookings

### `POST /bookings`
- **Role:** `user`
- **Owner:** A
- **Request:** `room_id`, `title`, `start_time`, `end_time`, `booking_method` (`qr` atau `manual`), `qr_token` (wajib jika `booking_method = qr`; qr_token adalah token QR `booking` ruangan yang di-scan dan divalidasi terhadap `room_qr_codes`, tidak disimpan sebagai kolom baru di `bookings`).
- **Validasi `qr_token`:** wajib saat `booking_method = qr`; kosong -> `VALIDATION_ERROR`; token salah, nonaktif, atau QR bukan tipe `booking` untuk ruangan yang dipilih -> `QR_INVALID`. Untuk `booking_method = manual`, `qr_token` tidak dipakai `[ASUMSI]`.
- **Response:** Booking baru dengan status `pending_approval`, slot terkunci. Untuk `manual`, sistem mengirim email ke semua user `maintenance` (FR-04).
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR` (termasuk jadwal lampau dan `qr_token` kosong saat `qr`), `NOT_FOUND`, `QR_INVALID`, `ROOM_BLOCKED` (ruangan diblokir atau nonaktif), `SLOT_CONFLICT`, `ACTIVE_BOOKING_EXISTS`.

### `GET /bookings/mine`
- **Role:** `user`
- **Owner:** A
- **Request:** query filter status/riwayat `[ASUMSI]`.
- **Response:** daftar Booking milik user: aktif, riwayat, status, alasan penolakan (FR-11).
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `GET /bookings`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** query filter `[ASUMSI]` (mis. status, ruangan, tanggal).
- **Response:** daftar Booking untuk diproses Admin HR.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `GET /calendar`
- **Role:** `admin_hr`, `maintenance`, `superadmin`
- **Owner:** A
- **Request:** query ruangan dan periode harian/mingguan `[ASUMSI]`.
- **Response:** slot terpakai per ruangan per hari/minggu (FR-12).
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `POST /bookings/{id}/approve`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** path `id`; body opsional `[ASUMSI]`.
- **Response:** Booking status `approved`. Hanya dari `pending_approval` sebelum `start_time`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `VALIDATION_ERROR`.

### `POST /bookings/{id}/reject`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** path `id`; `rejection_reason` wajib.
- **Response:** Booking status `rejected`. Hanya dari `pending_approval` sebelum `start_time`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR` (alasan kosong), `INVALID_STATE_TRANSITION`.

### `POST /bookings/{id}/cancel`
- **Role:** `user`
- **Owner:** A
- **Request:** path `id`; `cancel_reason` `[ASUMSI]`.
- **Response:** Booking status `cancelled` bila dari `pending_approval`; status `cancelled_requested` bila dari `approved`. Slot tetap terkunci pada `cancelled_requested`.
- **Error:** `FORBIDDEN` (bukan pemilik), `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `VALIDATION_ERROR`.

### `POST /bookings/{id}/cancel-approve`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** path `id`.
- **Response:** Booking status `cancelled` dari `cancelled_requested`; slot dilepas.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`.

### `POST /bookings/{id}/cancel-reject`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** path `id`.
- **Response:** Booking kembali ke `approved` dari `cancelled_requested`. Jika ditolak setelah `start_time` + 15 menit, scheduler langsung menjalankan check-in otomatis.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`.

---

## 6. Aset dan Log Perbaikan

### `GET /rooms/{id}/assets`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id`.
- **Response:** daftar `room_assets` (`name`, `quantity`, `status`: `ready`/`in_maintenance`/`damaged`).
- **Error:** `FORBIDDEN`, `NOT_FOUND`.

### `POST /rooms/{id}/assets`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id`; `name`, `quantity`, `status`.
- **Response:** aset yang dibuat.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

### `PATCH /assets/{id}`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id`; field aset yang diubah.
- **Response:** aset yang diperbarui.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

### `DELETE /assets/{id}`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id`.
- **Response:** sukses tanpa isi `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`.

### `GET /assets/{id}/logs`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id`.
- **Response:** daftar `asset_maintenance_logs` (`description`, `performed_by`, `started_at`, `finished_at`).
- **Error:** `FORBIDDEN`, `NOT_FOUND`.

### `POST /assets/{id}/logs`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id`; `description`, `performed_by`, `started_at`, `finished_at`.
- **Response:** log perbaikan yang dibuat.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

---

## 7. Blokir Slot

> Catatan sinkronisasi PRD: `PRD.md` bagian 7 menulis `POST/DELETE /room-blocks`. Mengikuti instruksi review, `DELETE` memakai path id (`DELETE /room-blocks/{id}`) dan ditambah `GET /room-blocks`. Kedua penyesuaian ini belum ada di `PRD.md` dan perlu disinkronkan ke PRD `[ASUMSI]`.

### `GET /room-blocks`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** query filter `[ASUMSI]` (mis. `room_id`, rentang `start_time`/`end_time`).
- **Response:** daftar `room_blocks` (`id`, `room_id`, `start_time`, `end_time`, `reason`, `created_by`) `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `POST /room-blocks`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** `room_id`, `start_time`, `end_time`, `reason`.
- **Response:** blokir slot yang dibuat. Blokir yang menabrak booking aktif ditolak `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`, `NOT_FOUND`, `SLOT_CONFLICT` (menabrak booking aktif `[ASUMSI]`).

### `DELETE /room-blocks/{id}`
- **Role:** `maintenance`
- **Owner:** A
- **Request:** path `id` (identitas blokir yang dihapus).
- **Response:** sukses tanpa isi `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`.

---

## 8. Audit Log dan Settings

### `GET /audit-logs`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** query filter `[ASUMSI]` (mis. pelaku, entity, waktu).
- **Response:** daftar `audit_logs` (`actor_id`, `action`, `entity_type`, `entity_id`, `before`, `after`).
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `GET /settings`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** tanpa body.
- **Response:** daftar `app_settings` (`key`, `value`), termasuk default `hr_expiry_warning_minutes` (20), `checkin_open_before_minutes` (15), `checkin_late_minutes` (15), `end_reminder_minutes` (10), `gps_max_accuracy_m` (50).
- **Error:** `FORBIDDEN`.

### `PATCH /settings`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** pasangan `key`/`value` untuk pengaturan waktu yang tersedia `[ASUMSI]` untuk bentuk body.
- **Response:** daftar `app_settings` terbaru.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

---

## 9. Face dan Pendaftaran Wajah

> Catatan sinkronisasi PRD: `PRD.md` bagian 7 belum mencantumkan `GET /face/me` dan `GET /face-profiles`. Kedua endpoint baca ini ditambahkan atas instruksi review (bukan fitur baru di luar alur wajah FR-15) dan perlu disinkronkan ke PRD `[ASUMSI]`.

### `GET /face/me`
- **Role:** `user`
- **Owner:** A
- **Request:** tanpa body.
- **Response:** `face_profiles` milik user yang sedang login tanpa `embedding` (`id`, `status`, `reviewed_by`) `[ASUMSI]`; tidak pernah mengembalikan embedding.
- **Error:** `FORBIDDEN`, `NOT_FOUND` (jika belum punya profil wajah) `[ASUMSI]`.

### `GET /face-profiles`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** query filter `[ASUMSI]` (mis. `status`).
- **Response:** daftar `face_profiles` tanpa `embedding` (`id`, `user_id`, `status`, `reviewed_by`) `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

### `POST /face/enroll`
- **Role:** `user`
- **Owner:** A
- **Request:** data wajah untuk pendaftaran dan persetujuan user `[ASUMSI]` untuk nama field.
- **Response:** `face_profiles` dengan status `pending`; embedding disimpan terenkripsi dan tidak dikirim balik.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`, `FACE_SERVICE_UNAVAILABLE`.

### `POST /face-profiles/{id}/review`
- **Role:** `admin_hr`
- **Owner:** A
- **Request:** path `id`; keputusan `approved` atau `rejected` `[ASUMSI]` untuk nama field.
- **Response:** `face_profiles` yang diperbarui (`status`, `reviewed_by`).
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

### `POST /bookings/{id}/face-verify`
- **Role:** `user`
- **Owner:** A
- **Request:** path `id`; data wajah/liveness `[ASUMSI]` untuk nama field.
- **Response:** jika lulus, token sekali pakai berlaku 2 menit, terikat user dan booking; respons tidak memuat embedding. Bentuk field token `[ASUMSI]`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `FACE_NOT_ENROLLED`, `FACE_MISMATCH`, `FACE_SERVICE_UNAVAILABLE`, `VALIDATION_ERROR`, `INVALID_STATE_TRANSITION`.

---

## 10. Check-in

### `POST /bookings/{id}/check-in`
- **Role:** `user`
- **Owner:** A
- **Request:** path `id`; token wajah dari `face-verify`, token QR check-in ruangan, `latitude`, `longitude`, `accuracy_m`, `is_mock` (mengikuti `checkin_attempts`; nama field `[ASUMSI]`).
- **Response:** Booking `status = checked_in`, `checkin_method = verified`, `checked_in_at` terisi.
- **Aturan:** hanya booking `approved`; jendela dari 15 menit sebelum `start_time` `[ASUMSI]` sampai 15 menit sesudah `start_time` (kecuali dinyatakan lain oleh setting); butuh token wajah valid, QR check-in ruangan yang benar, dan lokasi valid sesuai geofence. Percobaan dicatat di `checkin_attempts`.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `INVALID_STATE_TRANSITION`, `CHECKIN_WINDOW_CLOSED`, `FACE_TOKEN_INVALID`, `QR_INVALID`, `OUT_OF_GEOFENCE`, `LOCATION_UNRELIABLE`, `VALIDATION_ERROR`.

---

## 11. Geofence

### `GET /rooms/{id}/geofence`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** path `id`.
- **Response:** `room_geofences` (`mode`, `latitude`, `longitude`, `radius_m`, `polygon`).
- **Error:** `FORBIDDEN`, `NOT_FOUND`.

### `PUT /rooms/{id}/geofence`
- **Role:** `superadmin`
- **Owner:** A
- **Request:** path `id`; `mode` (`none`, `radius`, `polygon`). Untuk `radius`: `latitude`, `longitude`, `radius_m > 0`. Untuk `polygon`: minimal 3 titik GeoJSON `[lng, lat]`.
- **Response:** `room_geofences` yang disimpan.
- **Error:** `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`.

---

## 12. Device Token

### `POST /device-tokens`
- **Role:** `user`
- **Owner:** A
- **Request:** `token`, `platform`.
- **Response:** `device_tokens` yang tersimpan `[ASUMSI]` untuk bentuk respons.
- **Error:** `FORBIDDEN`, `VALIDATION_ERROR`.

---

## 13. Kontrak Internal Laravel (Agent A) ke Face Service (Agent B) `[ASUMSI]`

Bagian ini adalah kontrak internal untuk service Python/FastAPI milik Agent B. Seluruh pemanggilan berasal dari Laravel milik Agent A; tidak ada akses langsung dari client (React/Flutter) maupun akses face service ke database Laravel.

### 13.1 Ketentuan Umum

- **Pemilik kontrak:** Agent A (pemanggil Laravel); **pemilik implementasi:** Agent B (face service).
- **Jaringan:** hanya jaringan internal; tidak diekspos ke publik `[ASUMSI]`.
- **Base URL:** dari environment Laravel `FACE_SERVICE_URL` (contoh usulan `http://face-service:8000`) `[ASUMSI]`.
- **Autentikasi internal:** header `X-Internal-Token` berisi shared secret dari environment kedua sisi `[ASUMSI]`.
- **Format:** JSON; gambar dikirim sebagai base64 tanpa data URI `[ASUMSI]`. Batas ukuran payload mengikuti batas upload Laravel (usulan 5 MB) `[ASUMSI]`.
- **Privasi:** face service tidak menyimpan gambar/embedding secara persisten dan tidak menulis gambar, embedding, atau token ke log `[ASUMSI]`; Laravel menyimpan embedding terenkripsi di `face_profiles`.
- **Format error internal:** `{ "code": "...", "message": "...", "details": {} }` (sama dengan format error API).
- **Timeout dan retry:**
  - `GET /internal/v1/health`: connect timeout 1 detik, total timeout 2 detik `[ASUMSI]`.
  - `POST /internal/v1/enroll` dan `POST /internal/v1/verify`: connect timeout 1 detik, total timeout 4 detik (agar total respons API tetap di bawah target verifikasi wajah 5 detik di PRD §8.5), tanpa retry otomatis untuk mencegah verifikasi ganda `[ASUMSI]`.
  - Timeout, koneksi gagal, error 5xx, atau respons tidak valid dipetakan Laravel menjadi `503 FACE_SERVICE_UNAVAILABLE` `[ASUMSI]`.
- **Korelasi log:** `request_id` dari Laravel boleh dicatat tanpa PII; gambar/embedding tidak boleh dicatat.
- **Rate limit:** diterapkan di Laravel pada endpoint publik `POST /face/enroll`, `POST /bookings/{id}/face-verify`, dan `POST /bookings/{id}/check-in`.

### 13.2 `GET /internal/v1/health`

- **Request:** tanpa body.
- **Response 200:** `{ "status": "ok", "model_version": "..." }`.
- **Error:** `401` bila token internal salah; `503` bila model belum siap.
- **Pemakaian Laravel:** readiness check, bukan pengganti penanganan `FACE_SERVICE_UNAVAILABLE` saat request nyata.

### 13.3 `POST /internal/v1/enroll`

- **Tujuan:** ekstraksi embedding dan pemeriksaan kualitas/liveness dasar saat pendaftaran wajah (FR-15).
- **Request:**
  ```json
  {
    "request_id": "uuid",
    "image_base64": "...",
    "image_format": "jpeg"
  }
  ```
  `image_format`: `jpeg` atau `png` `[ASUMSI]`.
- **Response 200:**
  ```json
  {
    "embedding": [0.0],
    "embedding_dim": 512,
    "model_version": "checkmeet-face-v1",
    "quality_score": 0.0,
    "liveness_passed": true
  }
  ```
  `embedding`, `embedding_dim`, `model_version`, dan `quality_score` `[ASUMSI]`; embedding hanya dikirim ke Laravel lewat jaringan internal, tidak pernah dikembalikan ke client.
- **Error internal:** `INVALID_IMAGE` (422), `NO_FACE_DETECTED` (422), `MULTIPLE_FACES` (422), `LOW_QUALITY` (422), `LIVENESS_FAILED` (422), `UNSUPPORTED_MEDIA` (415), `UNAUTHORIZED` (401), `INTERNAL_ERROR` (500).
- **Pemetaan di Laravel:** `INVALID_IMAGE`/`NO_FACE_DETECTED`/`MULTIPLE_FACES`/`LOW_QUALITY`/`LIVENESS_FAILED`/`UNSUPPORTED_MEDIA` -> `422 VALIDATION_ERROR`; `UNAUTHORIZED`/5xx/timeout -> `503 FACE_SERVICE_UNAVAILABLE` `[ASUMSI]`.
- **Setelah sukses:** Laravel mengenkripsi `embedding` dan menyimpan `face_profiles` dengan status `pending`; `liveness_passed` dan `quality_score` tidak wajib disimpan sebagai kolom baru.

### 13.4 `POST /internal/v1/verify`

- **Tujuan:** verifikasi wajah 1:1 + liveness dasar sebelum scan QR check-in (FR-16).
- **Prasyarat di Laravel:** booking `approved` milik user, `face_profiles.status = approved`, dan token belum melewati rate limit; jika tidak, Laravel mengembalikan `FACE_NOT_ENROLLED`/`INVALID_STATE_TRANSITION` tanpa memanggil face service.
- **Request:**
  ```json
  {
    "request_id": "uuid",
    "user_id": 123,
    "booking_id": 456,
    "image_base64": "...",
    "image_format": "jpeg",
    "reference_embedding": [0.0]
  }
  ```
  `user_id`/`booking_id` hanya untuk korelasi log tanpa data pribadi; `reference_embedding` adalah embedding terdekripsi dari `face_profiles` (dikirim hanya lewat jaringan internal) `[ASUMSI]`.
- **Response 200:**
  ```json
  {
    "passed": true,
    "score": 0.0,
    "liveness_passed": true,
    "threshold": 0.0,
    "model_version": "checkmeet-face-v1"
  }
  ```
  `passed` bernilai `true` hanya jika `liveness_passed = true` dan `score >= threshold` `[ASUMSI]`. Ambang dan metode liveness dasar ditetapkan di konfigurasi face service dan didokumentasikan saat implementasi `[ASUMSI]`.
- **Error internal:** `INVALID_IMAGE` (422), `NO_FACE_DETECTED` (422), `MULTIPLE_FACES` (422), `LIVENESS_FAILED` (422), `INVALID_EMBEDDING` (422), `UNSUPPORTED_MEDIA` (415), `UNAUTHORIZED` (401), `INTERNAL_ERROR` (500).
- **Pemetaan di Laravel:** `INVALID_IMAGE`/`NO_FACE_DETECTED`/`MULTIPLE_FACES`/`UNSUPPORTED_MEDIA`/`INVALID_EMBEDDING` -> `422 VALIDATION_ERROR`; `LIVENESS_FAILED` atau respons `passed = false` -> `422 FACE_MISMATCH`; `UNAUTHORIZED`/5xx/timeout -> `503 FACE_SERVICE_UNAVAILABLE` `[ASUMSI]`.
- **Setelah sukses:** Laravel membuat token acak sekali pakai berlaku 2 menit, terikat user dan booking, menyimpan hash di `face_verifications`, dan mengembalikan token ke client. Face service tidak membuat atau menyimpan token.
- **Kegagalan:** Laravel mencatat `face_verifications` dengan `passed = false` (tanpa token) `[ASUMSI]`.

### 13.5 Perubahan Kontrak

Perubahan path, field, error, ambang, atau timeout wajib diperbarui di bagian ini sebelum kode dan dicatat sebagai handoff di `docs/HANDOFF.md` (A <-> B).
