# Public repository boundary

This repository is the open-source social cleanup skill package, separate from
all personal installations and from the Gmail repository.

- Never copy actual profiles, handles, contact lists, schedules, journals,
  screenshots, private paths or preferences into this repository or its PRs.
- Use synthetic fixtures and empty templates. Personal projects require separate
  directories, state and commits. Do not read personal state to populate examples.
- Share generic improvements only after removing personal assumptions. Never
  overwrite a personal installation during a public update.
- Before publication inspect the diff, tracked files and commit metadata; use a
  public noreply identity. .gitignore is not a safeguard for tracked data.
- Bundle only explicitly listed public files. Keep source references synchronized
  with `python3 scripts/check.py --sync` and run checks/tests after changes.
- Update docs/INDEX.md when documentation changes. Live social-account actions
  are not part of repository tests or publishing authorization.

## Secrets

Never write a secret into any file: code, config, docs, notes, prompts, submission notes, logs or commit messages. That covers API keys (RevenueCat and Stripe `sk_` keys included), Supabase service role keys and JWT secrets, access tokens (Codemagic, Vercel, GitHub, Expo), deploy keys, and the contents of `.p8` or `.pem` files. Write where the secret lives instead, for example "RevenueCat dashboard > API keys" or "Supabase secrets", and read it from an environment variable. The secret-scan check (`.github/workflows/secret-scan.yml`, rules in `.gitleaks.toml`) fails any pull request that adds one. If a real secret was ever committed, removing it is not enough: say so, so the key gets rotated.

# AGENTS addendum: safe unfollow automation

Add this section to the repository `AGENTS.md`. Do not replace the
existing file. This addendum is a proposal for the maintainer to merge
by hand, so local conventions in the current file stay intact.

## Rules for agents working in this repository

1. **Dry run first.** Any unfollow feature, script, or example starts
   read-only and produces a proposal list with a reason per account
   before it writes anything.
2. **Explicit IDs only.** Writes act on the exact account IDs in an
   approved proposal. Never re-run a query at write time and act on
   whatever it returns.
3. **Caps and delays are hard.** Respect the per-run cap and the
   minimum delay between writes, both set before the run. Stop at the
   cap and hand off. Never raise a cap mid-run.
4. **Journal every write.** Record account ID, handle, matching rule,
   and restore step. If the journal cannot be written, do not write to
   the platform.
5. **Protected accounts win.** No rule overrides the protected list.
   Count and report exclusions. Mutual follows and recently interacted
   accounts are proposal-only.
6. **Do not bundle actions.** Unfollow, block, mute, and remove-follower
   are separate decisions with separate proposals. Never combine them
   in one run.
7. **Always hand off.** Finished, capped, blocked, or empty, every run
   leaves a handoff in the shape in `docs/HANDOFFS.md`.
8. **Synthetic examples only.** Public code, docs, tests, and journals
   use invented handles and invented account IDs. Never commit a real
   following list, follower list, journal, or interaction history.
9. **Respect platform limits and terms.** Use official interfaces
   only. A rate limit, challenge, or auth prompt ends the run. Report
   it verbatim in the handoff. Do not retry in a loop and do not
   automate around access controls.
10. **No fake fixes.** Do not mark a run verified because a script
    exited cleanly. Verify by reading back the journal and checking a
    sample of the changed accounts.

## Before opening a pull request

- [ ] New behavior has a dry-run mode and it is the default
- [ ] Writes are capped, delayed, and journaled with a restore step
- [ ] Protected-account exclusion is tested with synthetic data
- [ ] No real account data appears anywhere in the diff
- [ ] Docs updated: `docs/SAFE-AUTOMATION.md` and `docs/HANDOFFS.md`

## Private details

This repo is public. Nothing private goes in it: no personal contact details, home folder or cloud drive paths, links to private docs, chats or agent sessions, account, organization or payment ids, notes about which account is used where, hosting or DNS account details, names of the owner's private repos, and no private working notes. Working notes means plans, backlogs, progress or status logs, handoffs, session logs, TODO and triage lists, and agent memory. Keep those in a private place and leave at most a one-line pointer here ("kept privately by the maintainer"). Examples come from invented or public sources, never from the owner's own setup retold in generic words. Use `example.com` addresses and `/Users/<you>/` style placeholders.

Turn on the pre-push hook once per clone with `git config core.hooksPath .githooks`; it runs `python3 scripts/check-private-info.py` on what you push and stops the push if anything matches. The `privacy-check` workflow runs the same check on every push and pull request and fails without showing what matched. A file that looks like a working note but is public on purpose (a template, a contributor guide) is listed in `.github/private-notes-allow.txt`. A branch is public as soon as it is pushed, so a fix after the fact still leaves the old commit readable until it is purged.
