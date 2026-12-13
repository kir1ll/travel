# Environment

## [2026-11-05] Agent setup and import verification

- Registered agent ID/name: `travel`; identity emoji: 🧳.
- Workspace: `/home/kir1ll/projects/travel`; agent state: `/home/kir1ll/.openclaw/agents/travel/agent`.
- No model override or channel binding added; inherited defaults preserved.
- Extra memory root: `/home/kir1ll/projects/travel/.agents/context` only; initial indexing completed with 7 files.
- `openclaw skills list --agent travel --json` discovers `travel-expenses-usd` from `openclaw-workspace`, eligible, model-visible and user-invocable.
- Skill quick validation passed. Destination content is byte-for-byte identical to the source SHA-256 in PROVENANCE.md.
- `openclaw config validate` passed. The shared memory-workflow verifier reported 0 failures, including travel keyword/vector indexes and scope.
- Conversation import covers the supplied expense-skill discussion; no raw transcript or unrelated main memory was copied.
- No live first-session agent test or real expense-file conversion has been run. Local configuration/discovery/index checks do not claim a live agent turn.
- Local git only; no remote mirror or push.
- Original personal-library entry was removed through Skill Workshop after local commit `21ae626`; the project skill is canonical. Existing sessions may retain the old pinned revision; new sessions use the workspace skill.
- Agent-scoped CLI recall returned the imported rounding/subtotal contract and the fullwidth-dollar preference without stale/disabled warnings.

## [2026-11-05] First expense-note conversion verified

- Processed `expenses/Spain - Morocco - Italy budget.md`; returned sibling `Spain - Morocco - Italy budget-usd.md`. The source copy matches the inbound attachment byte-for-byte (SHA-256 `94d464385db960f5f1313450960b5fd42287462097ee3bd8f4331639ae4b3cfd`), and the inbound attachment was left unchanged.
- Used only the note's rates: EUR × 1.1214, AED × 0.2723, RUB ÷ 83.76. Converted 38 expense lines with Decimal half-up rounding and fullwidth dollar annotations; added five outer totals and one nested subtotal.
- Section totals: tickets ＄5287; accommodation ＄3670; daily ＄3163; budget ＄1392 (including other shopping ＄410); debt ＄141. Sum excluding the separate debt section: ＄13512.
- The Strokes parenthetical describes an expected 230e refund, not a received refund or additional expense. Counted the full 420e as ＄471 and did not deduct the prospective refund. This is document-specific treatment, not a new standing preference.
- Verification passed: every line's Decimal result independently matched exact-rational arithmetic; displayed values reconcile to section totals; stripping generated annotations/totals restores source bytes; a simulated second pass makes no duplicate annotations or totals; saved output was read back. This supersedes the initial setup note that no real expense-file conversion had been run. No booking, payment, external message, or publication performed.

## [2026-11-05] Revised expense note verified

- Preserved the second inbound attachment as `expenses/Spain - Morocco - Italy budget-2.md` (SHA-256 `306cd9aa3c2cb3b8af277fc732d1c0a650cb1d485ca2e71dc08bff5951c9e6a2`); generated sibling `Spain - Morocco - Italy budget-2-usd.md`. The first revision and both inbound attachments remain unchanged.
- The new note adds 229e to the 20.10 daily line and appends a literal `a` to the cash description `Мароккоa`; the cash amount remains original USD 200. Preserved both textual changes exactly.
- Converted and verified all 38 expense lines using the same supplied rates and rounding. The full 20.10 expression rounds once to ＄267; daily total is ＄3419. Other section totals are unchanged; combined total excluding the separate ＄141 debt section is ＄13768.
- Direct EUR spending is €6354: tickets €783, accommodation €2092, daily €2518, budget €961. Verified the original-currency sum independently. The prospective 230e refund is neither additional spending nor a received refund; it remains undeducted.
- Passed independent exact-rational arithmetic checks, subtotal reconciliation, source-byte reconstruction, prior-revision preservation, output readback, and second-pass idempotence.

## [2026-12-03] Security maintenance: Codex sandbox and temp path repaired

Kirill requested the Kotok sandbox fix and checking every other agent. Security
reproduced Travel's missing openclaw-sandbox:trixie-slim error, then built the exact
selected 12.1 image (7f1518b73e46) for all five business agents; old image retained.
Travel's first post-build Codex command exposed a stale .openclaw directory owner
(hostUID/GID100000, mode0755). Verified rootless namespace mapping and repaired ONLY
that directory's owner to Kirill1000:1000, retaining0755; created tmp0700. No sudo,
recursive changes, config/policy edits or .git/.codex writes.
Fresh Travel Codex retest returned PASS: UID1000,/workspace,Python3.13.5,RWworkspace,
RO.git/.codex. Independent host checks also verify ROroot/networknone/droppedcaps.
Full evidence/limits: /home/kir1ll/projects/security/reviews/kotok-codex-2026-12-03/REPAIR.md.
No business operations or git changes; this note remains for owner/main review.
