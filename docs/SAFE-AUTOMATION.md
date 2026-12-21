# Safe automation for unfollow workflows

This document describes a pattern for reviewing and trimming a following
list with an agent or a script, without unfollowing accounts the owner
meant to keep. Every example here is synthetic. Use invented handles and
invented account IDs in public examples, tests, screenshots, and
journals.

## Core rule

Read first, propose second, write last. An unfollow run that cannot show
exactly which accounts it will act on, and how to reverse it, is not
ready to run. Unfollowing is socially visible and sometimes hard to
reverse, so it gets more care than a private cleanup task.

## The five gates

1. **Dry run first.** The first pass is read-only. It produces a
   proposal list with a reason per account, and it changes nothing.
2. **Explicit IDs.** Writes act on a named list of account IDs from the
   dry run, never on a fresh query at write time. Lists change between
   the proposal and the write.
3. **Caps.** Each run has a maximum number of unfollows, set before the
   run starts, and a minimum delay between writes. When the cap is
   reached, the run stops and reports.
4. **Journal.** Every write is recorded with the account ID, the
   synthetic-safe handle, the rule that matched, and the restore step.
   See `examples/synthetic-journal.json` for the shape.
5. **Restore path.** The journal doubles as a refollow list. Restoring
   is itself a proposed, capped run, because refollowing in bulk can
   trip the same platform limits as unfollowing in bulk.

## Protected accounts

Keep a protected list that no rule can override. Typical entries, shown
here as synthetic placeholders:

- `@example-close-friend` for people the owner knows personally
- `@example-work-account` for professional contacts
- `@example-community` for groups and community accounts
- Any account the owner names, for any reason, without debate

A protected account is excluded from every proposal, even if a bulk
rule matches it. Exclusions are counted and reported.

## Proposal-only steps

Some steps are never executed by automation alone. They are prepared as
a proposal and wait for a human decision on that exact list:

- Unfollowing any account the owner has interacted with recently
- Unfollowing mutual follows
- Any batch above the run cap
- Blocking, muting, or removing followers (different actions with
  different social costs; never bundle them into an unfollow run)
- Any account not present in the dry run

## Platform limits and terms

- Use only official APIs or interfaces the platform provides for this
  purpose. Do not automate around rate limits, login challenges, or
  access controls.
- A rate limit response is a hard stop for the run, not a cue to slow
  down and keep going in the same run.
- Keep volume close to what a person doing this by hand would produce.

## Worked synthetic example

Dry run output, invented for illustration:

```text
rule: inactive-180-days-no-interaction
matched: 38 accounts
protected exclusions: 5
mutual follows in match set: 4 (proposal-only, held back)
cap for this run: 15 unfollows
proposed action: unfollow the 15 listed account IDs
restore: refollow from the journal, as its own capped run
```

The owner approves the exact list of 15 account IDs, or edits it, or
declines it. Approval of one list is not approval of the next list.

## Stop conditions

Stop the run and hand off (see `docs/HANDOFFS.md`) when:

- The platform returns a rate limit, a challenge, or an auth prompt
- The matched count differs from the dry run count
- A protected account appears in the write list
- The journal cannot be written
- The owner asks to pause, for any reason

A stopped run that reports clearly is a success. A finished run that
cannot be audited is a failure.
