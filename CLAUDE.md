# Project rules for Claude

## What this is

YourMotherIsALogFile is a holder repository for a single long log file, created to document a failing
`yarn install` for a Sparkplug TCK issue. There is no code and no build step. `Readme.md` points at
`Logfile.md`.

- `Logfile.md`: the captured log, the reason the repository exists.
- `Readme.md`, `License.txt`: the pointer and the license.

## Editing it

There is almost nothing to change here. Do not trim `Logfile.md`, the full log is the point.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Comments in any file are **English**, regardless of the language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages nor documentation. Use a regular
  hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`.
