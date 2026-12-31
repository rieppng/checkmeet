# Arsitektur CheckMeet

**Sumber utama:** `PRD.md`. Dokumen ini merinci komponen, struktur folder, data model, state machine, scheduler/queue, face service, geofence, dan keamanan. Jika ada perbedaan, `PRD.md` yang berlaku.

**Status kode:** repository saat ini belum berisi kode aplikasi. Struktur folder di bawah adalah target usulan `[ASUMSI]` sampai struktur project dibuat pada Gate 1.

---

## 1. Komponen Sistem

| Komponen | Teknologi | Pengguna | Owner | Catatan |
|---|---|---|---|---|
| Backend API | Laravel, REST API `/api/v1`, Sanctum, Queue, Scheduler | Semua | A | Seluruh endpoint, migrasi/basis data, service, scheduler, queue, notifikasi, QR, geofence, wajah, check-in |
| Web dashboard | React JS | `admin_hr`, `maintenance`, `superadmin` | A + B | A: halaman Admin HR. B: setup awal (kerangka, routing, layout, login bersama, API client), Maintenance, Superadmin, review wajah (`admin_hr`) |
| Mobile | Flutter | `user` | B | Seluruh aplikasi: login, form booking QR/manual, Booking Saya, pembatalan, scanner QR, wajah, check-in GPS, push |
| Face service | Python/FastAPI, model pre-trained, tanpa retraining per user `[ASUMSI]` | Internal, dipanggil Laravel | B | Implementasi; kontrak dan pemanggil di Laravel milik A; hanya dapat diakses dari jaringan internal |
| Push notification | Firebase Cloud Messaging `[ASUMSI]` | `user` | A | Pengiriman lewat queue Laravel; Flutter B menerima/menampilkan |
| Database | Ikuti yang sudah ada di repository; jika belum ada, MySQL 8 `[ASUMSI]` | Backend | A | Seluruh data dan migrasi Laravel; B tidak mengakses DB langsung |
| Email | Queue Laravel `[ASUMSI]` | Internal | A | Pengiriman notifikasi email lewat Laravel |

Batas kepemilikan utama:
- Agent A pemilik seluruh tabel database Laravel (16 tabel) sesuai `docs/data-skema-Tabel-database.md`.
- Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A; face service tidak pernah mengubah data atau status booking.
- Layar React buatan Agent B (setup awal, Maintenance, Superadmin, review wajah `admin_hr`) dan seluruh aplikasi Flutter memakai API milik Agent A.
- Agent A memanggil face service milik Agent B lewat kontrak internal `docs/API_CONTRACT.md` bagian 13.
- Perubahan schema atau API milik agent lain diminta lewat `docs/HANDOFF.md`.

---

## 2. Struktur Folder Target `[ASUMSI]`

```text
checkmeet/
├── backend/                         # Laravel REST API /api/v1
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/V1/  # Controller per resource
│   │   │   ├── Middleware/          # Auth Sanctum, RBAC role
│   │   │   └── Requests/            # Validasi input
│   │   ├── Models/                  # Eloquent model semua tabel
│   │   ├── Policies/                # Otorisasi kepemilikan/role
│   │   ├── Services/                # BookingService, NotificationService, FaceServiceClient, dll. (A)
│   │   ├── Jobs/                    # Job queue email/push (A)
│   │   └── Console/Commands/        # Command scheduler (A)
│   ├── database/
│   │   ├── migrations/              # Satu sumber skema: docs/data-skema-Tabel-database.md
│   │   └── seeders/                 # Seed users, rooms, app_settings
│   ├── routes/api.php               # Prefix /api/v1
│   └── tests/
├── web/                             # React JS dashboard
│   └── src/
│       ├── pages/                   # Admin HR (A); Maintenance, Superadmin, review wajah (B)
│       ├── components/
│       ├── layouts/                 # Setup awal/layout/login bersama (B)
│       ├── routes/
│       └── services/                # Pemanggil API /api/v1 (B)
├── mobile/                          # Flutter app user (B)
│   └── lib/
│       ├── features/                # auth, booking, my_bookings, qr, face, checkin, notifications
│       ├── core/
│       └── services/
├── face-service/                    # Python/FastAPI, internal (B)
│   ├── app/
│   └── tests/
├── docs/                            # Dokumen projekt
└── ref/                             # Panduan kerja tim
```

---

## 3. Data Model

Skema lengkap, daftar kolom, enum, owner tabel, dan default `app_settings` adalah satu sumber di `docs/data-skema-Tabel-database.md`. Dokumen lain merujuk ke sana.

Ringkasan pembagian owner:

| Owner | Tabel |
|---|---|
| A | Seluruh 16 tabel Laravel: `users`, `rooms`, `bookings`, `booking_status_histories`, `room_assets`, `asset_maintenance_logs`, `room_blocks`, `audit_logs`, `app_settings`, `room_geofences`, `room_qr_codes`, `face_profiles`, `face_verifications`, `checkin_attempts`, `device_tokens`, `notifications` |
| B | Tidak ada; React/Flutter mengakses data lewat API A dan face service tidak menyimpan data bisnis |

Semua tabel memiliki `id`, `created_at`, `updated_at`.

---

## 4. State Machine Booking

Nama enum `bookings.status` harus persis berikut:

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
4. Permintaan batal yang belum diputuskan sampai `end_time` menjadi `completed` dengan catatan `[ASUMSI]`.
5. Booking `checked_in` tidak bisa dibatalkan `[ASUMSI]`.

Semua perubahan status dilakukan lewat booking service milik Agent A, termasuk oleh seluruh scheduler Laravel. Agent B (React/Flutter) memanggil API Laravel milik Agent A; face service tidak pernah mengubah status booking. Perubahan status dicatat ke `booking_status_histories` dan `audit_logs` (FR-23).

---

## 5. Scheduler dan Queue

### 5.1 Scheduler `[ASUMSI]` berjalan tiap menit

| Proses | Owner | Kondisi | Aksi | Idempotensi |
|---|---|---|---|---|
| Peringatan HR | A | Booking `pending_approval`, `hr_expiry_warning_minutes` (default 20) sebelum `start_time` | Email ke semua `admin_hr`; jika booking diajukan kurang dari 20 menit sebelum mulai, email langsung dikirim | Sekali per booking, catat `expiry_warning_sent_at` |
| Expired | A | `pending_approval` mencapai `start_time` | Ubah ke `expired` | Cek status di dalam lock |
| Selesai otomatis | A | `checked_in` mencapai `end_time`; `cancelled_requested` mencapai `end_time` | Ubah ke `completed` (aturan `cancelled_requested` `[ASUMSI]`) | Cek status di dalam lock |
| Check-in otomatis | A | Masih `approved` setelah `start_time` + `checkin_late_minutes` (default 15) | Ubah ke `checked_in`, `checkin_method = auto`, catatan "tanpa melakukan check-in"; push dan email ke user | Hanya untuk `approved`; lewati `cancelled_requested`; cek status di dalam lock |
| Reminder akhir | A | Booking `checked_in` 10 menit (`end_reminder_minutes`) sebelum `end_time` | Push ke user | Sekali per booking, catat `end_reminder_sent_at` |

Seluruh scheduler berjalan di Laravel milik Agent A dan mengubah status lewat booking service yang sama. Scheduler harus idempoten dan memakai lock yang sama dengan transisi status.

### 5.2 Queue

- Email dan push dikirim lewat queue dengan retry `[ASUMSI]`.
- Pengiriman push memakai Firebase Cloud Messaging `[ASUMSI]` dan token dari `device_tokens`.
- Setiap pengiriman dicatat di tabel `notifications` (`channel`: `push`/`email`, `sent_at`, `status`).
- Trigger dan pengiriman notifikasi (email/push) ada di Laravel milik Agent A (FR-24). Flutter milik Agent B mendaftarkan device token dan menampilkan push. Detail event dan template ada di `docs/template-notifikasi.md`.

---

## 6. Face Service dan Verifikasi Wajah

- Face service adalah layanan internal Python/FastAPI milik Agent B, model pre-trained, tanpa retraining per user `[ASUMSI]`. Kontrak dan pemanggilnya ada di Laravel milik Agent A (`docs/API_CONTRACT.md` bagian 13).
- Hanya dapat diakses dari jaringan internal. Jika tidak merespons atau timeout, API Laravel mengembalikan `FACE_SERVICE_UNAVAILABLE` (HTTP 503).
- Face service tidak menyimpan gambar/embedding secara persisten; Laravel menyimpan embedding terenkripsi di `face_profiles` `[ASUMSI]` (lihat opsi di `docs/daftar-asumsi.md`).
- Alur pendaftaran (FR-15):
  1. User (Flutter B) mendaftar wajah lewat `POST /face/enroll` (Laravel A) dengan persetujuan user.
  2. Laravel A memanggil `POST /internal/v1/enroll` ke face service B, menerima embedding, lalu menyimpan embedding terenkripsi di `face_profiles` dengan status `pending`.
  3. Admin HR (React B) melihat daftar pengajuan lewat `GET /face-profiles` dan mereview lewat `POST /face-profiles/{id}/review` menjadi `approved` atau `rejected`; user dapat melihat status profilnya sendiri lewat `GET /face/me` tanpa embedding.
  4. Tanpa wajah berstatus `approved`, booking `approved` tidak bisa check-in terverifikasi `[ASUMSI]`.
- Alur verifikasi (FR-16):
  1. Dilakukan sebelum scan QR lewat `POST /bookings/{id}/face-verify` (Laravel A).
  2. Laravel A memanggil `POST /internal/v1/verify` ke face service B untuk verifikasi 1:1 dengan liveness dasar `[ASUMSI]`.
  3. Jika lulus, Laravel A menghasilkan token sekali pakai berlaku 2 menit, terikat pada user dan booking. Token disimpan sebagai `token_hash` di `face_verifications` beserta `expires_at` dan `used_at`; face service tidak membuat token.
  4. Jika gagal mengembalikan `FACE_MISMATCH`; jika token habis/terpakai/bukan miliknya saat check-in mengembalikan `FACE_TOKEN_INVALID`.
- Embedding tidak pernah dikirim ke client atau ditulis ke log. Foto mentah tidak disimpan.
- Penghapusan saat akun dihapus menjadi bagian dari aturan privasi (Laravel menghapus `face_profiles`; face service tidak menyimpan data persisten) `[ASUMSI]`. Detail kontrak ada di `docs/API_CONTRACT.md` bagian 9 dan 13.

---

## 7. Geofence

Mode geofence per ruangan disimpan di `room_geofences` (`room_id` unik):

| Mode | Data wajib | Validasi |
|---|---|---|
| `none` | - | Lokasi tidak diperiksa |
| `radius` | `latitude`, `longitude`, `radius_m > 0` | Jarak Haversine ≤ `radius_m` |
| `polygon` | Minimal 3 titik, format GeoJSON `[lng, lat]` | Point-in-polygon (ray casting); titik di tepi dianggap di dalam |

Aturan tambahan:
- Untuk `radius` dan `polygon`: tolak mock location dan akurasi GPS lebih buruk dari `gps_max_accuracy_m` (default 50) `[ASUMSI]`.
- GPS tidak dipakai untuk membedakan lantai.
- Mode `none` tidak membuktikan lokasi.
- Validasi geofence dijalankan di server Laravel milik Agent A saat check-in (FR-17) dan dicatat di `checkin_attempts`.
- Superadmin (React B) mengatur mode lokasi lewat API Laravel `GET/PUT /rooms/{id}/geofence` (FR-21).

---

## 8. Keamanan

### 8.1 Auth dan RBAC
- Token Sanctum untuk semua endpoint terautentikasi.
- Role: `user`, `admin_hr`, `maintenance`, `superadmin`.
- Akses di luar role ditolak `FORBIDDEN` (HTTP 403); token tidak valid `UNAUTHENTICATED` (HTTP 401).
- Akses data milik user lain (misal booking milik user lain) ditolak `FORBIDDEN`.

### 8.2 Anti-race condition (FR-05, FR-06, FR-14)
- Pembuatan booking memakai satu DB transaction.
- `lockForUpdate` pada baris user, lalu baris room (urutan selalu sama), baru cek booking aktif, overlap, dan blokir.
- Overlap: `existing.start_time < new.end_time` dan `existing.end_time > new.start_time`.
- Booking aktif: `pending_approval`, `approved`, `checked_in`, `cancelled_requested`.
- Blokir slot dan perubahan status juga memakai lock. Scheduler idempoten.

### 8.3 Anti-spoofing dasar
- Liveness dasar pada verifikasi wajah `[ASUMSI]`.
- Penolakan mock location dan akurasi GPS buruk pada geofence `radius`/`polygon` `[ASUMSI]`.
- Token wajah sekali pakai, berlaku 2 menit, terikat user dan booking.
- Rate limit pada verifikasi wajah dan check-in.
- Semua validasi dilakukan di server.

### 8.4 Privasi
- Simpan embedding terenkripsi, bukan foto mentah.
- Embedding tidak pernah dikirim ke client atau ditulis ke log.
- Ada persetujuan user saat pendaftaran dan penghapusan saat akun dihapus.
- Face service hanya dapat diakses dari jaringan internal.

### 8.5 Keamanan QR statis
- Token acak tanpa data sensitif.
- Dapat diganti Superadmin; QR lama langsung tidak berlaku (FR-22).
- QR booking dan QR check-in adalah dua QR berbeda.
- QR dapat difoto, sehingga QR saja tidak pernah cukup untuk check-in pada mode `radius`/`polygon`.
- Mode `none` tidak membuktikan lokasi.

### 8.6 Audit dan error
- Aksi ubah data dan perubahan status tercatat di `audit_logs` (pelaku, waktu, nilai sebelum/sesudah).
- Format error API: `{ "code": "...", "message": "...", "errors": {} }`; daftar kode lengkap di `docs/API_CONTRACT.md`.

---

## 9. Batasan Lintas Agent

- Agent A memiliki seluruh backend Laravel (API, migrasi, scheduler, queue, notifikasi, QR, geofence, wajah, check-in) dan halaman React Admin HR.
- Agent B memiliki seluruh Flutter, setup awal React, halaman React Maintenance/Superadmin/review wajah, dan face service Python/FastAPI.
- Kontrak API, perubahan schema, dan kontrak internal face service milik agent lain harus diminta lewat `docs/HANDOFF.md`.
- Perubahan kontrak diperbarui di `docs/API_CONTRACT.md` sebelum kode.
- Migrasi yang sudah di-merge tidak diubah; buat migrasi baru.
- Detail pembagian task dan Gate 1 ada di `docs/TASKS.md`.
- Assumption yang belum final tetap ditandai `[ASUMSI]` dan merujuk `PRD.md` bagian 10 serta `docs/daftar-asumsi.md`.
