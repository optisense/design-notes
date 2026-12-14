---
name: project-memory-backup-design-notes
description: "Backing up Claude memory to private GitHub repo optisense/design-notes; FIRST PUSH SUCCEEDED 2026-12-14; daily launchd backup is next"
metadata:
  node_type: memory
  type: project
  originSessionId: e67c51ee-5dc7-49ab-8b68-7419c81fbcaf
  modified: 2026-12-14T14:14:41.618Z
---

Goal: back up the memory folder (~/.claude/projects/-Users-jacksonjewett/memory, ~205 markdown files, ~3 MB) to the private repo https://github.com/optisense/design-notes (Jackson created it; main branch has only an initial commit).

State as of 2026-12-11 (paused by Jackson, "waste of time right now"):
- Memory folder is already a local git repo on `main` with remote `origin` set and one local commit ("Back up Claude memory"), authored as "design-notes backup" with a noreply email. `.gitignore` has only `.DS_Store`.
- `git config --global credential.helper store` is set. `~/.git-credentials` holds a fine-grained PAT for user jacksonjewett-skyfi (token itself never shown in chat; an earlier token was exposed in a screenshot and must be revoked).
- Push fails with 403 "Permission to optisense/design-notes.git denied to jacksonjewett-skyfi". Token authenticates fine, so cause is one of: org hasn't approved the fine-grained token (pending), token lacks Contents read/write on that repo, or the account lacks write access to the repo.
- Claude's Bash push attempts are blocked by the auto-mode classifier (sensitive-information rule), so Jackson must run the push himself (`git -C ~/.claude/projects/-Users-jacksonjewett/memory push -u origin main`).
- The GitHub connector cannot upload a folder; pushing 3 MB of files through it is not feasible. Browser drag-and-drop upload (max 100 files per batch) is the fallback, but would conflict with the local .git history.

**Why:** memory has been at risk of being lost; Jackson wants an off-machine backup in the org.
**How to apply:** when this comes up again, start by asking whether the token is approved/has Contents write and whether Jackson has write access to the repo. Don't repeat the token-pasting walkthrough; Jackson found it frustrating. Never ask him to type long commands by hand. After the first push works, offer a daily launchd backup script (Claude can't push itself).

**Update 2026-12-11 (later, Guillermo): UNBLOCKED.** The GitHub connector (jacksonjewett-skyfi) can now commit straight to `main` on optisense/design-notes (earlier it got "Changes must be made through a pull request"). A test push of MEMORY.md succeeded (commit e802ed98). Remote main now has README.md + MEMORY.md that local git lacks (unrelated histories), so a local push needs a pull/merge with `--allow-unrelated-histories` first; MEMORY.md is identical so it should merge cleanly. Connector still cannot upload the ~205 files as a folder.

**Update 2026-12-14 (root cause of the local 403 found):** after the branch rule was fixed, local `git push` still returned 403 because the fine-grained token `design-notes` had repository access to optisense/design-notes but its Repository permissions were Metadata (read) + **Actions** (read/write), with **no Contents** permission. Fix: edit the token, add Contents = Read and write (token value stays the same; if it flips to pending, Guillermo re-approves). Also found: git lists credential helpers `osxkeychain` (system) before `store` (~/.gitconfig), so a stale keychain login can shadow the saved token; Jackson already erased the keychain entry. Local state is ready: memory folder committed (e466407) and merged with origin/main; only `git -C ~/.claude/projects/-Users-jacksonjewett/memory push -u origin main` is left. Claude's Bash push is blocked by the auto-mode classifier, so Jackson runs it with `!`. After the first successful push, offer the daily launchd backup script.

**Earlier 2026-12-11:** Cause confirmed. The fine-grained token shows "Pending" on github.com/settings/personal-access-tokens (needs approval by an optisense org owner at org Settings > Personal access tokens > Pending requests). Once approved, just re-run the push; token is already saved in ~/.git-credentials. Next step is waiting on the org owner.

**Update 2026-12-14 (later): PUSH SUCCEEDED.** Jackson ran the local push; remote main moved e802ed9..5c35301 and tracking is set. Remaining: offer the daily launchd backup script (Claude cannot push itself; script must run outside the auto-mode classifier).

**Update 2026-12-14 (final): DAILY BACKUP LIVE.** Script ~/.claude/scripts/backup-memory.sh (commit, pull, push; log at ~/.claude/scripts/backup-memory.log) loaded via launchd agent com.jackson.memory-backup, runs daily 12:00. Test run committed and pushed OK. Bash allow rule added for the script. Nothing left to do; if a push ever fails, check the log.
