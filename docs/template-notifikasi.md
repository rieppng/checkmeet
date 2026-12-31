# Template Notifikasi CheckMeet — Email dan Push

**Sumber utama:** `PRD.md` bagian 4 dan 6. **Versi 1.0 — 31 Desember 2026.**

- **Kode Dokumen:** TPL-NOTIF-01
- **Owner pengiriman (email/push/queue):** Agent A (Laravel)
- **Owner trigger status:** Agent A (Laravel)
- **Penerima push di aplikasi:** Agent B (Flutter)
- **Rujukan skema:** `docs/data-skema-Tabel-database.md` (`notifications`, `device_tokens`)
- **Rujukan aturan:** `docs/business-rule-booking.md`, `docs/business-rule-checkin.md`

> `PRD.md` menetapkan event, penerima, channel, dan waktu, tetapi belum menetapkan teks final. Seluruh teks di bawah adalah draf `[ASUMSI]` yang perlu disetujui pemilik produk. Jangan menambah event di luar PRD.

---

## 1. Daftar Event Notifikasi

| Event | FR | Channel | Penerima | Pemicu / Waktu | Catatan |
|---|---|---|---|---|---|
| Booking manual dibuat | FR-04 | Email | Semua user role `maintenance` | Saat booking manual tersimpan | Untuk memeriksa QR di luar sistem |
| Peringatan sebelum mulai | FR-08 | Email | Semua user role `admin_hr` | 20 menit sebelum `start_time` (dapat diatur `hr_expiry_warning_minutes`); sekali per booking; jika diajukan < 20 menit sebelum mulai, langsung dikirim | Booking `pending_approval` |
| Check-in otomatis | FR-18 | Push dan email | User pemilik booking | Saat scheduler mengubah `approved` menjadi `checked_in` `auto` setelah `start_time` + 15 menit | Catatan "tanpa melakukan check-in" |
| Reminder akhir | FR-19 | Push | User pemilik booking | 10 menit sebelum `end_time` (`end_reminder_minutes`); sekali per booking `checked_in` | Catat `end_reminder_sent_at` |
| Perubahan status booking | FR-24 | Push | User pemilik booking | Saat booking di-approve, ditolak, atau expired `[ASUMSI]` | Trigger dan pengiriman backend Laravel A; Flutter B menampilkan; template 3.3 |
| Pembatalan disetujui | FR-10, FR-24 | Push | User pemilik booking | Saat Admin HR `cancel-approve`: `cancelled_requested` -> `cancelled` | Trigger dan pengiriman backend Laravel A; Flutter B menampilkan; template 3.4 |
| Pembatalan ditolak | FR-10, FR-24 | Push | User pemilik booking | Saat Admin HR `cancel-reject`: `cancelled_requested` -> `approved` | Trigger dan pengiriman backend Laravel A; Flutter B menampilkan; template 3.5 |

---

## 2. Template Email

### 2.1 Email booking manual ke `maintenance` (FR-04) `[ASUMSI]`

**Subject:** Booking manual perlu pemeriksaan QR — `[room_name]` — `[start_time]`

```text
Halo Maintenance,

Ada booking manual untuk ruangan [room_name] pada [start_time] sampai [end_time]
dengan judul "[title]".

Mohon periksa QR ruangan tersebut di luar sistem. Hasil pemeriksaan QR tidak
disimpan di sistem dan tombol approve tidak ditahan.
```

### 2.2 Email peringatan ke `admin_hr` (FR-08) `[ASUMSI]`

**Subject:** Booking menunggu persetujuan — `[room_name]` — `[start_time]`

```text
Halo Admin HR,

Booking "[title]" untuk ruangan [room_name] pada [start_time] sampai [end_time]
masih berstatus pending_approval dan akan segera mulai.

Mohon proses sebelum start_time. Jika tidak diproses sampai start_time, booking
menjadi expired.
```

### 2.3 Email check-in otomatis ke user (FR-18) `[ASUMSI]`

**Subject:** Check-in otomatis — `[room_name]` — `[start_time]`

```text
Halo [user_name],

Booking "[title]" untuk ruangan [room_name] pada [start_time] sampai [end_time]
tidak melakukan check-in sampai batas waktu, sehingga tercatat checked_in dengan
checkin_method auto dan catatan "tanpa melakukan check-in".
```

---

## 3. Template Push

Format field push mengikuti provider FCM `[ASUMSI]`.

### 3.1 Check-in otomatis (FR-18) `[ASUMSI]`

- **Title:** Check-in otomatis
- **Body:** Booking `[title]` di `[room_name]` tercatat check-in otomatis tanpa melakukan check-in.

### 3.2 Reminder akhir (FR-19) `[ASUMSI]`

- **Title:** Meeting segera berakhir
- **Body:** Booking `[title]` di `[room_name]` berakhir 10 menit lagi.

### 3.3 Perubahan status booking (FR-24) `[ASUMSI]`

| Status / Keputusan | Title | Body |
|---|---|---|
| `approved` | Booking disetujui | Booking `[title]` di `[room_name]` pada `[start_time]` telah disetujui. |
| `rejected` | Booking ditolak | Booking `[title]` ditolak. Alasan: `[rejection_reason]`. |
| `expired` | Booking expired | Booking `[title]` di `[room_name]` tidak diproses sampai `start_time`. |

### 3.4 Pembatalan disetujui (FR-10, FR-24) `[ASUMSI]`

Pemicu: Admin HR menjalankan `POST /bookings/{id}/cancel-approve` pada booking `cancelled_requested` (status akhir `cancelled`). Channel: push ke user pemilik booking.

- **Title:** Pembatalan disetujui
- **Body:** Pembatalan booking `[title]` di `[room_name]` pada `[start_time]` disetujui. Slot ruangan sudah dilepas.

### 3.5 Pembatalan ditolak (FR-10, FR-24) `[ASUMSI]`

Pemicu: Admin HR menjalankan `POST /bookings/{id}/cancel-reject` pada booking `cancelled_requested` (status kembali `approved`). Channel: push ke user pemilik booking.

- **Title:** Pembatalan ditolak
- **Body:** Pembatalan booking `[title]` di `[room_name]` pada `[start_time]` ditolak. Booking kembali berstatus `approved`. Jika pembatalan ditolak setelah `start_time` + 15 menit, sistem menjalankan check-in otomatis.

---

## 4. Aturan Pengiriman

1. Email dan push dikirim lewat queue dengan retry `[ASUMSI]`.
2. Push memakai Firebase Cloud Messaging `[ASUMSI]` dan token dari `device_tokens`.
3. Setiap pengiriman dicatat di `notifications`: `user_id`, `booking_id`, `type`, `channel` (`push`/`email`), `sent_at`, `status`.
4. Trigger dan pengiriman notifikasi status (email/push/queue) ada di backend Laravel milik Agent A (FR-24); Flutter milik Agent B mendaftarkan device token dan menampilkan push.
5. Scheduler Laravel Agent A memicu peringatan HR, check-in otomatis, reminder akhir, dan perubahan status; Laravel Agent A mengirim email/push lewat queue.
6. Jangan menyertakan embedding wajah, token wajah, token QR sensitif, password, atau data sensitif lain di email/push/log.
7. Dedup per booking untuk peringatan sebelum mulai (`expiry_warning_sent_at`) dan reminder akhir (`end_reminder_sent_at`).

---

## 5. Hal yang Perlu Dikonfirmasi

1. Teks final seluruh template (PRD hanya menetapkan event, penerima, channel, dan waktu).
2. Format payload dan field FCM `[ASUMSI]`.
3. Apakah seluruh perubahan status di FR-24 dikirim sebagai push (sudah diasumsikan ya `[ASUMSI]`).
4. Apakah keputusan pembatalan dikirim ke user sebagai satu event atau dipisah `cancel-approve`/`cancel-reject` (draf 3.4/3.5 memisah, perlu konfirmasi).
