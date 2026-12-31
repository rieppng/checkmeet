# Data Dictionary — CheckMeet

**Sumber utama:** `PRD.md` bagian 6. **Versi 1.0 — 31 Desember 2026.** Dokumen ini adalah satu sumber skema tabel, kolom utama, enum, owner, dan default `app_settings`. Dokumen lain merujuk ke sini.

> Semua tabel memiliki `id`, `created_at`, dan `updated_at`.
> Detail tipe data, constraint panjang kolom, index, dan foreign key belum ditetapkan `PRD.md` dan ditandai `[ASUMSI]`. Enum dan nama kolom di bawah wajib persis seperti PRD.

---

## 1. `users` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `name` | Nama user |
| `email` | Email user |
| `password` | Password ter-hash |
| `role` | Salah satu: `user`, `admin_hr`, `maintenance`, `superadmin` |
| `is_active` | Status aktif akun |

Akun dibuat oleh `superadmin` `[ASUMSI]`.

---

## 2. `rooms` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `code` | Kode ruangan |
| `name` | Nama ruangan |
| `floor` | Lantai |
| `capacity` | Kapasitas |
| `is_active` | Ruangan nonaktif tidak bisa di-booking |

---

## 3. `bookings` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `user_id` | Pemilik booking |
| `room_id` | Ruangan yang di-booking |
| `title` | Judul booking |
| `start_time` | Waktu mulai |
| `end_time` | Waktu selesai |
| `status` | `pending_approval`, `approved`, `checked_in`, `cancelled_requested`, `rejected`, `cancelled`, `expired`, `completed` |
| `booking_method` | `qr` atau `manual` |
| `checkin_method` | `verified`, `auto`, atau `null` |
| `checked_in_at` | Waktu check-in |
| `note` | Catatan; untuk check-in otomatis berisi catatan "tanpa melakukan check-in" |
| `rejection_reason` | Alasan penolakan Admin HR |
| `cancel_reason` | Alasan pembatalan |
| `processed_by` | User yang memproses |
| `processed_at` | Waktu diproses |
| `expiry_warning_sent_at` | Penanda peringatan HR sudah dikirim |
| `end_reminder_sent_at` | Penanda reminder akhir sudah dikirim |

Nama status dan aturan transisi ada di `docs/ARCHITECTURE.md` dan `docs/business-rule-booking.md`.

---

## 4. `booking_status_histories` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `booking_id` | Booking terkait |
| `from_status` | Status asal |
| `to_status` | Status tujuan |
| `actor_id` | Pelaku; `null` = sistem |
| `reason` | Alasan perubahan status |

---

## 5. `room_assets` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `room_id` | Ruangan pemilik aset |
| `name` | Nama aset (proyektor, AC, TV, kursi, dll.) |
| `quantity` | Jumlah |
| `status` | `ready`, `in_maintenance`, atau `damaged` |

---

## 6. `asset_maintenance_logs` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `asset_id` | Aset terkait |
| `description` | Deskripsi perbaikan |
| `performed_by` | Pelaksana perbaikan |
| `started_at` | Waktu mulai |
| `finished_at` | Waktu selesai |

---

## 7. `room_blocks` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `room_id` | Ruangan yang diblokir |
| `start_time` | Awal blokir |
| `end_time` | Akhir blokir |
| `reason` | Alasan blokir |
| `created_by` | Pembuat blokir |

---

## 8. `audit_logs` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `actor_id` | Pelaku |
| `action` | Aksi |
| `entity_type` | Jenis entity |
| `entity_id` | ID entity |
| `before` | Nilai sebelum perubahan |
| `after` | Nilai sesudah perubahan |

---

## 9. `app_settings` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `key` | Nama pengaturan |
| `value` | Nilai pengaturan |

Default `app_settings`:

| Key | Default |
|---|---|
| `hr_expiry_warning_minutes` | 20 |
| `checkin_open_before_minutes` | 15 |
| `checkin_late_minutes` | 15 |
| `end_reminder_minutes` | 10 |
| `gps_max_accuracy_m` | 50 |

---

## 10. `room_geofences` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `room_id` | Unik, satu geofence per ruangan |
| `mode` | `none`, `radius`, atau `polygon` |
| `latitude` | Wajib untuk mode `radius` |
| `longitude` | Wajib untuk mode `radius` |
| `radius_m` | Wajib > 0 untuk mode `radius` |
| `polygon` | Minimal 3 titik, GeoJSON `[lng, lat]` untuk mode `polygon` |

---

## 11. `room_qr_codes` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `room_id` | Ruangan pemilik QR |
| `type` | `booking` atau `checkin` (dua QR berbeda) |
| `token` | Token acak tanpa data sensitif |
| `is_active` | QR nonaktif/lama tidak berlaku |

---

## 12. `face_profiles` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `user_id` | User pemilik wajah |
| `embedding` | Embedding terenkripsi, bukan foto mentah; tidak pernah dikirim ke client atau log |
| `status` | `pending`, `approved`, atau `rejected` |
| `reviewed_by` | Admin HR yang mereview |

---

## 13. `face_verifications` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `user_id` | User yang diverifikasi |
| `booking_id` | Booking terkait |
| `passed` | Hasil verifikasi |
| `score` | Skor verifikasi |
| `token_hash` | Hash token sekali pakai |
| `expires_at` | Token berlaku 2 menit |
| `used_at` | Waktu token dipakai |

---

## 14. `checkin_attempts` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `booking_id` | Booking yang dicoba check-in |
| `latitude` | Lintang lokasi |
| `longitude` | Bujur lokasi |
| `accuracy_m` | Akurasi GPS |
| `is_mock` | Penanda mock location |
| `success` | Hasil percobaan |
| `error_code` | Kode error bila gagal |

---

## 15. `device_tokens` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `user_id` | User pemilik device |
| `token` | Token perangkat |
| `platform` | Platform perangkat |

---

## 16. `notifications` — Owner A

| Kolom utama | Keterangan |
|---|---|
| `user_id` | Penerima |
| `booking_id` | Booking terkait |
| `type` | Jenis notifikasi |
| `channel` | `push` atau `email` |
| `sent_at` | Waktu kirim |
| `status` | Status pengiriman |

---

## Diagram Relasi (ringkas)

```text
users ──< bookings >── rooms
  │           │
  │           ├──< booking_status_histories
  │           ├──< checkin_attempts
  │           ├──< face_verifications
  │           └──< notifications
  │
  ├──< face_profiles
  ├──< device_tokens
  ├──< room_blocks (created_by)
  └──< audit_logs (actor_id)

rooms ──< room_assets ──< asset_maintenance_logs
rooms ──< room_blocks
rooms ──1 room_geofences
rooms ──< room_qr_codes
```

---

## Catatan untuk Agent A dan Agent B

1. Seluruh 16 tabel dimiliki Agent A (Laravel): `users`, `rooms`, `bookings`, `booking_status_histories`, `room_assets`, `asset_maintenance_logs`, `room_blocks`, `audit_logs`, `app_settings`, `room_geofences`, `room_qr_codes`, `face_profiles`, `face_verifications`, `checkin_attempts`, `device_tokens`, `notifications`.
2. Agent B (React/Flutter) mengakses data hanya lewat API Laravel `/api/v1`; Agent B tidak mengakses database langsung.
3. Face service milik Agent B tidak menyimpan gambar/embedding secara persisten; Laravel menyimpan embedding terenkripsi di `face_profiles` lewat kontrak internal `docs/API_CONTRACT.md` bagian 13 `[ASUMSI]`.
4. Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A.
5. Perubahan schema oleh Agent A diminta/dicatat lewat `docs/HANDOFF.md`; migrasi yang sudah di-merge tidak diubah, buat migrasi baru.
6. Lihat `docs/ARCHITECTURE.md` untuk state machine, face service, geofence, dan keamanan; lihat `docs/API_CONTRACT.md` untuk kontrak endpoint dan kontrak internal face service.
