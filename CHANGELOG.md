# Changelog

## 1.5.1 - 2026-12-20

- Follow indexed Zstandard histories when Codex stores a logical `.jsonl` path but only `.jsonl.zst` exists. **Repair chats** also corrects stale provider headers left by earlier switches without changing accounts.
- Stream compressed routing updates. Keep a compressed backup for in-place replacements, preserve the old generation if paginated records grow, and refuse to overwrite a reopened or independently changed compressed conversation during recovery.
- Isolate unreadable Windows-protected API keys. Affected profiles stay editable but cannot be applied until a new key is saved.
- Refresh the bilingual desktop UI with a running indicator, clearer selection, scrollable details and a version label. Package the self-contained executable without debug symbols and create optional shortcuts on the current user's desktop.
- Verified compressed default-list visibility and resume with synthetic conversations on the Codex Desktop backend `0.179.0-alpha.5.1`.

## 1.5.0 - 2026-11-12

- Fix cross-provider encrypted reasoning replay that can cause `invalid_encrypted_content` / `Encrypted content item_id did not match the target item id`. On a real credential/endpoint/provider boundary, detach opaque reasoning from model replay while retaining visible summaries, messages, tool calls/results, identities, ordinals and byte boundaries.
- Add **Repair chats / 修复续聊** for histories already switched by an older version. Keep the current account/configuration, bypass the already-active shortcut, and avoid creating another recovery point when nothing needs repair.
- Follow indexed active histories and inherited byte prefixes, including Zstandard-compressed parents/current histories. Skip unrelated copies and archive roots; report missing/ambiguous/archived dependencies before applying changes. Reasoning repair supports compressed files; provider routing retains its existing format restrictions.
- Keep compressed recovery data for changed reasoning records only, within the single latest recovery point. Recover interrupted/partial repairs without truncating new messages; detect locked replacement targets before changing histories.
- Preserve opaque compaction, encrypted messages and encrypted tool records because they may contain irreplaceable context. This repair targets encrypted reasoning, not every possible provider-specific opaque format.
- Verify with unit/regression tests and real Codex 0.167.0-alpha.4.1 using synthetic credentials and loopback Responses: reproduce rejection, complete repaired turns in an original conversation and native fork, preserve tool context, verify repeated repair is a no-op, and detach newly generated reasoning on a normal switch.

## 1.4.0 - 2026-10-09

- Stop making full paginated conversation copies on routine provider switches. Rewrite the first routing header at exactly its existing byte length and append a complete native settings event, preserving every existing message, ordinal, and inherited-history byte boundary.
- Keep only the old header and the intended settings append for rollout recovery. Restore partial writes safely, refuse to truncate independently appended content, and verify new fallback generations before deleting them during recovery.
- When a header lacks room or a rollout cannot use fixed-width routing, reuse an equivalent indexed-safe generation when available; otherwise create a compatible immutable generation with reserved header space for subsequent switches. Preserve old histories and archives.
- Treat matching API keys/auth modes as unchanged despite incidental auth fields. Recognize the same trusted ChatGPT account after token refresh and preserve its current usable credentials before a real switch.
- Skip history-cache backups and SQL updates when legacy byte offsets do not actually change. Continue retaining one recovery point only for changed state.
- Verify six provider switches with real Codex resumes, stable paginated generation counts, real forks, and a loopback model-context check using Desktop backend 0.162.0-alpha.2.

## 1.3.0 - 2026-09-17

- Skip identical profiles without rewriting files, creating backups or restarting Codex; compare TOML/JSON values independently of formatting.
- Query active conversation routes read-only and synchronize only mismatched indexed histories, including newly unarchived conversations. Matching routes allow credential/model/endpoint changes without database writes or full history scans.
- Retain one recovery point for new switches, remove duplicate config/auth snapshots, and back up each database only when an update is required. Preserve the prior recovery point until the next switch succeeds.
- Automatically restore an interrupted operation from its journal with Codex closed; preserve unavailable/ambiguous recovery data and finish interrupted recovery-point rotation on retry.
- Inspect old top-level journals once on upgrade. Preserve pre-upgrade backups, user-created checkpoints and referenced paginated history generations.
- Simplify success messages, move technical details into a collapsed Details panel, and remove forced process termination after normal closure times out.
- Add regression coverage for no-op switching, locked but unchanged histories, recovery retention, interrupted writes and provider-selective synchronization.

## 1.2.2 - 2026-09-15

- Select active rollouts from SQLite's logical thread ID / current path mapping; unreferenced old copies no longer cause false duplicate-ID failures.
- Preserve immutable paginated history using copy-on-write generations: update routing in a new physical rollout, retain the logical thread ID, and keep originals, caches, ordinals, inherited-history references and archived descendants unchanged.
- Recognize physical rollout UUIDs in reverted-thread filenames instead of treating the first embedded session ID as cache ownership.
- Update legacy history projection cursors and turn boundary offsets together; reject unsafe missing-index, shared-path and invalid-offset cases with rollback.
- Add realistic paginated/reverted/forked-history regressions and real Codex fork/read/resume tests, including a loopback-only model-context capture check.

## 1.2.1 - 2026-09-14

- Skip archived_sessions entirely so duplicate archived session IDs no longer block switching.
- Exclude archived thread rows, referenced archive paths, and their history-cache offsets from synchronization, including inconsistent archive flags/paths and stray copies.
- Preserve archived files without deleting, deduplicating, or rewriting them. Unarchive a conversation and switch again to synchronize it later.
- Keep duplicate-ID protection for active histories and add archive-exclusion regressions.

## 1.2.0 - 2026-09-14

- Honor the entered API provider ID even for profiles saved with the old compatibility flag.
- Synchronize local thread provider metadata on every switch so existing and archived conversations remain visible and resumable across providers.
- Update JSONL session metadata, persisted thread settings, SQLite thread provider IDs, and history projection byte offsets together; preserve messages, IDs, timestamps, sidebar placement, and archive state.
- Back up changed JSONL files and SQLite databases (including WAL data), roll back failed writes, and record a recovery journal for interrupted switches.
- Restore ChatGPT accounts to the built-in OpenAI route even when captured with stale API settings.
- Parse TOML syntax to support quoted/Unicode provider names and preserve multiline instructions, comments, and provider-specific headers.
- Recognize legacy API fingerprints and Windows verbatim rollout paths.
- Recheck running Codex processes before applying changes and remove the misleading provider-forcing checkbox.
- Add realistic SQLite/JSONL regressions and an isolated smoke check using the real Codex app server.

## 1.1.0 - 2026-07-29

- Preserve the local thread library by restoring only authentication and managed model-routing keys.
- Encrypt ChatGPT auth snapshots with Windows DPAPI and migrate v1.0 plaintext snapshots automatically.
- Refresh a matched ChatGPT profile from the latest live OAuth state so saved accounts do not retain stale tokens.
- Use the supported `openai_base_url` setting instead of a persistent `OPENAI_BASE_URL` environment override.
- Detect the current `ChatGPT.exe` desktop process as well as legacy `Codex.exe` builds.
- Verify that Codex actually restarts before reporting success.
- Write `config.toml` and `auth.json` transactionally with rollback on failure.
- Respect `CODEX_HOME` and reject credential-store modes that cannot be switched through `auth.json` safely.
- Add regression coverage for thread/state preservation, legacy migration, rollback, and current process paths.
- Add a Windows GitHub Actions build and repair clean-checkout publishing.

## 1.0.0 - 2026-03-29

- Initial public release.
