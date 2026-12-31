# Aturan Bisnis: Booking, Approval, Pembatalan, dan Waktu

**Sumber utama:** `PRD.md` bagian 3, 4, 5, 6, 8, dan 9. **Versi 1.0 — 31 Desember 2026.**

- **Kode Dokumen:** BR-BOOKING-01
- **Owner aturan:** Agent A (backend Laravel); UI terkait milik Agent A (React Admin HR) atau Agent B (React lain/Flutter) sesuai `PRD.md` bagian 9
- **Rujukan skema:** `docs/data-skema-Tabel-database.md`
- **Rujukan API:** `docs/API_CONTRACT.md`
- **Rujukan task:** `docs/TASKS.md`

> Tanda `[ASUMSI]` = belum dikonfirmasi pemilik produk; lihat `PRD.md` bagian 10.

---

## 1. Latar Belakang & Tujuan

CheckMeet adalah sistem booking ruang meeting dengan approval Admin HR dan check-in terverifikasi (wajah, QR statis, lokasi). Aturan di dokumen ini memastikan:

1. Tidak ada dua booking yang tumpang tindih pada ruangan yang sama.
2. Pengajuan booking mudah lewat scan QR ruangan, dengan form manual sebagai alternatif.
3. Hanya ada satu booking aktif per user.
4. Approval, pembatalan, dan perubahan status mengikuti state machine yang sama.
5. Jadwal lampau ditolak dan booking yang tidak diproses sampai `start_time` menjadi `expired`.

Aturan check-in, wajah, QR check-in, geofence, dan notifikasi check-in ada di `docs/business-rule-checkin.md`.

---

## 2. Definisi & Notasi

| Istilah | Definisi |
|---|---|
| Booking aktif | Booking berstatus `pending_approval`, `approved`, `checked_in`, atau `cancelled_requested` |
| Mengunci slot | Status `pending_approval`, `approved`, `checked_in`, `cancelled_requested` |
| Overlap | `existing.start_time < new.end_time` dan `existing.end_time > new.start_time` |
| `booking_method` | `qr` (scan QR ruangan) atau `manual` (form manual) |
| Booking lampau | `start_time` atau rentang jadwal yang sudah lewat |
| Gate 1 | Syarat wajib sebelum integrasi Agent B, lihat `docs/TASKS.md` |

Status `bookings.status`:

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

---

## 3. Rumus & Formalisasi Logika

### A. Anti-bentrok (FR-05)

Dua booking dianggap beririsan jika:

```text
existing.start_time < new.end_time AND existing.end_time > new.start_time
```

Dua request bersamaan untuk slot yang beririsan harus menghasilkan tepat satu sukses. Jadwal lampau ditolak.

### B. Satu booking aktif (FR-06)

Request booking kedua ditolak selama user masih memiliki booking berstatus `pending_approval`, `approved`, `checked_in`, atau `cancelled_requested`.

### C. Pembuatan booking (FR-03, FR-04)

1. Booking dari scan QR ruangan tersimpan dengan `booking_method = qr`; ruangan terisi otomatis dari QR.
2. Booking manual adalah alternatif, bukan pilihan utama; tersimpan dengan `booking_method = manual`.
3. Booking manual memicu email ke semua user dengan role `maintenance` (FR-04).
4. Booking baru selalu mulai dari status `pending_approval` dan slot terkunci.
5. Ruangan nonaktif tidak bisa di-booking.
6. Booking pada rentang yang diblokir Maintenance ditolak (FR-14).
7. `booking_method = qr` wajib menyertakan `qr_token`; token divalidasi terhadap `room_qr_codes` (QR `booking` aktif milik ruangan yang dipilih). `qr_token` kosong -> `VALIDATION_ERROR`; token salah/nonaktif/beda ruangan -> `QR_INVALID`. `qr_token` tidak disimpan di `bookings`.
8. `booking_method = manual` tidak memakai `qr_token` `[ASUMSI]`.

### D. State machine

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
3. Jika pembatalan ditolak setelah `start_time` + 15 menit, scheduler Laravel (Agent A) langsung menjalankan check-in otomatis.
4. Permintaan batal yang belum diputuskan sampai `end_time` menjadi `completed` dengan catatan `[ASUMSI]`.
5. Booking `checked_in` tidak bisa dibatalkan `[ASUMSI]`.

### E. Approval dan reject Admin HR (FR-07)

1. Approve atau reject hanya dari `pending_approval` sebelum `start_time`.
2. Reject wajib memiliki alasan (`rejection_reason`).
3. Approve mengubah status menjadi `approved`; reject menjadi `rejected`.
4. Approve/reject hanya dapat dilakukan role `admin_hr`.

### F. Pembatalan (FR-09, FR-10)

1. User dapat membatalkan booking miliknya sendiri.
2. Batal saat `pending_approval` langsung menjadi `cancelled` tanpa persetujuan.
3. Batal saat `approved` menjadi `cancelled_requested`; slot tetap terkunci.
4. Admin HR menyetujui pembatalan -> `cancelled`, slot dilepas.
5. Admin HR menolak pembatalan -> kembali `approved`.

### G. Booking manual (FR-04)

1. User memilih ruangan dan mengisi form manual.
2. Booking tersimpan dengan `booking_method = manual`, status `pending_approval`.
3. Sistem mengirim email ke semua user `maintenance` untuk memeriksa QR.
4. Pemeriksaan QR dilakukan manual di luar sistem.
5. Sistem tidak menyimpan hasil pemeriksaan QR dan tidak menahan tombol approve.
6. Pengajuan yang belum diproses sampai `start_time` tetap `expired`.
7. Jika QR ternyata baik, Admin HR dapat menolak dengan alasan bahwa QR tidak rusak dan booking harus dilakukan dengan scan QR di ruangan.

### H. Peringatan dan expired (FR-08)

1. Email peringatan dikirim ke semua `admin_hr` 20 menit sebelum `start_time` (dapat diatur lewat `hr_expiry_warning_minutes`).
2. Peringatan dikirim sekali per booking; catat `expiry_warning_sent_at`.
3. Jika booking diajukan kurang dari 20 menit sebelum mulai, email langsung dikirim.
4. Pada `start_time`, booking yang masih `pending_approval` menjadi `expired`.

### I. Selesai otomatis (FR-20)

1. Booking `checked_in` menjadi `completed` pada `end_time`.
2. Booking `cancelled_requested` yang belum diputuskan sampai `end_time` menjadi `completed` `[ASUMSI]`.

### J. Aset, perbaikan, dan blokir slot (FR-13, FR-14)

1. Maintenance dapat CRUD aset ruangan (proyektor, AC, TV, kursi, dll.).
2. Status aset: `ready`, `in_maintenance`, `damaged`.
3. Log perbaikan dicatat per aset.
4. Maintenance memblokir rentang waktu; booking pada rentang itu ditolak.
5. Blokir yang menabrak booking aktif ditolak `[ASUMSI]`.

---

## 4. Mekanisme & Syarat Eksekusi Sistem (Backend Guide Agent A)

1. **Satu transaksi database.** Pembuatan booking memakai satu DB transaction.
2. **Urutan lock.** `lockForUpdate` pada baris user, lalu baris room (urutan selalu sama), baru cek booking aktif, overlap, dan blokir.
3. **Blokir slot dan perubahan status** juga memakai lock.
4. **Scheduler harus idempoten.** Cek status di dalam lock sebelum mengubah status.
5. **Booking service.** Semua perubahan status booking hanya lewat booking service milik Agent A, termasuk dari seluruh scheduler Laravel. Agent B (React/Flutter) hanya memanggil API Laravel; face service tidak pernah mengubah status booking.
6. **Riwayat dan audit.** Setiap perubahan status dicatat di `booking_status_histories` (`from_status`, `to_status`, `actor_id`, `reason`) dan `audit_logs` (FR-23).
7. **Event notifikasi.** Trigger dan pengiriman notifikasi (email/push) ada di backend Laravel milik Agent A (FR-24); Flutter milik Agent B mendaftarkan device token dan menampilkan push. Detail di `docs/template-notifikasi.md`.
8. **Pemilik data.** Seluruh 16 tabel Laravel dimiliki Agent A sesuai `docs/data-skema-Tabel-database.md`; Agent B tidak mengakses database langsung.
9. **Kontrak API.** Semua endpoint dan error code mengikuti `docs/API_CONTRACT.md`; pemanggilan face service mengikuti bagian 13 dokumen tersebut.

---

## 5. Validasi & Error Code

Format error: `{ "code": "SLOT_CONFLICT", "message": "...", "errors": {} }`.

| Kondisi | HTTP | Error code |
|---|---|---|
| Token tidak valid | 401 | `UNAUTHENTICATED` |
| Role atau kepemilikan tidak sesuai | 403 | `FORBIDDEN` |
| Booking/ruangan/data tidak ditemukan | 404 | `NOT_FOUND` |
| Input tidak valid, termasuk jadwal lampau dan reject tanpa alasan | 422 | `VALIDATION_ERROR` |
| Slot beririsan | 409 | `SLOT_CONFLICT` |
| User masih punya booking aktif | 409 | `ACTIVE_BOOKING_EXISTS` |
| Ruangan diblokir atau nonaktif | 409 | `ROOM_BLOCKED` |
| Status tidak mengizinkan aksi | 409 | `INVALID_STATE_TRANSITION` |
| `qr_token` salah, nonaktif, atau beda ruangan pada booking QR | 422 | `QR_INVALID` |

---

## 6. Skenario Pengujian & Matriks Test Case

Status diisi saat pengujian.

| ID Test | Skenario | Input / Kondisi | Hasil yang Diharapkan | Status |
|---|---|---|---|---|
| TC-BKG-01 | Booking QR valid | User scan QR ruangan aktif (`qr_token` valid), slot bebas, tidak ada booking aktif | Booking `pending_approval`, `booking_method = qr`, slot terkunci | [ ] |
| TC-BKG-02 | Booking manual valid | Form manual ruangan aktif, slot bebas | Booking `pending_approval`, `booking_method = manual`; email ke semua `maintenance` | [ ] |
| TC-BKG-03 | Jadwal lampau | `start_time` sudah lewat | Ditolak `VALIDATION_ERROR` | [ ] |
| TC-BKG-04 | Ruangan nonaktif | `room` dengan `is_active = false` | Ditolak `ROOM_BLOCKED` | [ ] |
| TC-BKG-05 | Ruangan diblokir | Rentang beririsan dengan `room_blocks` | Ditolak `ROOM_BLOCKED` | [ ] |
| TC-BKG-06 | Overlap | Dua booking beririsan pada ruangan sama | Tepat satu sukses; lainnya `SLOT_CONFLICT` | [ ] |
| TC-BKG-07 | Dua request bersamaan | Dua request slot beririsan dikirim bersamaan | Tepat satu sukses (lock) | [ ] |
| TC-BKG-08 | Satu booking aktif | User punya booking `pending_approval`/`approved`/`checked_in`/`cancelled_requested`, lalu request baru | Ditolak `ACTIVE_BOOKING_EXISTS` | [ ] |
| TC-BKG-09 | Approve valid | Admin HR approve booking `pending_approval` sebelum `start_time` | Status `approved`; riwayat dan audit tercatat | [ ] |
| TC-BKG-10 | Reject tanpa alasan | Admin HR reject tanpa `rejection_reason` | Ditolak `VALIDATION_ERROR` | [ ] |
| TC-BKG-11 | Approve setelah lewat/start | `start_time` tercapai atau status bukan `pending_approval` | Ditolak `INVALID_STATE_TRANSITION`/`VALIDATION_ERROR` | [ ] |
| TC-BKG-12 | Batal saat pending | User batal saat `pending_approval` | Langsung `cancelled`; slot dilepas | [ ] |
| TC-BKG-13 | Ajukan batal saat approved | User batal saat `approved` | Status `cancelled_requested`; slot tetap terkunci | [ ] |
| TC-BKG-14 | Setujui pembatalan | Admin HR `cancel-approve` dari `cancelled_requested` | Status `cancelled`; slot dilepas | [ ] |
| TC-BKG-15 | Tolak pembatalan | Admin HR `cancel-reject` dari `cancelled_requested` | Status kembali `approved` | [ ] |
| TC-BKG-16 | Batal booking orang lain | User A cancel booking User B | Ditolak `FORBIDDEN` | [ ] |
| TC-BKG-17 | Peringatan HR | Booking `pending_approval` mencapai 20 menit sebelum `start_time` | Email ke semua `admin_hr`; `expiry_warning_sent_at` terisi; tidak terkirim dua kali | [ ] |
| TC-BKG-18 | Peringatan untuk booking mendadak | Booking diajukan < 20 menit sebelum `start_time` | Email peringatan langsung dikirim | [ ] |
| TC-BKG-19 | Expired | `pending_approval` mencapai `start_time` | Status `expired`; slot dilepas | [ ] |
| TC-BKG-20 | Blokir menabrak booking aktif | Maintenance membuat blokir yang beririsan booking aktif | Ditolak `[ASUMSI]` | [ ] |
| TC-BKG-21 | Completed | Booking `checked_in` mencapai `end_time` | Status `completed` | [ ] |
| TC-BKG-22 | Batal tidak diputuskan sampai selesai | `cancelled_requested` mencapai `end_time` | Status `completed` `[ASUMSI]` | [ ] |
| TC-BKG-23 | Transisi ilegal | Ubah status di luar diagram | Ditolak `INVALID_STATE_TRANSITION` | [ ] |
| TC-BKG-24 | Booking QR tanpa `qr_token` | `booking_method = qr`, `qr_token` kosong/tidak dikirim | Ditolak `VALIDATION_ERROR` | [ ] |
| TC-BKG-25 | Booking QR dengan `qr_token` tidak valid | Token salah, nonaktif, QR `checkin`, atau ruangan berbeda | Ditolak `QR_INVALID` | [ ] |

---

## 7. Keputusan Terbaru & Hal yang Belum Diputuskan

Mengikuti `PRD.md` bagian 10. Butir yang masih `[ASUMSI]`:
1. Blokir maintenance menabrak booking aktif: blokir ditolak.
2. Permintaan batal tidak diputuskan sampai selesai: menjadi `completed`.
3. Boleh batal setelah check-in (termasuk otomatis): tidak.
4. Jam operasional, durasi maksimal, batas hari booking di muka: tidak dibatasi.
5. Push saat status booking berubah: ya.
