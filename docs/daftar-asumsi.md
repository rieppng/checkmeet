# Daftar Semua `ASUMSI` — CheckMeet

**Versi 1.1 — 31 Desember 2026.**

**Sumber utama:** `PRD.md` bagian 10. Dokumen ini menginventarisasi seluruh asumsi bertanda `ASUMSI` di `PRD.md`, `docs/`, dan `ref/`, memisahkan asumsi yang wajib diputuskan sebelum Gate 1 beserta rekomendasi, serta mencatat keputusan non-owner yang belum diatur `PRD.md` dalam bentuk 2 opsi + rekomendasi.

- Tanda `ASUMSI` berarti belum dikonfirmasi pemilik produk.
- Baris yang hanya berisi definisi/penegasan penanda `ASUMSI` (bukan asumsi) dicantumkan di bagian 5.
- Gate 1 mengacu `PRD.md` bagian 9.1 dan `docs/TASKS.md`: struktur project, auth/RBAC, migrasi dan seed `users`/`rooms`/`bookings`/`app_settings`, booking service + test, serta `API_CONTRACT.md` bagian auth/rooms/bookings disetujui kedua agent.
- Asumsi yang sama dapat muncul di beberapa dokumen; semua lokasi digabung agar tiap kemunculan `ASUMSI` terwakili.

---

## 1. Asumsi Wajib Diputuskan Sebelum Gate 1 (dengan Rekomendasi)

| No | Lokasi | Isi `ASUMSI` | Dampak | Rekomendasi keputusan |
|---|---|---|---|---|
| G1 | `docs/ARCHITECTURE.md`:5, 30 | Struktur folder target `backend/`, `web/`, `mobile/`, `face-service/` masih usulan | Menentukan struktur project yang dibuat pada `A-00`/`B-00` dan path semua kode/test | Pakai struktur target di `docs/ARCHITECTURE.md`: `backend/` milik A, `web/` dan `mobile/` milik B (shell), `face-service/` milik B |
| G2 | `PRD.md`:27; `docs/ARCHITECTURE.md`:18; `docs/project-context-prompting.md`:32; `ref/README.md`:55 | Database mengikuti repository; jika belum ada, gunakan MySQL 8 | Menentukan driver DB, migrasi, seed, dan test pada Gate 1 | Pakai MySQL 8 bila repository belum menyediakan database; konfigurasi lewat `.env` |
| G3 | `docs/data-skema-Tabel-database.md`:6 | Tipe data, panjang kolom, constraint, index, dan foreign key belum ditetapkan PRD | Menentukan migrasi dan validasi input | Tetapkan detail tipe/enum/index/FK untuk 4 tabel Gate 1 (`users`, `rooms`, `bookings`, `app_settings`) sebelum `A-02`; sisanya sebelum migrasi tabel terkait |
| G4 | `PRD.md`:211; `docs/API_CONTRACT.md`:9 | Waktu ISO 8601 dengan zona waktu tampilan `Asia/Jakarta` | Memengaruhi penyimpanan/format waktu, jendela check-in, scheduler, dan test | Simpan waktu dalam UTC, tampilkan dalam `Asia/Jakarta`, format ISO 8601 dengan offset |
| G5 | `PRD.md`:59; `docs/API_CONTRACT.md`:115; `docs/data-skema-Tabel-database.md`:20; `docs/project-context-prompting.md`:60 | Akun dibuat oleh Superadmin | Menentukan alur pembuatan akun, seed user, dan pembatasan endpoint user | Hanya `superadmin` yang boleh membuat user lewat API; seed satu akun superadmin awal |
| G6 | `docs/API_CONTRACT.md`:34, 52, 59 | Bentuk respons sukses dan nama field resource bersama (User, Room, Booking); respons login dan logout | Menjadi kontrak bersama backend, React, dan Flutter; risiko mismatch jika berubah setelah implementasi | Kunci daftar field di `docs/API_CONTRACT.md`; login mengembalikan token Sanctum + User tanpa password; logout tanpa isi |
| G7 | `docs/API_CONTRACT.md`:53; `docs/checklist-validasi-form.md`:41, 43 | Kredensial salah -> `UNAUTHENTICATED`; akun nonaktif -> `FORBIDDEN` | Menentukan perilaku error login dan penanganan di UI | Input kosong/format salah -> 422 `VALIDATION_ERROR`; kredensial salah -> 401 `UNAUTHENTICATED`; akun nonaktif -> 403 `FORBIDDEN` |
| G8 | `docs/API_CONTRACT.md`:76, 83, 84 | Query filter `GET /rooms`, query rentang tanggal dan bentuk field `GET /rooms/{id}/availability` | Menentukan kontrak rooms dan tampilan ketersediaan/booking di klien | `GET /rooms` menerima filter opsional `is_active`; availability memakai query `start_time`/`end_time`; respons tanpa identitas pemesan untuk role `user` |
| G9 | `docs/API_CONTRACT.md`:159; `docs/business-rule-booking.md`:80; `docs/checklist-validasi-form.md`:53 | Untuk `booking_method = manual`, `qr_token` tidak dipakai | Menentukan validasi `POST /bookings` saat `manual` | Setujui: `qr_token` diabaikan untuk `manual` dan wajib untuk `qr` |
| G10 | `docs/API_CONTRACT.md`:166, 173, 180, 187, 201 | Query filter `GET /bookings/mine`, `GET /bookings`, `GET /calendar`; body approve opsional; `cancel_reason` | Menentukan kontrak endpoint bookings dan UI Admin HR/User | Gunakan filter query opsional (status, ruangan, tanggal); approve tanpa body wajib; `cancel_reason` opsional; kunci bentuk dasar sebelum implementasi |
| G11 | `docs/checklist-validasi-form.md`:50 | `title` booking wajib teks tidak kosong | Menentukan validasi `POST /bookings` | Wajib string non-kosong (maks. 255 karakter) |
| G12 | `PRD.md`:164; `docs/ARCHITECTURE.md`:120, 135; `docs/business-rule-booking.md`:103, 141, 212; `docs/dokumen-skenario-uat.md`:114; `docs/TASKS.md`:55 | Permintaan batal `cancelled_requested` yang belum diputuskan sampai `end_time` menjadi `completed` | Menentukan transisi state machine di booking service Gate 1 dan scheduler `A-11` | Setujui menjadi `completed`; scheduler idempoten dengan lock dan cek status |
| G13 | `PRD.md`:165; `docs/ARCHITECTURE.md`:121; `docs/business-rule-booking.md`:104; `docs/business-rule-checkin.md`:92; `docs/checklist-validasi-form.md`:68; `docs/TASKS.md`:50 | Booking `checked_in` tidak bisa dibatalkan (termasuk check-in otomatis) | Menentukan guard transisi pembatalan di booking service Gate 1 | Setujui: tolak pembatalan untuk `checked_in` (verified maupun auto) dengan `INVALID_STATE_TRANSITION` |

---

## 2. Asumsi yang Tidak Wajib Diputuskan Sebelum Gate 1

| No | Lokasi | Isi `ASUMSI` | Dampak | Putuskan sebelum |
|---|---|---|---|---|
| G14 | `docs/API_CONTRACT.md`:108 | Query filter `GET /users` | Menentukan fitur filter daftar user di layar Superadmin | `A-03`/`B-03` |
| G15 | `docs/API_CONTRACT.md`:133, 134, 147, 148 | Request/response `POST /qr/resolve` dan `GET/POST /rooms/{id}/qr-codes` (termasuk field `type` dan bentuk QR baru) | Menentukan kontrak QR, scanner Flutter, dan layar QR Superadmin | `A-13`/`B-03`/`B-06` |
| G16 | `PRD.md`:118; `docs/API_CONTRACT.md`:282, 283; `docs/business-rule-booking.md`:149, 210; `docs/checklist-validasi-form.md`:79, 127; `docs/dokumen-skenario-uat.md`:82; `docs/project-context-prompting.md`:79; `docs/rincian-issue.md`:133; `docs/TASKS.md`:53 | Blokir Maintenance yang menabrak booking aktif ditolak | Menentukan aturan `room_blocks`, error `SLOT_CONFLICT`, dan test blokir | `A-09` |
| G17 | `PRD.md`:119; `docs/ARCHITECTURE.md`:159; `docs/business-rule-checkin.md`:55; `docs/project-context-prompting.md`:80; `docs/rincian-issue.md`:142 | User mendaftar wajah sekali, Admin HR menyetujui; tanpa wajah `approved` tidak bisa check-in terverifikasi | Menentukan alur FR-15, status `face_profiles`, dan gate verifikasi check-in | `A-15`/`B-01`/`B-04`/`B-06` |
| G18 | `docs/checklist-validasi-form.md`:105 | Persetujuan user wajib sebelum pendaftaran wajah (validasi field persetujuan) | Menentukan payload dan validasi `POST /face/enroll` | `A-15`/`B-06` |
| G19 | `PRD.md`:120; `docs/ARCHITECTURE.md`:162, 205; `docs/business-rule-checkin.md`:64; `docs/checklist-validasi-form.md`:108; `docs/project-context-prompting.md`:81; `docs/rincian-issue.md`:151 | Verifikasi wajah 1:1 dengan liveness dasar; token sekali pakai 2 menit terikat user dan booking | Menentukan `A-15`/`B-01`, bentuk respons token, rate limit, dan keamanan check-in | `A-15`/`B-01` |
| G20 | `PRD.md`:121; `docs/API_CONTRACT.md`:367; `docs/business-rule-checkin.md`:76; `docs/checklist-validasi-form.md`:112; `docs/dokumen-skenario-uat.md`:92; `docs/project-context-prompting.md`:82; `docs/rincian-issue.md`:160 | Check-in boleh mulai 15 menit sebelum `start_time` | Menentukan jendela check-in `A-16`, nilai `checkin_open_before_minutes`, dan test | `A-16` |
| G21 | `PRD.md`:207; `docs/ARCHITECTURE.md`:181, 206; `docs/business-rule-checkin.md`:113; `docs/checklist-validasi-form.md`:114, 115; `docs/project-context-prompting.md`:116 | Pada geofence `radius`/`polygon`, tolak mock location dan akurasi GPS lebih buruk dari `gps_max_accuracy_m` (default 50 m) | Menentukan engine geofence `A-14`, validasi `A-16`, error `LOCATION_UNRELIABLE`, dan test | `A-14`/`A-16` |
| G22 | `PRD.md`:128; `docs/business-rule-checkin.md`:131; `docs/template-notifikasi.md`:24, 128; `docs/project-context-prompting.md`:89; `docs/rincian-issue.md`:223; `docs/dokumen-skenario-uat.md`:105 | Push saat status booking berubah: di-approve, ditolak, expired, atau keputusan pembatalan keluar | Menentukan event FR-24, trigger/pengiriman backend A, dan template push | `A-12` |
| G23 | `PRD.md`:25, 284; `docs/ARCHITECTURE.md`:16, 152; `docs/business-rule-checkin.md`:147; `docs/project-context-prompting.md`:30, 146, 188; `docs/TASKS.md`:72; `ref/Catatan_Kerja_Tim.md`:15; `ref/README.md`:53 | Face service Python/FastAPI, model pre-trained tanpa retraining per user, liveness dasar, hanya jaringan internal | Menentukan `B-01`, deployment internal, privasi embedding, dan dependensi `A-15` | `B-01`/`A-15` (boleh paralel sebelum Gate 1) |
| G24 | `PRD.md`:26; `docs/ARCHITECTURE.md`:17, 144; `docs/business-rule-checkin.md`:130; `docs/project-context-prompting.md`:31, 188; `docs/TASKS.md`:56; `docs/template-notifikasi.md`:115; `ref/README.md`:54 | Push notification memakai Firebase Cloud Messaging | Menentukan `A-12`, Flutter push (`B-07`), kredensial FCM, dan test notifikasi | `A-12`/`B-07` |
| G25 | `docs/ARCHITECTURE.md`:19 | Email dikirim lewat queue Laravel | Menentukan `A-12` dan mekanisme pengiriman email | `A-12` |
| G26 | `PRD.md`:273; `docs/ARCHITECTURE.md`:143; `docs/business-rule-checkin.md`:128; `docs/project-context-prompting.md`:119; `docs/template-notifikasi.md`:114 | Email dan push dikirim lewat queue dengan retry | Menentukan konfigurasi queue, retry, dan pemantauan pengiriman | `A-12` |
| G27 | `PRD.md`:273; `docs/ARCHITECTURE.md`:129; `docs/business-rule-checkin.md`:141; `docs/project-context-prompting.md`:118; `docs/TASKS.md`:55 | Scheduler berjalan tiap menit | Menentukan jadwal cron, idempotensi, dan test scheduler | `A-11` |
| G28 | `docs/template-notifikasi.md`:12, 32, 46, 60, 78, 83, 88, 96, 103 | Seluruh teks final email/push (booking manual, peringatan HR, check-in otomatis, reminder, perubahan status, pembatalan disetujui/ditolak) masih draf | Menentukan isi notifikasi yang dikirim, UAT, dan implementasi template `A-12` | `A-12` |
| G29 | `docs/template-notifikasi.md`:76, 127 | Format payload dan field push mengikuti provider FCM | Menentukan implementasi job push dan format yang diterima Flutter | `A-12`/`B-07` |
| G30 | `PRD.md`:289; `docs/API_CONTRACT.md`:401, 408, 409, 410, 411, 412, 415, 416, 417; `docs/ARCHITECTURE.md`:154, 166; `docs/business-rule-checkin.md`:61; `docs/data-skema-Tabel-database.md`:253 | Kontrak internal face service: jaringan internal, base URL, token internal, format base64, batas payload, face service tidak menyimpan gambar/embedding persisten, timeout dan pemetaan error | Menentukan implementasi `B-01` dan klien Laravel `A-15`; lihat opsi di bagian 3 | `B-01`/`A-15` (lihat Keputusan K1/K4) |
| G31 | `docs/API_CONTRACT.md`:439, 450, 452 | Bentuk request/response enroll (`image_format`, `embedding`, `embedding_dim`, `model_version`, `quality_score`) dan pemetaan error | Menentukan kontrak `POST /internal/v1/enroll` dan `POST /face/enroll` | `B-01`/`A-15` |
| G32 | `docs/API_CONTRACT.md`:470, 481, 483, 485 | Bentuk request/response verify, ambang skor, metode liveness, pemetaan error, pencatatan kegagalan `face_verifications` | Menentukan kontrak `POST /internal/v1/verify` dan `POST /bookings/{id}/face-verify` | `B-01`/`A-15` (lihat Keputusan K5) |
| G33 | `docs/API_CONTRACT.md`:321, 327, 328, 333, 334 | `GET /face/me` dan `GET /face-profiles` beserta bentuk respons, filter, dan `NOT_FOUND` bila belum ada profil; perlu sinkronisasi ke `PRD.md` yang belum mencantumkannya | Menentukan kontrak endpoint baca wajah, implementasi `A-15`, UI review, dan status di Flutter | `A-15`/`B-04`/`B-06` (lihat Keputusan K3) |
| G34 | `docs/API_CONTRACT.md`:340, 347, 354, 355, 365 | Nama field payload `POST /face/enroll`, `POST /face-profiles/{id}/review`, `POST /bookings/{id}/face-verify`, token respons verifikasi, dan payload `POST /bookings/{id}/check-in` | Menentukan kontrak integrasi face/check-in antara Laravel, Flutter, dan face service | `A-15`/`A-16`/`B-06` |
| G35 | `docs/API_CONTRACT.md`:269, 274, 275; `docs/TASKS.md`:53 | `GET /room-blocks` dan `DELETE /room-blocks/{id}` beserta query filter dan bentuk respons; perlu sinkronisasi ke `PRD.md` yang masih menulis `POST/DELETE /room-blocks` | Menentukan kontrak endpoint blokir, implementasi `A-09`, dan UAT | `A-09`/`B-02` (lihat Keputusan K2) |
| G36 | `docs/API_CONTRACT.md`:396 | Bentuk respons `POST /device-tokens` | Menentukan kontrak endpoint device token dan integrasi Flutter | `A-12`/`B-07` |
| G37 | `docs/API_CONTRACT.md`:248, 289 | Respons sukses tanpa isi untuk `DELETE /assets/{id}` dan `DELETE /room-blocks/{id}` | Menentukan perilaku endpoint hapus dan penanganan di UI | `A-08`/`A-09` |
| G38 | `docs/API_CONTRACT.md`:299, 313 | Query filter `GET /audit-logs` dan bentuk body `PATCH /settings` | Menentukan fitur audit log dan layar pengaturan Superadmin | `A-10`/`B-03` |
| G39 | `ref/Catatan_Kerja_Tim.md`:66 | Konvensi branch dan commit tim masih usulan | Menentukan alur Git dan review antar Agent A/B | Sebelum mulai commit |
| G40 | `PRD.md`:273 | Target performa: API umum p95 < 1 detik, verifikasi wajah < 5 detik | Menentukan target uji performa dan desain layanan | Sebelum uji performa/rilis |

---

## 3. Keputusan Non-Owner yang Belum Diatur `PRD.md` (2 Opsi + Rekomendasi)

Keputusan berikut bukan sekadar asumsi teks, melainkan pilihan desain yang belum ditetapkan `PRD.md`. Jangan diputuskan sepihak oleh agent; pemilik produk/tech lead memilih salah satu opsi.

### K1. Lokasi penyimpanan embedding wajah

- **Opsi 1 (rekomendasi):** Face service stateless. Laravel mengirim gambar ke face service, menerima embedding, lalu menyimpan embedding terenkripsi di `face_profiles.embedding`. Saat verifikasi, Laravel mengirim embedding referensi + gambar probe ke face service.
- **Opsi 2:** Face service menyimpan embedding di penyimpanan internalnya; Laravel hanya menyimpan referensi/ID.
- **Rekomendasi:** Opsi 1 — sesuai kolom `face_profiles.embedding` di PRD, penghapusan saat akun dihapus cukup di Laravel, dan tidak ada datastore kedua. Mitigasi risiko: jaringan internal/mTLS, tanpa log gambar/embedding, batas payload.
- **Dampak bila salah pilih:** mengubah kontrak internal bagian 13, skema/penyimpanan, alur hapus akun, dan backup.

### K2. Path endpoint blokir slot yang belum sinkron dengan `PRD.md` §7

- **Opsi 1 (rekomendasi):** Perbarui `PRD.md` §7 agar tercantum `GET /room-blocks` dan `DELETE /room-blocks/{id}` (mengikuti `docs/API_CONTRACT.md`).
- **Opsi 2:** Kembalikan `docs/API_CONTRACT.md` ke `POST/DELETE /room-blocks` sesuai `PRD.md` §7 dan hapus `GET /room-blocks`.
- **Rekomendasi:** Opsi 1 — `POST /room-blocks` tidak lengkap untuk kebutuhan Maintenance melihat/menghapus blokir; perubahan hanya pada daftar endpoint, bukan aturan bisnis. Perlu persetujuan pemilik produk karena mengubah `PRD.md` bagian API.

### K3. Endpoint baca wajah yang belum tercantum di `PRD.md` §7

- **Opsi 1 (rekomendasi):** Tambahkan `GET /face/me` dan `GET /face-profiles` ke `PRD.md` §7 sebagai endpoint baca alur FR-15.
- **Opsi 2:** Pertahankan keduanya hanya di `docs/API_CONTRACT.md` sebagai tambahan sementara sampai pemilik produk memperbarui PRD; tandai tetap `[ASUMSI]`.
- **Rekomendasi:** Opsi 1 — UI review Admin HR dan status wajah user membutuhkan endpoint baca; tidak ada fitur baru di luar alur FR-15.

### K4. Format transport, autentikasi, dan timeout kontrak internal face service

- **Opsi 1 (rekomendasi):** JSON dengan gambar base64, header `X-Internal-Token`, connect timeout 1 detik, total timeout 4 detik untuk enroll/verify, tanpa retry.
- **Opsi 2:** Multipart/form-data, mTLS antar-service, total timeout 5 detik.
- **Rekomendasi:** Opsi 1 untuk kesederhanaan implementasi dan memenuhi target verifikasi < 5 detik; nilai dapat dijadikan konfigurasi environment.

### K5. Lokasi ambang liveness/skor dan versi model

- **Opsi 1 (rekomendasi):** Ambang skor, metode liveness, dan versi model dikelola di konfigurasi face service; response mengembalikan `score`, `threshold`, dan `model_version`.
- **Opsi 2:** Ambang disimpan di `app_settings` Laravel dan dikirim ke face service per request.
- **Rekomendasi:** Opsi 1 — tidak menambah key `app_settings` di luar 5 key PRD dan menjaga coupling model di face service.

---

## 4. Ringkasan Cepat

- Asumsi wajib sebelum Gate 1: **G1–G13** (termasuk `qr_token` manual, query/body bookings, `title`, `cancelled_requested` -> `completed`, dan `checked_in` tidak bisa batal).
- Asumsi lain: G14–G40 pada bagian 2 (sebelum task terkait, bukan penentu Gate 1).
- Keputusan non-owner yang menunggu pemilik produk: **K1–K5** di bagian 3.

---

## 5. Lokasi Definisi/Penegasan Penanda (Bukan Asumsi)

Baris berikut hanya mendefinisikan atau mengingatkan penggunaan `ASUMSI`, bukan asumsi produk:

- `PRD.md`:7 — definisi penanda.
- `docs/API_CONTRACT.md`:11 — definisi penandaan bentuk sukses/field yang belum dirinci.
- `docs/ARCHITECTURE.md`:238 — pengingat asumsi merujuk `PRD.md` bagian 10 dan `docs/daftar-asumsi.md`.
- `docs/business-rule-booking.md`:11, 221 — definisi dan pengantar daftar asumsi.
- `docs/business-rule-checkin.md`:11, 217 — definisi dan pengantar daftar asumsi.
- `docs/checklist-validasi-form.md`:11 — definisi penanda.
- `docs/dokumen-skenario-uat.md`:14 — pengingat butir `ASUMSI` dikonfirmasi.
- `docs/HANDOFF.md`:17 — aturan menandai asumsi.
- `docs/project-context-prompting.md`:5, 161, 194 — definisi, tautan daftar asumsi, dan instruksi prompt.
- `docs/TASKS.md`:19 — DoD penandaan asumsi.
- `ref/Catatan_Kerja_Tim.md`:3, 86, 99 — definisi dan pengingat.
- `ref/README.md`:88 — deskripsi dokumen daftar asumsi.
- `docs/daftar-asumsi.md`:1, 5, 7, 8, 10, 16, 36, 88, 115, 123 — judul, definisi, header kolom, dan rujukan penanda di dokumen ini sendiri (bukan asumsi produk).
