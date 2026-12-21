# Handoffs for unfollow workflows

A handoff is what an agent or script leaves behind when it stops,
whether it finished, hit a cap, or hit a blocker. The rule is simple:
always leave a handoff, even when there is nothing to report. Silence
reads as either success or a crash, and the owner should never have to
guess which.

## When to hand off

- The run completed and unfollowed accounts
- The run completed and changed nothing
- The run stopped at its cap
- The platform returned a rate limit, a challenge, or an auth prompt
- A proposal is waiting for a human decision
- The dry run and the write list disagree

## Handoff template

```text
Run: <date and time, with timezone>
Mode: dry run | approved write | proposal only
Rule: <rule name>
Matched: <count> accounts
Protected exclusions: <count>
Held back as proposal-only: <count> (for example mutual follows)
Writes made: <count> of cap <cap>
Journal: <path or ID of the journal for this run>
Restore: <how to refollow from the journal, as a capped run>
Waiting on owner: <exact list or decision, or "nothing">
Blocker: <exact error text, or "none">
Next safe step: <one step, or "none">
```

## Synthetic example

```text
Run: 2026-01-15 09:30 UTC
Mode: approved write
Rule: inactive-180-days-no-interaction
Matched: 38 accounts
Protected exclusions: 5
Held back as proposal-only: 4 mutual follows
Writes made: 15 of cap 15
Journal: journals/2026-01-15-inactive.json
Restore: refollow the 15 journaled account IDs, capped at 15, with delays
Waiting on owner: approve or decline the remaining 14 proposed IDs
Blocker: none
Next safe step: owner reviews the remaining proposal list
```

All handles, dates, and counts in this example are invented.

## Rules for a good handoff

1. **Exact, not vague.** Name the rule, the counts, and the journal.
   "Trimmed the list a bit" is not a handoff.
2. **One decision at a time.** If the owner must decide, present one
   list with one clear choice. Do not stack unrelated decisions.
3. **No private detail in public places.** Journals and handoffs from a
   real account stay private. A following list is personal data.
   Public examples use synthetic handles and synthetic IDs only.
4. **State the restore path.** If refollowing may not restore the
   original state (for example a private account must re-approve), say
   so in the handoff.
5. **Report the blocker verbatim.** Copy the platform error text. Do
   not paraphrase a rate limit into "try again later" and do not retry
   in a loop against it.

## What a handoff is not

- It is not permission to run the next batch.
- It is not a summary that hides exclusions or errors.
- It is not a place to paste a real following list, follower list, or
  interaction history into a public repository.
