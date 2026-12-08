---
name: code-comments
description: Make the code carry its own meaning so it needs no comments, and delete comments that fail a short keep list. Use when writing or editing code, when the user wants comments cleaned up or mentions "no comments", or before committing or reviewing a diff.
---

# Code Comments

Code carries its own meaning. A comment that explains our own code is a **confession** that the code failed to: fix the code, then delete the comment. The default for every comment is **delete**.

## The keep list

A comment survives only when it matches one clause. When you are unsure whether a clause applies, delete.

1. **External constraint**: behaviour forced by a dependency, platform, vendor, protocol, or spec we cannot reshape. Name the source, link the issue or spec when one exists, and for a workaround state the condition for removing it. Surprises in our own code never qualify: fix the code.
2. **Public contract**: a doc comment on an exported API stating what the signature cannot (units, error modes, ordering, performance). A doc comment that restates the signature is a confession, not a contract.
3. **Unencodable invariant**: a rule that no type, runtime check, or test can hold, stating where it is enforced.
4. **Issue link**: a TODO or constraint that links a real issue, RFC, or spec.
5. **Tool directive**: pragmas, `prettier-ignore`, and lint suppressions for style-only rules or proven false positives. A suppression on a rule that guards correctness or safety means the code is wrong: fix it.
6. **Legal**: license and copyright headers.

A kept comment holds only what the code cannot say: trim it sentence by sentence.

## Make the code say it

Where a comment wants to go, or where one fails the keep list, move its meaning into the code. Reach for the cheapest move that works:

1. **Name**: rename the variable, function, or constant to carry the meaning, units included (`timeout` becomes `timeoutMs`).
2. **Extract**: pull the commented block into a function or named local whose name is the comment.
3. **Type**: make the wrong state unrepresentable. `{ start, durationMs }` replaces `{ start, end } // start <= end`; reach for non-empty types, branded IDs, discriminated unions, and exhaustive `never` checks.
4. **Structure**: enforce ordering through data flow (`initAnalytics(loadConsent())`), replace a copied value with a reference to its source, delete dead paths, fix the root cause rather than guarding the symptom.
5. **Check**: an assertion, test, or lint rule that goes red when someone breaks the constraint. This is where "do not remove" and "keep in sync with X" live.

## Confessions to recognise

Each of these is a deletion. Delete it whole: rewording a confession into a shorter justification keeps the confession.

- **Narration**: what the next line does.
- **History**: "previously", "changed from", "after the refactor", "as discussed", "added for X". History belongs in the commit message and PR.
- **Perishable state**: "currently", "for now", timings and counts that drift.
- **Authority markers**: `IMPORTANT`, `do not remove`, `too risky`, `fine for now`. Treat each as a claim: trace the symbol it guards. A real constraint gets encoded as a **Check**; then the marker goes either way.
- **Clutter**: docstrings that restate the name, section banners, end-of-block markers, author and date tags, commented-out code.

## While writing code

The keep list is the gate. A comment goes in only with a clause behind it; every other urge to comment marks a spot to apply **Make the code say it**.

## Cleanup pass

Run this when the user asks for comments cleaned up, or before committing or reviewing code this session wrote.

1. **Scope** to comments added or changed in the diff against the merge-base with the base branch. Stay on those lines.
2. **Judge with a fresh reader.** Dispatch a subagent, started with a fresh context window: you remember why each comment was written, and the next reader will not. Hand it the diff and this skill's keep list and confessions. It reads each touched file whole (a comment's truth is decided by the code around it), deletes every comment that fails the keep list, and edits nothing else. For each deleted comment that was covering for unclear code, it reports `MUST KILL <symbol>: <fix> (<file:line>)`, naming a real symbol and a move from **Make the code say it**.
3. **Verify** the subagent touched only comments: run `git diff --word-diff` and revert any hunk that changes code.
4. **Fix** every `MUST KILL` yourself with **Make the code say it**. When encoding a constraint as a **Check** needs a decision from the user, ask; the comment is deleted either way, and the constraint is reported open.
5. **Report**: the number of comments deleted first, then each kept comment with its keep-list clause, then each `MUST KILL` as fixed or open.

The pass is done when every comment on the changed lines carries a keep-list clause or is gone, and every `MUST KILL` is fixed or reported open.
