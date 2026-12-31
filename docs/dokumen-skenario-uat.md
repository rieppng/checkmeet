# Lembar Skenario User Acceptance Testing (UAT) & Berita Acara

**Sistem Booking Ruang Meeting CheckMeet**

- **Kode Dokumen:** DOC-UAT-01
- **Versi:** 1.0 (31 Desember 2026)
- **Sumber utama:** `PRD.md` bagian 3 dan 4 (FR-01 s.d. FR-24)
- **Rujukan aturan:** `docs/business-rule-booking.md`, `docs/business-rule-checkin.md`
- **Rujukan kontrak:** `docs/API_CONTRACT.md`
- **Penguji / Penerima:** `[Nama Penguji]` / `[Nama Penerima]`
- **Tanggal Pengujian:** `[Tanggal]`
- **Lokasi Pengujian:** `[Lokasi]`

> Semua status awal `[ ]`. Isi `LULUS` atau `TEMUAN` saat pelaksanaan. Butir `[ASUMSI]` perlu dikonfirmasi sebelum dianggap final.

---

## 1. Petunjuk Pelaksanaan UAT

1. Pengujian dilakukan end-to-end pada lingkungan staging/lokal yang menyerupai kondisi operasional.
2. Setiap skenario mengacu ke FR terkait di `PRD.md`.
3. Kolom status diisi `LULUS` jika fitur berfungsi sesuai harapan, atau `TEMUAN` jika ada kendala/ketidaksesuaian.
4. Catat bukti (screenshot/log) untuk setiap temuan.

---

## 2. Matriks Skenario Pengujian Penerimaan Pengguna

### Skenario 1: Login dan RBAC (FR-01)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-01 | Login user biasa dan akses menu user | Akun role `user` | Login berhasil; menu booking dan Booking Saya tersedia; endpoint Admin HR ditolak `403` | [ ] | |
| UAT-02 | Login Admin HR | Akun role `admin_hr` | Login berhasil; dapat approve/reject dan melihat kalender | [ ] | |
| UAT-03 | Login Maintenance | Akun role `maintenance` | Login berhasil; dapat mengelola aset, log perbaikan, dan blokir slot | [ ] | |
| UAT-04 | Login Superadmin | Akun role `superadmin` | Login berhasil; dapat mengelola user, ruangan, lokasi, QR, audit log, settings | [ ] | |

### Skenario 2: Kelola User dan Ruangan (FR-02)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-05 | Superadmin tambah/ubah/nonaktifkan user | Data user baru dengan role salah satu dari 4 role | User tersimpan/berubah/nonaktif | [ ] | |
| UAT-06 | Superadmin tambah/ubah ruangan | `code`, `name`, `floor`, `capacity` | Ruangan tersimpan/berubah | [ ] | |
| UAT-07 | Booking ruangan nonaktif | Ruangan dengan `is_active = false` | Booking ditolak `ROOM_BLOCKED` | [ ] | |

### Skenario 3: Booking via QR dan Manual (FR-03, FR-04, FR-05, FR-06)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-08 | Scan QR booking ruangan | QR `booking` ruangan aktif (`qr_token` dikirim saat booking) | Form terbuka dengan ruangan terisi otomatis; booking tersimpan `booking_method = qr`, status `pending_approval`; tanpa `qr_token` ditolak `VALIDATION_ERROR` dan token salah ditolak `QR_INVALID` | [ ] | |
| UAT-09 | Booking manual sebagai alternatif | Pilih ruangan + judul + waktu lewat form manual | Booking tersimpan `booking_method = manual`, status `pending_approval`; email terkirim ke semua user `maintenance` | [ ] | |
| UAT-10 | Tolak jadwal lampau | `start_time` sudah lewat | Booking ditolak `VALIDATION_ERROR` | [ ] | |
| UAT-11 | Tolak slot bentrok | Dua request booking slot beririsan | Tepat satu sukses; lainnya `SLOT_CONFLICT` | [ ] | |
| UAT-12 | Tolak booking aktif kedua | User sudah punya booking `pending_approval`/`approved`/`checked_in`/`cancelled_requested` | Request kedua ditolak `ACTIVE_BOOKING_EXISTS` | [ ] | |

### Skenario 4: Approval, Peringatan, dan Expired (FR-07, FR-08)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-13 | Admin HR approve | Booking `pending_approval` sebelum `start_time` | Status `approved`; riwayat status dan audit tercatat | [ ] | |
| UAT-14 | Admin HR reject dengan alasan | Booking `pending_approval`, alasan diisi | Status `rejected`; alasan tampil di Booking Saya | [ ] | |
| UAT-15 | Reject tanpa alasan | Alasan kosong | Ditolak `VALIDATION_ERROR` | [ ] | |
| UAT-16 | Peringatan 20 menit sebelum mulai | Booking `pending_approval`, waktu mencapai 20 menit sebelum `start_time` | Email ke semua `admin_hr` terkirim sekali; `expiry_warning_sent_at` terisi; booking mendadak (< 20 menit) langsung dapat email | [ ] | |
| UAT-17 | Booking tidak diproses sampai mulai | Booking `pending_approval` mencapai `start_time` | Status menjadi `expired`; slot dilepas | [ ] | |

### Skenario 5: Pembatalan (FR-09, FR-10)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-18 | Batal saat pending | User membatalkan booking `pending_approval` | Status langsung `cancelled`; slot dilepas | [ ] | |
| UAT-19 | Ajukan batal saat approved | User membatalkan booking `approved` | Status `cancelled_requested`; slot tetap terkunci | [ ] | |
| UAT-20 | Admin HR setujui pembatalan | `cancel-approve` pada `cancelled_requested` | Status `cancelled`; slot dilepas | [ ] | |
| UAT-21 | Admin HR tolak pembatalan | `cancel-reject` pada `cancelled_requested` | Status kembali `approved`; jika setelah `start_time` + 15 menit, scheduler langsung check-in otomatis | [ ] | |

### Skenario 6: Booking Saya, Kalender, Aset, Blokir (FR-11, FR-12, FR-13, FR-14)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-22 | User lihat Booking Saya | Akun `user` dengan beberapa status booking | Booking aktif, riwayat, status, dan alasan penolakan tampil | [ ] | |
| UAT-23 | Kalender okupansi | Akun `admin_hr`/`maintenance`/`superadmin` | Slot terpakai per ruangan per hari/minggu tampil | [ ] | |
| UAT-24 | Maintenance kelola aset dan log | Tambah/ubah/hapus aset, tambah log perbaikan | Aset dan log tersimpan; status `ready`/`in_maintenance`/`damaged` valid | [ ] | |
| UAT-25 | Maintenance kelola blokir slot | Lihat daftar blokir (`GET /room-blocks`), buat blokir (`POST /room-blocks`), hapus blokir (`DELETE /room-blocks/{id}`) dengan rentang waktu dan alasan | Daftar blokir tampil; booking pada rentang ditolak `ROOM_BLOCKED`; blokir yang menabrak booking aktif ditolak `[ASUMSI]`; blokir terhapus lewat path id | [ ] | |

### Skenario 7: Wajah, Check-in, Geofence, QR (FR-15, FR-16, FR-17, FR-21, FR-22)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-26 | User daftar wajah | Data wajah + persetujuan | Profil wajah `pending`; embedding terenkripsi; tidak tampil di client/log | [ ] | |
| UAT-27 | Admin HR review wajah | Lihat daftar pengajuan (`GET /face-profiles`), approve/reject profil wajah; user cek status sendiri (`GET /face/me`) | Status `approved`/`rejected`; daftar dan status sendiri tampil tanpa embedding; jika belum approved, check-in terverifikasi ditolak `FACE_NOT_ENROLLED` | [ ] | |
| UAT-28 | Verifikasi wajah 1:1 | Wajah cocok / tidak cocok | Cocok menghasilkan token 2 menit; tidak cocok `FACE_MISMATCH`; token bekas/kedaluwarsa `FACE_TOKEN_INVALID` | [ ] | |
| UAT-29 | Check-in terverifikasi | Booking `approved`, dalam jendela, token wajah, QR `checkin` benar, lokasi valid | Status `checked_in`, `checkin_method = verified`; percobaan tercatat | [ ] | |
| UAT-30 | Check-in di luar jendela / QR salah | Sebelum 15 menit `[ASUMSI]` atau setelah `start_time` + 15 menit; QR booking/salah ruangan | Ditolak `CHECKIN_WINDOW_CLOSED` / `QR_INVALID` | [ ] | |
| UAT-31 | Geofence radius | Lokasi di dalam dan di luar radius, mock location, akurasi buruk | Dalam lolos; luar `OUT_OF_GEOFENCE`; mock/akurasi buruk `LOCATION_UNRELIABLE` | [ ] | |
| UAT-32 | Geofence polygon | Titik di dalam, tepi, luar polygon GeoJSON | Dalam/tepi lolos; luar `OUT_OF_GEOFENCE` | [ ] | |
| UAT-33 | Superadmin atur lokasi | Pilih `none`/`radius`/`polygon` beserta data wajib | Tersimpan; mode `none` tidak memeriksa lokasi | [ ] | |
| UAT-34 | Superadmin kelola QR | Buat/cetak/ganti QR `booking` dan `checkin` | Dua QR berbeda; QR lama langsung tidak berlaku | [ ] | |

### Skenario 8: Check-in Otomatis, Reminder, Notifikasi (FR-18, FR-19, FR-24)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-35 | Check-in otomatis | Booking `approved` melewati `start_time` + 15 menit | Status `checked_in`, `checkin_method = auto`, catatan "tanpa melakukan check-in"; push dan email ke user | [ ] | |
| UAT-36 | `cancelled_requested` tidak check-in | Booking `cancelled_requested` melewati `start_time` + 15 menit | Check-in manual/otomatis tidak berjalan | [ ] | |
| UAT-37 | Reminder akhir | Booking `checked_in` mencapai 10 menit sebelum `end_time` | Push terkirim sekali per booking; `end_reminder_sent_at` terisi | [ ] | |
| UAT-38 | Push status booking | Booking di-approve, ditolak, expired, atau keputusan pembatalan keluar `[ASUMSI]`; termasuk pembatalan disetujui dan ditolak | User mendapat push sesuai event dan template pembatalan disetujui/ditolak di `docs/template-notifikasi.md` | [ ] | |

### Skenario 9: Audit, Settings, Selesai Otomatis (FR-20, FR-23)

| ID | Langkah Uji | Data Masukan / Input | Hasil yang Diharapkan | Status | Catatan |
|---|---|---|---|---|---|
| UAT-39 | Audit log | Superadmin membuka audit log setelah aksi ubah data/status | Tercatat pelaku, waktu, dan nilai sebelum/sesudah | [ ] | |
| UAT-40 | Superadmin ubah pengaturan waktu | Ubah `hr_expiry_warning_minutes`, `checkin_open_before_minutes`, `checkin_late_minutes`, `end_reminder_minutes`, `gps_max_accuracy_m` | Nilai tersimpan dan dipakai proses berikutnya | [ ] | |
| UAT-41 | Selesai otomatis | Booking `checked_in` mencapai `end_time` | Status `completed` | [ ] | |
| UAT-42 | Batal tidak diputuskan sampai selesai | `cancelled_requested` mencapai `end_time` | Status `completed` `[ASUMSI]` | [ ] | |

---

## 3. Catatan Temuan & Umpan Balik

| No | Temuan | FR | Langkah Reproduksi | Bukti | Status |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

---

## 4. Kesimpulan Hasil Pengujian

- Total skenario: `[jumlah]`
- Lulus: `[jumlah]`
- Temuan: `[jumlah]`
- Kesimpulan: `[LULUS / BELUM LULUS]`

---

## 5. Lembar Berita Acara Penerimaan (Sign-Off Sheet)

Pada hari ini, **`[hari, tanggal]`**, bertempat di **`[lokasi]`**, telah dilakukan pengujian penerimaan sistem CheckMeet.

| Pihak Pengembang | Pihak Penerima |
|---|---|
| **`[Nama Penguji]`** | **`[Nama Penerima]`** |
| `[Jabatan]` | `[Jabatan]` |
| | |
| *(Tanda Tangan)* | *(Tanda Tangan)* |
