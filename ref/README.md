# CheckMeet — Sistem Booking Ruang Meeting

Sistem booking ruang meeting dengan approval Admin HR dan check-in terverifikasi (wajah, QR statis, lokasi).

**Sumber utama:** `PRD.md`. Jika ada perbedaan, `PRD.md` yang berlaku.

---

## Deskripsi Proyek

CheckMeet dipakai oleh empat role:

| Role (`users.role`) | Persona | Platform |
|---|---|---|
| `user` | User Biasa: mengajukan booking dan check-in | Flutter |
| `admin_hr` | Admin HR: memproses pengajuan dan pembatalan | React JS |
| `maintenance` | Maintenance Ruangan: mengelola aset dan perbaikan | React JS |
| `superadmin` | Superadmin: mengelola user, ruangan, lokasi, QR | React JS |

Tujuan:
- Tidak ada dua booking yang tumpang tindih pada ruangan yang sama.
- Pengajuan booking mudah lewat scan QR ruangan.
- Kehadiran dapat dibedakan antara check-in terverifikasi dan otomatis.
- Kondisi aset ruangan tercatat dan ruangan bermasalah bisa diblokir.

---

## Fitur Utama (FR-01 s.d. FR-24)

- Login dan RBAC Sanctum.
- Kelola user dan ruangan; ruangan nonaktif tidak bisa di-booking.
- QR booking dan QR check-in (dua QR berbeda).
- Booking manual sebagai alternatif; email ke semua `maintenance`.
- Anti-bentrok dan satu booking aktif per user.
- Approval/reject Admin HR, peringatan dan expired otomatis.
- Pembatalan saat pending dan saat approved.
- Booking Saya dan kalender okupansi.
- Aset ruangan, log perbaikan, dan blokir slot.
- Pendaftaran dan verifikasi wajah 1:1, check-in QR + lokasi, check-in otomatis.
- Mode lokasi `none`/`radius`/`polygon`, notifikasi push/email, audit log, settings.

Detail lengkap per FR: `docs/rincian-issue.md`, `PRD.md`.

---

## Tech Stack

| Komponen | Teknologi | Pengguna |
|---|---|---|
| Backend | Laravel, REST API `/api/v1`, Sanctum, Queue, Scheduler | Semua |
| Web dashboard | React JS | `admin_hr`, `maintenance`, `superadmin` |
| Mobile | Flutter | `user` |
| Face service | Python/FastAPI, model pre-trained, tanpa retraining per user `[ASUMSI]` | Internal (dipanggil Laravel) |
| Push notification | Firebase Cloud Messaging `[ASUMSI]` | `user` |
| Database | Ikuti yang sudah ada di repository; jika belum ada, MySQL 8 `[ASUMSI]` | Backend |

---

## Struktur Folder

Struktur folder target ada di `docs/ARCHITECTURE.md`. Repository saat ini baru berisi dokumentasi; struktur project Laravel dibuat Agent A, sedangkan struktur project Flutter dan setup awal React dibuat Agent B pada Gate 1 (`docs/TASKS.md`).

---

## Instalasi & Setup

Belum tersedia. Langkah instalasi akan ditulis setelah struktur project dibuat pada Gate 1. Jangan mengarang perintah yang belum diverifikasi terhadap repository.

---

## Dokumentasi

| Dokumen | Isi |
|---|---|
| `PRD.md` | Single source of truth |
| `docs/ARCHITECTURE.md` | Komponen, struktur folder, data model, state machine, scheduler/queue, face service, geofence, keamanan |
| `docs/API_CONTRACT.md` | Sumber utama endpoint, role, owner, request, response, error code |
| `docs/data-skema-Tabel-database.md` | Sumber utama skema tabel dan owner |
| `docs/TASKS.md` | Sumber utama task Agent A/B, dependensi, Gate 1, DoD |
| `docs/HANDOFF.md` | Aturan dan template handoff |
| `docs/business-rule-booking.md` | Aturan booking, approval, pembatalan, waktu |
| `docs/business-rule-checkin.md` | Aturan wajah, QR, check-in, geofence, notifikasi |
| `docs/checklist-validasi-form.md` | Validasi form dan test case validasi |
| `docs/dokumen-skenario-uat.md` | Skenario UAT per FR |
| `docs/rincian-issue.md` | Issue per FR dengan owner |
| `docs/project-context-prompting.md` | Konteks dan prompt awal |
| `docs/template-notifikasi.md` | Template email dan push |
| `docs/daftar-asumsi.md` | Daftar semua `[ASUMSI]`, lokasi, isi, dampak, dan keputusan sebelum Gate 1 |
| `ref/Catatan_Kerja_Tim.md` | Panduan kerja Agent A dan Agent B |
| `ref/Ringkasan_Sprint.md` | Ringkasan fase dan target per agent |

---

## Tim Pengembang

| Agent | Area |
|---|---|
| Agent A | Seluruh backend Laravel: REST API `/api/v1`, auth/RBAC, user, ruangan, booking, approval, pembatalan, aset, blokir, audit, settings, QR, geofence, wajah, check-in, notifikasi, queue, scheduler, migrasi dan seed seluruh 16 tabel, kontrak dan pemanggil face service internal; React halaman Admin HR |
| Agent B | Seluruh aplikasi Flutter; setup awal React (kerangka, routing, layout, login bersama, API client), React halaman Maintenance/Superadmin/review wajah (`admin_hr`); face service Python/FastAPI |

Aturan batas kepemilikan dan handoff: `docs/HANDOFF.md`, `ref/Catatan_Kerja_Tim.md`.

---

## Status Proyek

- Dokumentasi telah diselaraskan dengan `PRD.md`.
- Kode aplikasi belum tersedia.
- Gate 1 wajib selesai sebelum integrasi Agent B; daftar task dan kriteria ada di `docs/TASKS.md`.

---

## Lisensi

Lihat file `LICENSE` di root repository.
