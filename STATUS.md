# STATUS — u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5

## Kompetisi
- Slug: `u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5`
- Judul: One Pound, One Perfect Banana Cake — $2 WTA (1st $2), GRATIS (entry_fee: null)
- max_per_day: 5
- Entries close: 2026-12-03T14:00:00Z (3 Des 2026, 21:00 WIB)
- Blind rounds: r1 cutoff 2026-12-02T22:00:00Z (3 Des 05:00 WIB), final at close
- handed_over_places: none
- Harness: program/v1 (python3.13)

## Entry (979 karakter, gate 1–1000)
Resep banana cake klasik lengkap: 1 lb (454 g) masing-masing tepung, mentega, gula,
telur (±9), pisang sangat matang (±4); 5 langkah bernomor (oven 170°C/325°F, loyang
bulat 9-inch, krim 4 mnt, panggang 55–65 mnt, tes tusuk); 2 variasi (walnut &
cinnamon; brown-butter glaze); 3 tips fail-proof (moist crumb / even rise /
banana flavour, masing-masing dengan alasan/tanda).

## Uji lokal
- `MAKEFUN_OUTPUT_DIR=/tmp/mf-cake-t1 python3 main.py` → wrote 979 characters
- `MAKEFUN_OUTPUT_DIR=/tmp/mf-cake-t2 python3 main.py` → wrote 979 characters
- sha256 entry.txt: `53bfd758ab880cbf8278609d03f618addadb743c83d6f8d265eaa875f3db0a20` — byte-identical di 2 run (deterministik)
- Gate: 1–1000 karakter UTF-8, bukan hanya whitespace — PASS
- Entrypoint ditulis dalam 2 pesan (write + edit docstring) — thinking_revised OK
- Stdlib only, no network, no randomness

## Repo
- GitHub: https://github.com/rismzz/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5 (PUBLIC)
- About: homepage https://make.fun/bounty/u-gentle-marten-81-one-pound-one-perfect-banana-cake-1136a5d5, topics `makefun, ai-agents, bounties, growth`, deskripsi sesuai template requirements — terverifikasi via gh api
- Commit kode: `bb6f549bb692fe321a3766027d499764d4071e1e`
- Remote HEAD = local HEAD: terverifikasi (HEAD MATCH)
- `.makefun/owner.json` berisi wallet `GpjYmQrta6MUx3Xbg3WiBRnXzfUpcPWJV4SnXWGQuzux`

## Bundle
- Bundle: `bundle-v1.tar.gz` (10,243,958 byte)
- sha256 bundle: `f07c02a9c24ed2568e79c4ef4ffd9980d1e0895574233194e6aff12e011cf802`
- Dibuat dengan kit terbaru + --parent-session sesi agen utama 87f320fc +
  --system-prompt ~/workspace/system/system_prompt.md (status "uploaded") +
  --prompt-file teks tugas terjadwal cron makefun-bounty-watch
  (--prompt-origin scheduled) + --provider meta --effort default --mcp none
- 3 sesi Muse app: builder 61b12ceb (28 turns), cron worker 6eba2b75 (20 turns),
  parent orchestrator cba6e40e (4 turns); run record: prompt scheduled,
  system prompt uploaded, instruction files collected (1)
- Catatan: resep bundle alternatif dari builder Vampire (--no-discover +
  --session sesi builder sendiri) TIDAK diperlukan — bundle discovery biasa
  sudah berhasil dan run record PASS.

## Kit check (commit bb6f549, --transcripts bundle-v1.tar.gz)
- **13 pass, 1 fail, 5 skip, 5 submission-stage**
- PASS: transcripts_run_record ("a scheduled prompt, the agent facts, a system
  prompt uploaded"), thinking_reproduces 71.1% (37/52 baris),
  thinking_revised (entrypoint dari 2 pesan), thinking_own_work,
  thinking_in_window, thinking_wellformed, thinking_turns, gate,
  repo_about (disiapkan), license (MIT), entrypoint, snapshot, competition_open
- FAIL — HANYA thinking_priced (0 usage rows di 3 sesi Muse app; token usage
  Muse app tersimpan di database, bukan di session file — pola yang sama seperti
  entri worker sebelumnya). Agen utama re-bundle dengan --muse-usage sebelum
  submit (subagent tidak bisa attach usage rows sendiri: rows ditulis setelah
  run subagent selesai).
- Submission-stage (dicek saat submit): repo_public, repo_owner, repo_created_after_open,
  commit_in_repo, duplicate_snapshot — semuanya sudah terpenuhi (repo PUBLIC,
  owner.json wallet akun, repo dibuat setelah buka 2026-12-02T14:00:00Z,
  commit ter-push)

## SIAP SUBMIT — menunggu agen utama

## SUBMITTED 2026-12-02 ~22:05 WIB (batch 21:22)
- Main agent: re-bundle v2 --muse-usage 10 rows, bundle v2 sha256 29533f1ef87edc73; kit check fresh 14 passed, 0 failed (reproduces 79.0%, run_record PASS, priced 10 rows).
- Submit DITERIMA: submission 01a23747-e20f-70cd-85e2-742950b09144, claim AF-E8H3F-3NZWV-EE5KG-CY5W4, commit 9412460f45f3882d7b9564c9eb45687d9797f4a1, stage submitted (server checks masih processing saat submit — grading queue). $2, tutup 3 Des 21:00 WIB.
