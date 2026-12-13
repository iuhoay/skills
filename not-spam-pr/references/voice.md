# Commit message

The spec is this file. Do not read `git log` to pick a style.

## Purpose

The message is for the next reader of `git show`, without the chat and
without the PR page. The diff already shows what moved. The message says
why this change exists, and the constraint a later reader would get wrong
from the diff alone.

A subject or body that only restates the diff failed. A file list, a test
plan, and a "This commit improves…" opener fail it too.

## Subject

One line:

```
type(scope): decision
```

- `type` is `feat`, `fix`, `docs`, `chore`, `refactor`, or `test`
- `scope` is the area in one word (`not-spam-pr`, `gallery`). No single
  area: drop the parentheses, `type: decision`
- Imperative, present tense, no trailing period
- The decision — what is now true that was not. Not a filename. Not
  "update X" or "misc fixes"
- The language of the user's request. Do not switch to English to look
  professional, and do not switch away from it either

## Body

A blank line, then prose wrapped at 72 columns.

The body is the why the subject cannot hold: what this replaces, what a
later edit must not undo, what was left alone on purpose.

Omit the body only when the subject already holds that why.

Sentences, not a bullet changelog.

Do not add:

- Headings: Summary, Changes, Test plan, Checklist
- A list of files
- "This commit" / "This PR"
- Emoji
- Co-authored-by, Generated-by, Made-with, or "Generated with …" trailers
  you add yourself (the harness may append one; don't add another)
- Marketing words: robust, comprehensive, enhance, seamless, leverage
- A ticket id, unless the user asked for one

## PR text

Not a commit message. The vanilla-rails handoff in `SKILL.md` runs before
a PR title or body, and only then.

```bash
ls .github/PULL_REQUEST_TEMPLATE.md .github/pull_request_template.md 2>/dev/null
```

If a template exists, fill it. If it does not, the title is the commit
subject and the body is the commit body — for multiple commits, write
one to the same spec. Do not invent a second template, and do not sample
merged PRs to invent a voice.
