# BUGHUNT-FINDINGS — prefaces_pe — 29.12.2026

_Created: 29-12-2026 · Last updated: 29-12-2026_

_Dr. Mārcis Gasūns_

Nightly bug hunt (MG ruling 26-09-2026: nightly, one repo, auto-fix HIGH). Focused static + live-probe hunt of the CODE surface: [.githooks/](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/pre-push) (secret-gate hook family), [.github/workflows/](https://github.com/gasyoun/prefaces_pe/blob/main/.github/workflows/secret-scan.yml), [prefaces/discover.py](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/discover.py) and the manifest artifacts next to it. Scans (26 PNGs) and OCR markdown are data, not code. Session: GLM-5.3-Flash (zai-coding-plan), opencode nightly lane, 29-12-2026.

**Verdict: no HIGH findings — Phase 3 auto-fix is a no-op. 3 MEDIUM + 4 LOW, every one with a probe actually run tonight.** No committed secrets (gate full-tree scan clean), no money rows, CI green. The secret-gate family and `dependabot-auto-merge.yml` are byte-identical to sibling [prefaces_pgn](https://github.com/gasyoun/prefaces_pgn/blob/main/BUGHUNT-FINDINGS-prefaces_pgn-28.12.2026.md) (hunted 28-12-2026) — those findings are re-confirmed here as same-class with fresh local probes, not re-derived.

---

## M1 · MEDIUM · prefaces/_manifest.txt — committed manifest is corrupt, not reproducible by its generator, and contradicts both the .md frontmatter and the live site

[prefaces/_manifest.txt](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/_manifest.txt) should be the output of [discover.py:21-23](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/discover.py#L21) (26 sorted unique `NN|image` rows). The committed file is none of that:

- **Duplicate keys:** 35 rows for 26 keys — `18|`–`26|` each appear twice ([first occurrence empty at L2](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/_manifest.txt#L2), filled again at [L27-L35](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/_manifest.txt#L27)). Any consumer keying by first occurrence reads empty for 18–26.
- **Order the generator cannot produce:** rows interleave `01,18,02,19,03,…`; discover.py writes `for nn in sorted(out)`. Live proof tonight: a stubbed run of the committed script emits exactly 26 rows in `01..26` order — the committed 35-row interleaved file is not generator output.
- **Contradicts the ground truth twice over:** the `.md` frontmatter is the real mapping (`pepref01.md: source_scan: pe_Page_001_Image_0002.png`, 02→003, 03→005, 04→006), and a live 12-second run of `discover.py` against the CSP site returned `01|pe_Page_001…, 02|pe_Page_003…, 03|pe_Page_005…` — matching the .md. The committed manifest instead carries rows 08→`pe_Page_910`…26→`pe_Page_928` (an older site state) and empty rows 01–07/09–13 even though `scans/pe_Page_907-909` and `pe_Page_911-915` exist on disk.
- **Zero consumers:** repo-wide grep finds no reader of `_manifest.txt`, `_manifest2.txt` (21 rows, keys 08–12 missing, all empty) or `_man.txt` (7 empty rows) — two dead scratch siblings committed beside it.

Effect: three sources of truth for one mapping (manifest vs frontmatter vs live site), two of them stale in-tree. Report-only per mandate (MEDIUM); alignment (regenerate / delete the manifest trio in favour of the frontmatter) is an owner call.

## M2 · MEDIUM · .github/workflows/dependabot-auto-merge.yml:21 — mutable action tag on a `contents: write` job (same-class as pgn M2)

[dependabot-auto-merge.yml#L21](https://github.com/gasyoun/prefaces_pe/blob/main/.github/workflows/dependabot-auto-merge.yml#L21) uses `dependabot/fetch-metadata@v3` — a mutable tag — in a job declared with `contents: write` + `pull-requests: write` ([L9-L11](https://github.com/gasyoun/prefaces_pe/blob/main/.github/workflows/dependabot-auto-merge.yml#L9)). The repo's own convention pins actions to full SHAs precisely against this ([secret-scan.yml:48-49](https://github.com/gasyoun/prefaces_pe/blob/main/.github/workflows/secret-scan.yml#L49): "Pinned to a full commit SHA (semgrep github-actions-mutable-action-tag)"). The workflow is live, not dormant: Dependabot PRs #9/#10 were auto-merged through it on 24-12-2026 (CI history probed). File is byte-identical to [prefaces_pgn's M2](https://github.com/gasyoun/prefaces_pgn/blob/main/BUGHUNT-FINDINGS-prefaces_pgn-28.12.2026.md) (`diff` → IDENTICAL).

## M3 · MEDIUM · .githooks/secret_rules.py:116 — quoted assignments lose the full key name; benign `_PATH`/`_URL` exemptions never fire (same-class as pgn M1)

The key-recovery regex at [secret_rules.py:116](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/secret_rules.py#L116) is `([A-Za-z0-9_]+)\s*[=:]\s*$` with **no trailing-quote class**, so for a quoted value it fails to match and the code falls back to `ASSIGN_RE` group(1) — the truncated key (`SECRET_KEY` instead of `SECRET_KEY_PATH`), which [does not end with the benign suffixes](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/secret_rules.py#L38). Live contrast probe run tonight against this repo's own copy (identical bytes to pgn's):

- `SECRET_KEY_PATH = "aB3xY9…(32 ch)"` (quoted, benign `_PATH`) → **assign HIT** (`aB3xY9…(32 ch) H=4.79`) — false positive;
- the same line unquoted → **clean**;
- recovery regex on the quoted prefix → `None`; on the unquoted prefix → match.

Effect: false BLOCK on pushes carrying quoted benign key-shaped evidence strings (fail-closed direction — an availability defect, not a leak). Proven in production on the sibling: [the gate blocked pgn's own report push](https://github.com/gasyoun/prefaces_pgn/blob/main/BUGHUNT-FINDINGS-prefaces_pgn-28.12.2026.md). `core.hooksPath` is wired to `.githooks` in this repo (probed), so the gate is live on every push here too.

## L1 · LOW · .githooks/secret_gate.py:319 — `--all-files` with a bogus `--root` silently reports CLEAN (fail-open on misconfiguration)

[secret_gate.py#L319](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/secret_gate.py#L319) resolves the root without checking it exists; a tree scan over a nonexistent directory yields nothing and reports clean. Live: `secret_gate.py --all-files --root /definitely/nonexistent_dir_xyz` → `secret-gate v1.11.0: clean (working tree /definitely/nonexistent_dir_xyz)`, `rc=0`. Against the gate's own fail-closed philosophy (a mis-wired pre-push returns 2). Latent here — shipped entry points pass `.` (CI) and `repo_root()` (hook) — but the flag is installer-surface estate-wide. Same as [pgn L1](https://github.com/gasyoun/prefaces_pgn/blob/main/BUGHUNT-FINDINGS-prefaces_pgn-28.12.2026.md) (identical copy).

## L2 · LOW · prefaces/discover.py:21 — `_manifest.txt` written to the CWD, not the script's directory

[discover.py#L21](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/discover.py#L21) opens `_manifest.txt` relative to the CWD with a truncating `open(..., "w")` and no CLI args. Live proof tonight: the committed script run with CWD=`$TMPDIR/cwdproof.*` (network stubbed) wrote the manifest **into the temp CWD** (780 B) while `prefaces/_manifest.txt` stayed untouched — any natural invocation from the repo root drops a stray root-level manifest beside the committed one in `prefaces/`.

## L3 · LOW · prefaces/discover.py:7-18 — terminal failures retried as transient; worst case ≈ 50 min silent

The retry loop treats every failure the same: HTTP 404s and pages that load but contain no `_images/*.png` match are retried 6× with `sleep(2)` ([discover.py#L7-L18](https://github.com/gasyoun/prefaces_pe/blob/main/prefaces/discover.py#L7)) — including a pointless sleep after the final attempt. Worst case 26×6×(30 s timeout + 2 s) ≈ 50 minutes with only per-attempt stderr lines and an empty-value row at the end (rows `09|`–`13|` in the committed manifest are exactly such silent empties).

## L4 · LOW · .githooks/secret_gate.py:149-157 — inert `headers_left` slot-counting and hunk line drift off `--unified=0` (same class as pgn L4/L5)

[secret_gate.py#L149](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/secret_gate.py#L149) counts header slots and [L117](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/secret_gate.py#L117) parses hunk starts; off a non-zero unified context the added-line numbering drifts, and the slot counter can mis-count on unusual header orders ([L152-L157](https://github.com/gasyoun/prefaces_pe/blob/main/.githooks/secret_gate.py#L152)). Inert in this repo: both callers pin `--unified=0` (the hook's `diff_for_range` and the CI `--range` step). Identical copy to [pgn L4/L5](https://github.com/gasyoun/prefaces_pgn/blob/main/BUGHUNT-FINDINGS-prefaces_pgn-28.12.2026.md).

---

## What verified green

- **No committed secrets:** `secret_gate.py --all-files` over the full tree → `clean`, `rc=0` (PNG scans binary-skipped by the NUL check).
- **Gate alive:** positive control with a fake `ghp_…` token → 2 hits (token class + assign heuristic, H=5.39) — the gate is not dead.
- **CI probed live:** secret-scan `success` on main pushes (runs 51642543857, 49261156977) and Dependabot Updates `success` (28-12) — no red fail-closed signal.
- **`core.hooksPath = .githooks`** wired (probed) — the pre-push gate runs on this repo's pushes, including this report's own.
- `py_compile` clean on `discover.py`, `secret_gate.py`, `secret_rules.py` (run in the landing worktree).

## Phase 3 — auto-fix (MG ruling 26-09-2026)

Auto-fixes HIGH CODE bugs only. **No HIGH code bugs found** — no crash, data-loss, money or security-compromise path; no committed credentials, keys or money rows (gate scan clean) — so **no auto-fix and no mandatory credential GTD row tonight**. M1–M3 and L1–L4 are report-only per mandate.

_Elapsed: ~20 min wall (hunt + live probes 03:00–03:12 MSI; report + worktree PR + merge to ~03:20)._

_Dr. Mārcis Gasūns_
