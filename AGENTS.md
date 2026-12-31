# CheckMeet
Sistem booking ruang meeting, dikerjakan 2 agent.

## Sumber kebenaran
- PRD.md menang jika dokumen lain bertentangan.
- API: docs/API_CONTRACT.md. Skema:
  docs/data-skema-Tabel-database.md. Task: docs/TASKS.md.
- Baca hanya dokumen yang relevan dengan task.

## Peran
Tanyakan dulu jika user belum menyebut kamu Agent A atau B.
- A: seluruh Laravel, React Admin HR.
- B: seluruh Flutter, React setup/Maintenance/Superadmin/review wajah, face service Python/FastAPI.

## Aturan kerja
- Satu task satu branch: feat/a-... atau feat/b-..., digabung lewat pull request.
- Ubah API atau skema: perbarui kontrak dan catat di docs/HANDOFF.md sebelum menulis kode.
- Jangan edit area agent lain tanpa handoff.
- Status booking hanya diubah lewat booking service Laravel.
- Migrasi yang sudah di-merge tidak diubah.
- Jangan commit secret atau .env.
- Hal yang tidak diatur PRD: tanyakan, jangan mengarang.
- Sebelum melapor selesai, jalankan test dan sebutkan hasilnya.

<!-- antislop:start -->

## antislop

For UI, copy, people, mobile layout, or code comments work, read these installed skill files directly (use these paths even if a same-named global skill exists):
- Core filter, always on: `antislop`: `.agents/skills/antislop/SKILL.md`
- UI / visual: `antislop-ui`: `.agents/skills/antislop-ui/SKILL.md`
- Mobile / responsive: `antislop-layoutmobile`: `.agents/skills/antislop-layoutmobile/SKILL.md`
Before starting, follow the core's "Two Usage Modes" section in strict order: explicit session instruction first, then global preference, then ask. A session instruction always wins. For a resolved mode, say `antislop active: <mode> (session override).` or `antislop active: <mode> (global preference).` once before presenting findings or making edits, using the actual mode and source. Acknowledging the user's request without naming the source does not replace this notice.
Only an explicit choice of antislop during or after selects a session mode. A request to review, audit, or avoid file edits does not select a mode; read the global preference in that case. Another skill's mode does not select antislop's mode.
If the mode is unresolved, ask during/after and end the response; wait for the answer before any UI review, planning, or concept. For read-only tasks, put the active-mode notice only at the start of the final answer, never in progress messages. For editing tasks, announce before the first edit and omit it from the final answer.
To update antislop later: `npx antislop-ai --update`, or run `npx antislop-ai` and pick Overwrite them.

<!-- antislop:end -->