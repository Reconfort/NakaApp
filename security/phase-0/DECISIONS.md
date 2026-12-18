# Phase 0 — Decisions log

| Date | Decision | Basis | Owner |
|---|---|---|---|
| 2026-12-18 | Trusted source revision = `6757ba7` (source only, not artifacts), conditional on A-07 sign-off (33 files, incl. G-10/G-12), CRLF normalisation and handling of stale `origin/main` (G-07). Fallback: `6f95f01`. | Agents A and G | Lead — pending founder sign-off |
| 2026-12-18 | B-06 merged into F-01 at High (argon2 0.45.1 parameter order breaks every login with the strict format check). | F-01 lead-verified | Lead |
| 2026-12-18 | P0-004 re-rated Critical → High: bundled binary rebuilds bit-for-bit from source; still unfit to ship (glibc 2.39, no pinned hash). | C, lead re-hash, G | Lead |
| 2026-12-18 | P0-005 re-rated High → Critical (probable execution on the Mac 2026-11-18, G-01); P0-006 restored to High; P0-007 → Critical. | G, lead re-verification | Lead |
| 2026-12-18 | Plan file name: `security/phase-0/remediation-plan.md` (spec §4 Stage 0C spelling). | G-16 | Lead |
| 2026-12-18 | Incident scope declared account-wide (three GitHub accounts, ~25 local repos). Remediation beyond NakaApp needs founder direction; not started. | G-02, L-01 | Founder |
| 2026-12-18 | No remediation starts (Stage 0D) while Critical findings P0-001/2/3/5/7, A-05, G-01/02/03, L-01 are unexplained or uncontained. | Spec §4 | Lead |
| 2026-12-18 | Stage 0C remediation plan scoped to **NakaApp only**. Other repos' findings stay open and unremediated. The Mac (P0-005) and `Reconfort` account (P0-003) remain preconditions because NakaApp shares them. | Founder answer "NakaApp only for now" | Founder |
