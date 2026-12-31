# Panduan Alur Kerja Tim (Agent A dan Agent B)

Dokumen ini adalah panduan kerja harian untuk dua agent pengembang CheckMeet. Sumber utama tetap `PRD.md`. Jika ada aturan yang belum ditetapkan PRD, bagian tersebut ditandai `[ASUMSI]`.

---

## 1. Peran & Batas Kepemilikan

| Area | Agent A | Agent B |
|---|---|---|
| Backend | Seluruh Laravel REST API `/api/v1`: auth/RBAC, user, ruangan, booking, approval, pembatalan, aset, blokir, audit, settings, QR, geofence, wajah, check-in, notifikasi, queue, scheduler, migrasi dan seed seluruh tabel, kontrak dan pemanggil face service internal | Tidak ada; seluruh backend Laravel milik Agent A |
| React JS | Halaman Admin HR (approval/reject, pembatalan, kalender okupansi, daftar booking) | Setup awal React (kerangka, routing, layout, login bersama, API client), halaman Maintenance, Superadmin, review wajah (`admin_hr`) |
| Flutter | - | Seluruh aplikasi Flutter: login, form booking (QR/manual), Booking Saya, pembatalan, scanner QR, pendaftaran dan verifikasi wajah, check-in GPS, penanganan push |
| Scheduler | Seluruh scheduler Laravel: peringatan HR, expired, completed, check-in otomatis, reminder akhir | - |
| Face service | Kontrak internal dan pemanggil di Laravel lewat jaringan internal | Implementasi Python/FastAPI: model pre-trained, enroll, verify 1:1, liveness dasar `[ASUMSI]`, hanya jaringan internal |

Aturan batas:
- Agent A pemilik seluruh 16 tabel database Laravel; Agent B tidak mengakses database langsung.
- Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A; face service tidak pernah mengubah data/status booking.
- Layar React buatan Agent B (setup awal, Maintenance, Superadmin, review wajah) dan seluruh Flutter memakai API milik Agent A.
- Agent A memanggil face service milik Agent B lewat kontrak internal `docs/API_CONTRACT.md` bagian 13.
- Perubahan schema, API, atau kontrak internal milik agent lain diminta lewat `docs/HANDOFF.md`.

---

## 2. Alur Kerja Harian

1. Baca `PRD.md` dan dokumen terkait (`docs/ARCHITECTURE.md`, `docs/API_CONTRACT.md`, `docs/data-skema-Tabel-database.md`).
2. Ambil task dari `docs/TASKS.md` sesuai area sendiri; cek dependensi dan apakah task termasuk Gate 1.
3. Jika task mengubah kontrak API, perbarui `docs/API_CONTRACT.md` sebelum menulis kode.
4. Jika task membutuhkan perubahan schema/API milik agent lain, buat entri handoff di `docs/HANDOFF.md`.
5. Kerjakan implementasi dan test sesuai definition of done di `docs/TASKS.md`.
6. Jika selesai dan melibatkan lintas agent, perbarui status handoff.
7. Jangan mengubah migrasi yang sudah di-merge; buat migrasi baru.

---

## 3. Gate 1

Gate 1 wajib selesai sebelum integrasi Agent B:
1. Struktur project Laravel, React, Flutter.
2. Auth dan RBAC berjalan.
3. Migrasi dan seed `users`, `rooms`, `bookings`, `app_settings`.
4. Booking service (transisi status) beserta test.
5. `API_CONTRACT.md` untuk auth, rooms, bookings disetujui kedua agent.

Sebelum Gate 1 selesai, Agent B boleh mengerjakan struktur/setup awal React dan Flutter (`B-00`), face service (`B-01`), dan UI dengan mock. Detail task Gate 1 ada di `docs/TASKS.md`.

---

## 4. Handoff

Gunakan `docs/HANDOFF.md` untuk permintaan lintas agent. Setiap handoff wajib mencatat:
- tanggal,
- pengirim,
- penerima,
- perubahan,
- file terdampak,
- cara uji,
- status.

Perubahan kontrak diperbarui di `docs/API_CONTRACT.md` sebelum kode.

---

## 5. Konvensi Branch dan Commit `[ASUMSI]`

PRD tidak menetapkan konvensi Git. Usulan kesepakatan tim:
- Penamaan branch **tanpa awalan** `feature/` maupun `agent-a/` / `agent-b/`: langsung kode tiket lowercase kebab-case dengan format `[kode-tiket]-[deskripsi-singkat]`, misal `a-01-auth-sanctum-rbac`, `b-00-setup-react-flutter`.
- Format pesan commit: `<type>(<area-id>) <description>`, di mana `<type>` sesuai konvensi `feat`, `fix`, `style`, `refactor`, `docs`, `test`, dan `<area-id>` adalah identifikasi area fitur (misal `fr-01-a`, `fr-01-b`) atau task ID (misal `A-04`).
- Contoh:
  - `feat(fr-01-a) Login dan RBAC` (untuk Agent A)
  - `feat(fr-01-b) Login dan RBAC` (untuk Agent B)
  - `fix(fr-02-b) Penanganan error query booking`
- Gunakan area-id sesuai area yang dimiliki (Agent A: seluruh backend Laravel, Agent B: React/Flutter), atau gunakan task ID dari `docs/TASKS.md` jika lebih sesuai.
- Jangan commit `.env`, token, password, atau data wajah.
- Jangan push langsung ke branch utama; gunakan branch task.

---

## 6. Tutorial Langkah demi Langkah untuk Developer & Agent `[ASUMSI]`

Berlaku untuk kedua agent. Jobdesk dan contoh branch:

| Peran | Jobdesk | Contoh branch |
|---|---|---|
| Agent A | Backend Laravel (API, migrasi, scheduler, queue, notifikasi, QR, geofence, wajah, check-in) + React halaman Admin HR | `a-01-auth-sanctum-rbac`, `a-04-booking-service` |
| Agent B | Flutter, setup awal React + Maintenance/Superadmin/review wajah, face service Python/FastAPI | `b-00-setup-react-flutter`, `b-01-face-service` |

Ikuti urutan langkah berikut setiap kali mulai mengerjakan tugas baru.

### Langkah 1: Ambil Tugas

1. Buka papan **GitHub Projects** repositori tim (atau `docs/TASKS.md` sebagai sumber task).
2. Cari kartu tugasmu di kolom **Ready to Do**; tarik ke kolom **In Progress**.
3. Klik kartu, catat **Nomor Issue-nya** (misal `#3`) dan kode tiketnya (`A-xx` untuk Agent A, `B-xx` untuk Agent B); baca kriteria tugasnya.
4. Jika task menyentuh kontrak/API milik agent lain, buat entri `docs/HANDOFF.md` sebelum mengedit kode.

### Langkah 2: Buat Branch Baru di Komputer

Buka terminal (Git Bash / PowerShell / Terminal VS Code) di folder proyek lokalmu:

```bash
# 1. Pastikan kamu berada di branch main
git checkout main

# 2. Tarik update kode terbaru dari repository utama
git pull origin main

# 3. Buat dan langsung pindah ke branch tugasmu (kode tiket huruf kecil kebab-case)
git checkout -b a-01-auth-sanctum-rbac
```

### Langkah 3: Ngoding dan Simpan Perubahan (Commit)

Setelah selesai menulis kode atau menyelesaikan tugas:

```bash
# 1. Cek file yang berubah
git status

# 2. Tambahkan file yang sudah diubah
git add .

# 3. Buat catatan commit dengan format `<type>(<area-id>) <description>` (lihat bagian 5)
git commit -m "feat(a-01) Auth Sanctum, login/logout/me, middleware RBAC"
```

Catatan: periksa `git status` agar `.env`, token, password, atau data wajah tidak ikut ter-commit (lihat bagian 5 dan 7).

### Langkah 4: Kirim Kode (Push) & Buka Pull Request (PR)

Kirim branch barumu ke GitHub:

```bash
git push -u origin a-01-auth-sanctum-rbac
```

Setelah berhasil di-push, buka halaman repositori di web GitHub:

1. Klik tombol hijau **Compare & pull request** yang muncul di bagian atas repositori.
2. Beri judul PR sesuai kode tiket: `[A-01] Auth Sanctum, login/logout/me, middleware RBAC 4 role`.

### Langkah 5: Review dan Merge

- PR di-review sesuai area; lintas agent wajib ditinjau pemilik area terkait. Perubahan kontrak internal face service ditinjau bersama seperti `A-18`.
- Setelah merge, pindahkan kartu ke **Done**, perbarui status handoff di `docs/HANDOFF.md` bila task lintas agent, lalu lanjut ke task berikutnya (bagian 2, urutan 6).

---

## 7. Pantangan

- Jangan mengubah `PRD.md` (kecuali keputusan owner yang disepakati).
- Jangan menambah fitur di luar PRD.
- Jangan mengubah status booking langsung dari kode Agent B (React/Flutter); gunakan API Laravel Agent A. Face service tidak boleh mengubah data/status booking.
- Jangan mengakses database Laravel langsung dari React, Flutter, atau face service.
- Jangan menambah endpoint/field di luar kontrak `docs/API_CONTRACT.md` tanpa memperbarui kontrak lebih dulu.
- Jangan mengubah migrasi yang sudah di-merge.
- Jangan menulis embedding wajah, foto mentah, token, password, atau `.env` ke log/dokumen.
- Jangan mengubah nama status, tabel, role, endpoint, atau error code dari PRD.
- Jangan menghapus tanda `[ASUMSI]` tanpa konfirmasi pemilik produk.

---

## 8. Checklist Sebelum Menyatakan Task Selesai

- [ ] FR terkait terpenuhi dan tidak ada fitur tambahan.
- [ ] Role dan kepemilikan divalidasi di server; error code sesuai `docs/API_CONTRACT.md`.
- [ ] Test lulus.
- [ ] Perubahan status booking lewat booking service/API Agent A dan tercatat di audit/riwayat.
- [ ] Kontrak API diperbarui lebih dulu bila berubah.
- [ ] Handoff dibuat/diperbarui bila menyentuh area agent lain.
- [ ] Tidak ada data sensitif di kode/log/dokumen.
- [ ] Asumsi tetap ditandai `[ASUMSI]`.
