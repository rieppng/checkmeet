# Aturan dan Template Handoff CheckMeet

**Sumber utama:** `PRD.md` bagian 9.2. Dokumen ini adalah aturan operasional handoff antar Agent A dan Agent B.

---

## 1. Aturan Handoff

1. Perubahan schema atau API milik agent lain harus diminta lewat `HANDOFF.md`.
2. Tiap handoff mencatat: tanggal, pengirim, penerima, perubahan, file terdampak, cara uji, status.
3. Perubahan kontrak diperbarui di `docs/API_CONTRACT.md` sebelum kode.
4. Migrasi yang sudah di-merge tidak diubah; buat migrasi baru.
5. Agent B (React/Flutter) mengubah status booking hanya lewat API Laravel milik Agent A; face service tidak pernah mengubah data/status booking.
6. Layar React buatan Agent B (setup awal, Maintenance, Superadmin, review wajah) dan seluruh Flutter memakai API milik Agent A.
7. Kepemilikan tabel dan area mengikuti `PRD.md` bagian 9 dan `docs/data-skema-Tabel-database.md`: Agent A memiliki seluruh backend Laravel dan seluruh tabel; Agent B memiliki Flutter, React non-Admin-HR, dan face service.
8. Perubahan kontrak internal face service (Agent A sebagai pemanggil Laravel, Agent B sebagai pemilik implementasi) mengikuti `docs/API_CONTRACT.md` bagian 13.
9. Permintaan yang belum disepakati tidak dianggap final; tandai `[ASUMSI]` bila masih asumsi.

---

## 2. Kapan Handoff Diperlukan

Gunakan handoff bila:
- Agent B (React/Flutter) membutuhkan perubahan schema, endpoint, field, atau error code pada API Laravel milik Agent A.
- Agent A (Laravel) membutuhkan perubahan path, field, error, ambang, atau timeout pada kontrak internal face service yang diimplementasikan Agent B.
- Agent B membutuhkan perilaku/event baru dari booking service atau scheduler Laravel milik Agent A.
- Ada perubahan bentuk request/response atau error code pada `docs/API_CONTRACT.md`.
- Ada perubahan aturan bisnis yang memengaruhi task agent lain.

Tidak perlu handoff untuk pekerjaan yang sepenuhnya berada di area dan file milik sendiri, kecuali ada perubahan kontrak.

---

## 3. Alur Handoff

1. Pengirim menulis entri baru di bagian "Daftar Handoff" dengan status `Menunggu`.
2. Jika handoff mengubah kontrak, perbarui `docs/API_CONTRACT.md` lebih dulu dan cantumkan tautan bagian yang berubah.
3. Penerima meninjau, menjawab di entri yang sama, dan mengubah status menjadi `Disetujui`, `Ditolak`, atau `Selesai`.
4. Penerima mencatat cara uji yang bisa dijalankan pengirim/QA.
5. Handoff selesai setelah kode dan dokumentasi terkait terbaru.

Status yang dipakai: `Menunggu`, `Disetujui`, `Ditolak`, `Selesai`.

---

## 4. Template Handoff

Salin template berikut untuk setiap permintaan baru:

```markdown
### HO-<nomor> — <judul singkat>

- **Tanggal:** <YYYY-MM-DD>
- **Pengirim:** Agent A / Agent B
- **Penerima:** Agent A / Agent B
- **Perubahan:** <ringkasan perubahan yang diminta>
- **Alasan/FR terkait:** <FR-xx dan alasan>
- **File terdampak:** <path file/kode/dokumen>
- **Kontrak API/internal berubah:** Ya / Tidak — <tautan bagian API_CONTRACT.md bila Ya, termasuk bagian 13 untuk face service>
- **Migrasi baru:** Ya / Tidak — <nama migrasi bila Ya; migrasi lama tidak diubah>
- **Cara uji:** <langkah uji atau perintah test>
- **Status:** Menunggu / Disetujui / Ditolak / Selesai
- **Catatan penerima:** <diisi saat review>
```

---

## 5. Daftar Handoff

| Nomor | Tanggal | Pengirim | Penerima | Perubahan | File terdampak | Cara uji | Status |
|---|---|---|---|---|---|---|---|
| - | - | - | - | Belum ada handoff | - | - | - |
