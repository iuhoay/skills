---
name: not-spam-pr
description: >
  Stop spam PRs: only the change required for the request to be correct and
  green. Commit messages follow the written spec and say why the change
  exists; PR text uses the repo's PR template or reuses the commit
  message. On the request path,
  change or delete the existing implementation rather than wrapping it — a
  smaller overlay is still spam. Load when implementing a feature or bugfix,
  or when writing a commit message, PR title, or PR body. Do not wait for
  the user to say "stop spam PR", "spam PR", "drive-by", or "keep it small".
  Before a PR title or body, hand off to vanilla-rails review on that diff
  and do not edit. A review asked for on its own is vanilla-rails, not this
  skill. Also skip planning and question-it, gh-stack mechanics, Linear
  issue work, and extras the user explicitly asked for.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# Stop Spam PR

House style during implementation and when writing git/PR text. Stop spam
PRs: no drive-by files, no templated PR body. A commit message follows the
written spec and says why the change exists.

## Auto-trigger

Load when:

- Implementing a feature or bugfix
- Writing a commit message, PR title, or PR body

Do not wait for "stop spam PR" / "spam PR" / "drive-by" / "keep it small".

Skip:

- A review asked for on its own — vanilla-rails, not this skill
- Planning, "should I", confirmation (that's question-it)
- gh-stack init/sync/merge/navigation
- Linear issue search/create/update
- Extras the user named in the same request — those are now in scope

## Diff

Name the request in one sentence. Every file and hunk must serve that sentence.

The test: if dropping the hunk would not make the request fail or the tests
go red, it is drive-by. Leave it out.

A smaller overlay is still spam. If the request has to go through existing
code, changing or deleting that code is in scope even when the diff is
larger than a wrapper.

**In:** production code the request needs, including replacing or deleting
the existing implementation on the request path; tests that fail without
the change and pass with it; call sites that would be wrong, wouldn't
compile, or wouldn't boot; schema, locales, or lockfile required by the
change.

**Out:** a new wrapper, service, or adapter around code you could have
changed; adjacent refactors; formatting on files you did not functionally
touch; README/CHANGELOG unless the user asked or recent similar commits in
this repo include them; comment polish; helper extractions "while here";
taste renames; a second bug you noticed; CI, editorconfig, or gitignore
unless the request needs them.

If you notice a real adjacent problem, mention it after the work. Do not mix
it into the diff.

See [references/drive-by.md](references/drive-by.md).

## Replace, don't wrap

Before adding code on the request path, ask whether the existing
implementation is itself the problem. Prefer changing or deleting it
over wrapping it.

The old file's services, wrappers, and stale APIs are not a pattern you
must continue. Tests, public APIs, and other house styles still are.

A delete-and-rewrite of the request path is not drive-by. A new layer
that exists so the old shape can stay is.

## Commit message

Purpose: the message is for the next reader of `git show`, without the chat
and without the PR page. The diff already shows what moved. The message
says why this change exists. A subject or body that only restates the diff
failed. Do not add an action the change did not take.

Do not read `git log` to pick a style. This is the spec.

Subject:

- One line: `type(scope): decision`
- `type` is `feat`, `fix`, `docs`, `chore`, `refactor`, or `test`
- `scope` is the area in one word. No single area: `type: decision`
- Imperative, present tense, no trailing period
- The decision, not a filename and not "update X"

Body:

- Blank line, then prose wrapped at 72 columns
- Why this change, and what it replaces
- No action the change did not take. Not what still must be done, not
  what was left alone
- Omit the body only when the subject already holds that why
- No headings, no file list, no test plan, no "This commit", no emoji,
  no trailer you add yourself, no marketing words (robust, comprehensive,
  enhance, seamless)
- A ticket id only if the user asked for one

See [references/voice.md](references/voice.md).

## PR text

Before a PR title or body, load `vanilla-rails` and follow its review on
this diff. Report only. Do not edit unless asked. If that skill is absent,
or the diff is not Rails application code, skip the pass — do not invent a
review.

PR text is not a commit message. If `.github/PULL_REQUEST_TEMPLATE.md`
exists, fill it. If it does not, the title is the commit subject and the
body is the commit body — for multiple commits, write one to the same
spec. Do not invent a second template.

Do not invent "This PR", emoji, Summary / Changes / Test plan headings, a
trailer you add yourself, a file-by-file changelog, or marketing words.
A template in the repo may require the headings. The commit message never
does.

## Hard rules

- Don't add a file the one-sentence request does not need.
- Don't wrap code on the request path when you can change or delete it.
- Don't reformat a file you didn't functionally change.
- Don't mix a second concern into the same diff.
- Don't read `git log` to choose a commit-message style.
- Don't write a commit message that breaks the spec, or that only restates the diff.
- Don't add an action the change did not take.
- Don't put PR-template headings into a commit message.
- Don't invent a PR template the repo does not have.
- Don't silently open extra commits or extra PRs the user didn't ask for.

See [examples/before-after.md](examples/before-after.md).
