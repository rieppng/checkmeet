# Aturan Bisnis: Wajah, QR, Check-in, Geofence, dan Notifikasi

**Sumber utama:** `PRD.md` bagian 3, 4, 6, 8, dan 9. **Versi 1.0 — 31 Desember 2026.**

- **Kode Dokumen:** BR-CHECKIN-01
- **Owner aturan:** Agent A (backend Laravel) dan Agent B (face service, Flutter, React non-Admin-HR) sesuai `PRD.md` bagian 9
- **Rujukan skema:** `docs/data-skema-Tabel-database.md`
- **Rujukan API:** `docs/API_CONTRACT.md`
- **Rujukan task:** `docs/TASKS.md`

> Tanda `[ASUMSI]` = belum dikonfirmasi pemilik produk; lihat `PRD.md` bagian 10.

---

## 1. Latar Belakang & Tujuan

Dokumen ini mengatur kehadiran yang dapat dibedakan antara check-in terverifikasi dan otomatis:

1. Pendaftaran wajah user dan persetujuan Admin HR.
2. Verifikasi wajah 1:1 sebelum scan QR check-in.
3. Check-in terverifikasi memakai token wajah, QR check-in ruangan, dan lokasi sesuai geofence.
4. Check-in otomatis bagi booking `approved` yang tidak check-in sampai `start_time` + 15 menit.
5. Reminder akhir dan notifikasi status.
6. Keamanan QR statis dan validasi lokasi di server.

Aturan booking, approval, dan pembatalan ada di `docs/business-rule-booking.md`.

---

## 2. Definisi & Notasi

| Istilah | Definisi |
|---|---|
| Check-in terverifikasi | `checked_in` dengan `checkin_method = verified` |
| Check-in otomatis | `checked_in` dengan `checkin_method = auto`, catatan "tanpa melakukan check-in" |
| Token wajah | Token sekali pakai berlaku 2 menit, terikat user dan booking; disimpan sebagai `token_hash` |
| QR booking | QR untuk membuka form booking dengan ruangan terisi otomatis |
| QR check-in | QR ruangan untuk check-in; berbeda dari QR booking |
| Geofence | Aturan lokasi per ruangan: `none`, `radius`, atau `polygon` |
| Reminder akhir | Push 10 menit sebelum `end_time` |

Default `app_settings` terkait:

| Key | Default |
|---|---|
| `checkin_open_before_minutes` | 15 |
| `checkin_late_minutes` | 15 |
| `end_reminder_minutes` | 10 |
| `gps_max_accuracy_m` | 50 |

---

## 3. Rumus & Formalisasi Logika

### A. Pendaftaran wajah (FR-15) `[ASUMSI]`

1. User (Flutter B) mendaftar wajah sekali dan memberikan persetujuan lewat `POST /face/enroll`.
2. Laravel (Agent A) memanggil face service (Agent B) lewat kontrak internal `docs/API_CONTRACT.md` bagian 13, lalu menyimpan embedding terenkripsi di `face_profiles`.
3. Status awal `pending`; Admin HR (React B) menyetujui (`approved`) atau menolak (`rejected`) lewat `POST /face-profiles/{id}/review`.
4. Tanpa wajah berstatus `approved`, booking `approved` tidak bisa check-in terverifikasi.
5. Embedding tidak pernah dikirim ke client atau ditulis ke log. Foto mentah tidak disimpan; face service tidak menyimpan gambar/embedding secara persisten `[ASUMSI]`.
6. Embedding dihapus saat akun dihapus (Laravel menghapus `face_profiles`).

### B. Verifikasi wajah 1:1 (FR-16) `[ASUMSI]`

1. Dilakukan sebelum scan QR check-in lewat `POST /bookings/{id}/face-verify` (Laravel A).
2. Laravel memanggil face service lewat kontrak internal bagian 13; face service melakukan verifikasi 1:1 dengan liveness dasar.
3. Jika lulus: Laravel membuat token sekali pakai berlaku 2 menit, terikat user dan booking (face service tidak membuat token).
4. Token disimpan sebagai `token_hash` di `face_verifications` bersama `expires_at` dan `used_at`.
5. Jika gagal: `FACE_MISMATCH`; jika wajah belum approved: `FACE_NOT_ENROLLED`; jika face service tidak merespons/timeout: `FACE_SERVICE_UNAVAILABLE`.

### C. Check-in QR dan lokasi (FR-17)

Syarat check-in terverifikasi:
1. Booking berstatus `approved`.
2. Waktu check-in berada dalam jendela: dari 15 menit sebelum `start_time` `[ASUMSI]` sampai 15 menit sesudah `start_time`.
3. Token wajah valid: belum habis, belum terpakai, dan milik user serta booking yang sama.
4. QR yang di-scan adalah QR `checkin` ruangan yang benar; QR salah/nonaktif/beda ruangan -> `QR_INVALID`.
5. Lokasi valid sesuai mode geofence ruangan.
6. Hasil: `status = checked_in`, `checkin_method = verified`, `checked_in_at` terisi.
7. Setiap percobaan dicatat di `checkin_attempts` (`latitude`, `longitude`, `accuracy_m`, `is_mock`, `success`, `error_code`).

Di luar jendela check-in -> `CHECKIN_WINDOW_CLOSED`. Status booking bukan `approved` -> `INVALID_STATE_TRANSITION`.

### D. Check-in otomatis (FR-18)

1. Booking yang masih `approved` setelah `start_time` + 15 menit (`checkin_late_minutes`) menjadi `checked_in`.
2. `checkin_method = auto`, `note` berisi catatan "tanpa melakukan check-in".
3. Sistem mengirim push dan email ke user.
4. Selama `cancelled_requested`, check-in manual dan otomatis tidak berjalan.
5. Jika pembatalan ditolak setelah `start_time` + 15 menit, scheduler langsung menjalankan check-in otomatis.
6. Booking `checked_in` tidak bisa dibatalkan `[ASUMSI]`.

### E. Reminder akhir (FR-19)

1. Push dikirim 10 menit sebelum `end_time` (`end_reminder_minutes`).
2. Hanya untuk booking `checked_in`.
3. Dikirim sekali per booking; catat `end_reminder_sent_at`.

### F. Selesai otomatis (FR-20, milik Agent A)

Booking `checked_in` menjadi `completed` pada `end_time`. Perubahan status dilakukan lewat booking service Agent A.

### G. Geofence (FR-21)

| Mode | Data wajib | Validasi |
|---|---|---|
| `none` | - | Lokasi tidak diperiksa |
| `radius` | `latitude`, `longitude`, `radius_m > 0` | Jarak Haversine ≤ `radius_m` |
| `polygon` | Minimal 3 titik, format GeoJSON `[lng, lat]` | Point-in-polygon (ray casting); titik di tepi dianggap di dalam |

Aturan tambahan:
1. Untuk `radius` dan `polygon`: tolak mock location (`is_mock`) dan akurasi GPS lebih buruk dari `gps_max_accuracy_m` `[ASUMSI]` -> `LOCATION_UNRELIABLE`.
2. Di luar area -> `OUT_OF_GEOFENCE`.
3. GPS tidak dipakai untuk membedakan lantai.
4. Mode `none` tidak membuktikan lokasi.
5. QR dapat difoto, sehingga QR saja tidak pernah cukup untuk check-in pada mode `radius`/`polygon`.

### H. QR statis (FR-22)

1. Tiap ruangan punya QR `booking` dan QR `checkin` (dua QR berbeda).
2. Superadmin membuat, mencetak, dan mengganti QR.
3. Token acak tanpa data sensitif.
4. Saat QR diganti, QR lama langsung tidak berlaku (`is_active`).

### I. Notifikasi (FR-18, FR-19, FR-24)

1. Push dan email dikirim lewat queue dengan retry `[ASUMSI]`.
2. Setiap pengiriman dicatat di `notifications` (`channel`: `push`/`email`, `sent_at`, `status`).
3. Push memakai Firebase Cloud Messaging `[ASUMSI]` dan token dari `device_tokens`.
4. User mendapat push saat booking di-approve, ditolak, expired, atau keputusan pembatalan keluar `[ASUMSI]` (trigger dan pengiriman di backend Laravel Agent A; Flutter Agent B menerima/menampilkan).
5. Detail template dan event: `docs/template-notifikasi.md`.

### J. Scheduler Laravel (Agent A)

| Proses | Kondisi | Aksi |
|---|---|---|
| Check-in otomatis | Masih `approved` setelah `start_time` + `checkin_late_minutes` | Ubah ke `checked_in` `auto` lewat booking service; push dan email user |
| Reminder akhir | Booking `checked_in` pada `end_time` - `end_reminder_minutes` | Push user sekali per booking |

Scheduler berjalan tiap menit `[ASUMSI]`, idempoten, dan memakai lock.

---

## 4. Mekanisme & Syarat Eksekusi Sistem (Backend Guide Agent A & Face Service Guide Agent B)

1. **Face service internal.** Implementasi Python/FastAPI milik Agent B; hanya dapat diakses dari jaringan internal; model pre-trained tanpa retraining per user `[ASUMSI]`; kontrak di `docs/API_CONTRACT.md` bagian 13.
2. **Privasi.** Laravel menyimpan embedding terenkripsi, bukan foto mentah. Embedding tidak pernah dikirim ke client atau ditulis ke log. Ada persetujuan user saat pendaftaran dan penghapusan saat akun dihapus.
3. **Validasi server.** Semua validasi wajah, token, QR, jendela waktu, dan lokasi dilakukan di server Laravel milik Agent A.
4. **Rate limit.** Berlaku pada verifikasi wajah dan check-in di Laravel.
5. **Token sekali pakai.** Token wajah dibuat Laravel, disimpan sebagai hash, berlaku 2 menit, terikat user dan booking.
6. **Booking service.** Seluruh scheduler (termasuk check-in otomatis dan reminder) berjalan di Laravel Agent A dan mengubah status lewat booking service; tidak ada perubahan status langsung dari React/Flutter/face service.
7. **Audit.** Laravel Agent A mencatat semua aksi ubah data/status ke `audit_logs` (FR-23); face service tidak mengubah data bisnis.
8. **Kontrak.** Semua endpoint dan error code mengikuti `docs/API_CONTRACT.md`; kontrak internal face service di bagian 13.

---

## 5. Validasi & Error Code

Format error: `{ "code": "SLOT_CONFLICT", "message": "...", "errors": {} }`.

| Kondisi | HTTP | Error code |
|---|---|---|
| Token auth tidak valid | 401 | `UNAUTHENTICATED` |
| Role atau kepemilikan tidak sesuai | 403 | `FORBIDDEN` |
| Booking/ruangan/data tidak ditemukan | 404 | `NOT_FOUND` |
| Input tidak valid | 422 | `VALIDATION_ERROR` |
| Status tidak mengizinkan aksi | 409 | `INVALID_STATE_TRANSITION` |
| QR salah, nonaktif, atau beda ruangan | 422 | `QR_INVALID` |
| Wajah belum terdaftar/disetujui | 422 | `FACE_NOT_ENROLLED` |
| Verifikasi wajah gagal | 422 | `FACE_MISMATCH` |
| Token wajah habis, terpakai, atau bukan miliknya | 422 | `FACE_TOKEN_INVALID` |
| Di luar jendela check-in | 409 | `CHECKIN_WINDOW_CLOSED` |
| Di luar area geofence | 422 | `OUT_OF_GEOFENCE` |
| Mock location atau akurasi buruk | 422 | `LOCATION_UNRELIABLE` |
| Face service tidak merespons | 503 | `FACE_SERVICE_UNAVAILABLE` |

---

## 6. Skenario Pengujian & Matriks Test Case

Status diisi saat pengujian.

| ID Test | Skenario | Input / Kondisi | Hasil yang Diharapkan | Status |
|---|---|---|---|---|
| TC-CHK-01 | Daftar wajah | User setuju dan kirim data wajah | `face_profiles` status `pending`; embedding terenkripsi; tidak ada embedding di respons/log | [ ] |
| TC-CHK-02 | Review wajah | Admin HR approve/reject | Status `approved`/`rejected`; `reviewed_by` terisi | [ ] |
| TC-CHK-03 | Belum punya wajah approved | Booking `approved`, user belum punya wajah approved, verifikasi wajah | Ditolak `FACE_NOT_ENROLLED` | [ ] |
| TC-CHK-04 | Verifikasi wajah gagal | Wajah tidak cocok | Ditolak `FACE_MISMATCH` | [ ] |
| TC-CHK-05 | Verifikasi wajah lulus | Wajah cocok, liveness lulus | Token berlaku 2 menit, terikat user dan booking | [ ] |
| TC-CHK-06 | Token wajah kedaluwarsa | Pakai token setelah 2 menit | Ditolak `FACE_TOKEN_INVALID` | [ ] |
| TC-CHK-07 | Token wajah dipakai ulang | Pakai token yang sama dua kali | Pemakaian kedua ditolak `FACE_TOKEN_INVALID` | [ ] |
| TC-CHK-08 | Token wajah milik orang lain | Token user/booking lain | Ditolak `FACE_TOKEN_INVALID` | [ ] |
| TC-CHK-09 | Check-in terverifikasi valid | Booking `approved`, dalam jendela, token valid, QR check-in benar, lokasi valid | `checked_in`, `checkin_method = verified` | [ ] |
| TC-CHK-10 | Check-in di luar jendela | Sebelum 15 menit atau setelah `start_time` + 15 menit | Ditolak `CHECKIN_WINDOW_CLOSED` | [ ] |
| TC-CHK-11 | QR check-in salah | QR booking dipakai untuk check-in, QR nonaktif, atau beda ruangan | Ditolak `QR_INVALID` | [ ] |
| TC-CHK-12 | QR diganti | Superadmin ganti QR | QR lama langsung tidak berlaku; QR baru aktif | [ ] |
| TC-CHK-13 | Geofence `none` | Lokasi di luar mana pun | Lokasi tidak diperiksa; check-in tetap butuh token, QR, jendela | [ ] |
| TC-CHK-14 | Geofence `radius` di dalam | Jarak Haversine ≤ `radius_m` | Lolos validasi lokasi | [ ] |
| TC-CHK-15 | Geofence `radius` di luar | Jarak > `radius_m` | Ditolak `OUT_OF_GEOFENCE` | [ ] |
| TC-CHK-16 | Geofence `polygon` | Titik di dalam, di tepi, dan di luar | Dalam dan tepi lolos; luar `OUT_OF_GEOFENCE` | [ ] |
| TC-CHK-17 | Mock location | `is_mock = true` pada mode `radius`/`polygon` | Ditolak `LOCATION_UNRELIABLE` | [ ] |
| TC-CHK-18 | Akurasi buruk | `accuracy_m` > `gps_max_accuracy_m` pada mode `radius`/`polygon` | Ditolak `LOCATION_UNRELIABLE` | [ ] |
| TC-CHK-19 | Check-in otomatis | Booking `approved` melewati `start_time` + 15 menit | `checked_in`, `auto`, catatan "tanpa melakukan check-in"; push dan email user | [ ] |
| TC-CHK-20 | `cancelled_requested` tidak check-in | Booking `cancelled_requested` melewati `start_time` + 15 menit | Tidak ada check-in manual/otomatis | [ ] |
| TC-CHK-21 | Batal ditolak setelah telat | Pembatalan ditolak setelah `start_time` + 15 menit | Scheduler langsung menjalankan check-in otomatis | [ ] |
| TC-CHK-22 | Reminder akhir | Booking `checked_in` mencapai 10 menit sebelum `end_time` | Push sekali; `end_reminder_sent_at` terisi; tidak dikirim ulang | [ ] |
| TC-CHK-23 | Selesai otomatis | Booking `checked_in` mencapai `end_time` | Status `completed` | [ ] |
| TC-CHK-24 | Face service mati | Face service tidak merespons | Ditolak `FACE_SERVICE_UNAVAILABLE` (503) | [ ] |
| TC-CHK-25 | Percobaan check-in tercatat | Check-in gagal/berhasil | Baris `checkin_attempts` tercatat dengan `success` dan `error_code` | [ ] |
| TC-CHK-26 | Booking belum approved | Check-in pada `pending_approval`/`cancelled_requested` | Ditolak `INVALID_STATE_TRANSITION` | [ ] |

---

## 7. Keputusan Terbaru & Hal yang Belum Diputuskan

Mengikuti `PRD.md` bagian 10. Butir yang masih `[ASUMSI]`:
1. User mendaftar wajah, Admin HR menyetujui.
2. Perlu liveness dasar; token berlaku 2 menit.
3. Check-in boleh mulai 15 menit sebelum `start_time`.
4. Batas akurasi GPS 50 m; lokasi palsu ditolak.
5. Blokir maintenance menabrak booking aktif: blokir ditolak.
6. Permintaan batal tidak diputuskan sampai selesai: menjadi `completed`.
7. Boleh batal setelah check-in (termasuk otomatis): tidak.
8. Push saat status booking berubah: ya.
9. Database, push provider, face service, zona waktu mengikuti `PRD.md` bagian 1.2 dan 7.
