# Prompt Template — Immutable Individual File

Salin template ini untuk setiap prompt baru. Jangan mengedit prompt lama untuk mengganti isi; buat file baru dan isi `Previous Prompt`.

```markdown
# <Judul Prompt>

## Metadata
- Prompt ID: LS-<WORKSPACE>-<DOMAIN>-<NNN>
- Project: Lintas Space
- Workspace:
- Subdomain:
- Prompt Type: INITIAL | REVISION | INVESTIGATION | AUDIT | TEST | DOCUMENTATION | IMPLEMENTATION
- Prompt Status: DRAFT
- Created Date:
- Created By: <PE AI/platform>
- Target Agent: <CE AI>
- Target Branch:
- Phase:
- Approval: NOT REQUESTED | PENDING | APPROVED | REJECTED
- Previous Prompt: NONE | <Prompt ID>
- Supersedes: NONE | <Prompt ID>
- Related Decisions:
- Related Gates:
- Source Repository Branch/Commit:

## 1. Objective
<hasil spesifik yang ingin dicapai>

## 2. Background
<konteks proyek dan alasan task>

## 3. Verified Context
- VERIFIED:
- APPROVED:
- PENDING:
- ASSUMPTION:

## 4. Required Context Loading
<daftar file dan sumber yang wajib dibaca ulang>

## 5. Preconditions
<kondisi awal, branch, environment, dependency, approval>

## 6. Scope IN
<hal yang boleh dilakukan>

## 7. Scope OUT
<hal yang tidak boleh dilakukan>

## 8. Constraints and Safety
<security, no destructive actions, no secrets, no scope changes>

## 9. Required Procedure
<langkah kerja terurut>

## 10. Acceptance Criteria
- [ ] <kriteria yang dapat diverifikasi>

## 11. Tests and Validation
<perintah atau pemeriksaan yang diharapkan; jangan jalankan test berisiko tanpa approval>

## 12. Required Deliverables
- Daftar file berubah.
- Diff/commit/PR reference bila tersedia.
- Execution report dan bukti.
- Test result aktual.
- Known issues dan deviations.
- Workspace Memory updates.
- Handoff untuk agent berikutnya.

## 13. Stop Conditions
<kondisi yang mengharuskan agent berhenti dan meminta keputusan>

## 14. Completion Rule
Prompt hanya dapat dilaporkan COMPLETED jika acceptance criteria terpenuhi dan bukti dicatat. Jika tidak, gunakan PARTIAL, BLOCKED, atau FAILED.
```
