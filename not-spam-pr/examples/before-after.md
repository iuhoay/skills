# Before / after

## Diff: fix a nil guard, leave the neighbor alone

**Request:** `User#display_name` blows up when `profile` is missing.

**Before (spam):** also extract `User#formatted_email`, reformat `user.rb`,
add a README note, and rubocop three other models.

**After:** one guard, one test that would have caught it. Mention the email
helper in the reply if it is actually wrong — do not mix it in.

## Diff: change the path, don't wrap it

**Request:** expire unpublished drafts after 30 days.

**Before (spam):** add `DraftExpirationService` and a job that only
calls the existing `Draft` helpers, so the old shape can stay.

**After:** put `expire_unpublished!` on `Draft` (or change the existing
method). Delete the helper the request made wrong. The extra service
file is a layer, not a smaller change.

## Commit message: the spec, not the log

**Request:** drop the redundant `ordered` scope from gallery display
order. The old scope rebuilt a relation and skipped the preload.

**Before (spam):** copy whatever `git log` showed last, or:

```
## Summary
This commit improves gallery ordering to be more robust.

## Changes
- Removed WebPicture.ordered
```

**After:**

```
fix(gallery): drop the ordered scope from display order

sort_by already decides the order. The scope built a fresh relation
and skipped the preload.
```

Subject is the decision. Body is the constraint the diff hides. No
`git log` sample, no template.

## PR body: don't invent a template

No `.github/PULL_REQUEST_TEMPLATE.md`.

**Before (spam):** Summary / Changes / Test plan.

**After:** title is the commit subject. Body is the commit body.
