# CLAUDE.md

Guidance for Claude Code and other AI assistants working in this repository.

## Read this first: the repository is empty

As of commit `b0ad5c5` ("Initial commit", 2026-07-30) this repository contains
exactly two files:

```
.
├── LICENSE      # GNU GPL v3.0, unmodified FSF text
└── README.md    # one line: "# MovieCalendar"
```

There is **no source code, no build system, no dependency manifest, no tests,
no CI configuration, and no application of any kind** — no `package.json`,
`pyproject.toml`, `go.mod`, `Cargo.toml`, `Makefile`, `Dockerfile`, or
`.github/` directory. `main` has a single commit and is the only branch on the
remote.

This file therefore documents the repository's *actual* state plus the
conventions already in force. It deliberately does **not** describe a directory
layout, tech stack, or build commands, because none exist yet. Do not treat any
statement here as evidence that a framework or toolchain has been chosen.

**If you are reading this and the repository now contains code, this file is
stale.** Verify against the working tree (`git ls-files`, `ls`) before relying
on anything below, and update this file as part of your change.

## What the project is

Unknown beyond the name. "MovieCalendar" suggests something that tracks films
against dates — release calendars, watch schedules, showtimes, a personal
viewing log — but the repository contains no statement of intent, no design
notes, and no issues or pull requests that would narrow it down. The README has
no description.

Do not assume a purpose, audience, or platform. If a task depends on which of
these the project is, ask rather than guessing; picking wrong here costs far
more than a clarifying question.

## Licensing: GPL-3.0 (this constrains real decisions)

The repository is licensed under the **GNU General Public License v3.0**. This
is a strong copyleft license, and it is the one hard technical constraint that
already applies to code that has not been written yet:

- **Dependencies must be GPL-3.0-compatible.** Permissive licenses (MIT, BSD,
  Apache-2.0, ISC) are fine. GPL-2.0-only, and proprietary or
  source-available licenses (SSPL, BUSL, Elastic License, "commons clause"
  variants) are **not**. Check the license of any dependency before adding it,
  and flag anything ambiguous to the maintainer instead of deciding unilaterally.
- **Derived work stays GPL-3.0.** Do not relicense, add a second license, or
  change `LICENSE` without an explicit request from the repository owner.
- **Keep `LICENSE` byte-identical** to the FSF text. It is boilerplate, not
  project content — never reformat, lint, or "tidy" it.
- Adding SPDX headers (`// SPDX-License-Identifier: GPL-3.0-or-later`) to new
  source files is reasonable and conventional for a GPL project, but confirm the
  preferred form (`-only` vs `-or-later`) with the maintainer before applying it
  repo-wide.

## Git workflow

- **Default branch:** `main`. It is unprotected on GitHub, but treat it as
  protected anyway: do not commit to it directly.
- **Work on a feature branch** and push there. Sessions driven by Claude Code on
  the web are assigned a specific branch (e.g. `claude/<topic>-<suffix>`); use
  the branch you were given and never push to a different one without explicit
  permission.
- **Push with** `git push -u origin <branch-name>`. On network failure, retry
  with exponential backoff (2s, 4s, 8s, 16s) rather than switching approach.
- **Do not open a pull request** unless it was explicitly asked for.
- **Never rewrite published history** — no rebase, amend, or force-push on a
  branch someone else may have checked out.
- **Commit style:** the single existing commit ("Initial commit") establishes no
  convention. Use short imperative subject lines ("Add showtime parser", not
  "Added..." or "Adding..."). If a commit convention is adopted later
  (Conventional Commits or otherwise), record it here.

## When the first real code lands

The first substantive change sets conventions for everything after it, so it
deserves more care than a normal change — and more consultation. Before
scaffolding, get the maintainer's decision on:

1. **Language and runtime**, with the version pinned in the repo
   (`.nvmrc`, `.python-version`, `go.mod`, `rust-toolchain.toml`, etc.).
2. **Package manager**, with its lockfile committed.
3. **Application shape** — CLI, web service, web app, mobile, library.
4. **External data sources.** A movie calendar almost certainly needs film
   metadata (TMDB, OMDb, JustWatch, a showtimes provider). Each carries its own
   API terms, rate limits, and attribution requirements, and API keys must go
   through environment variables or a secrets manager — **never** committed,
   never hardcoded, never pasted into a fixture or test.
5. **Test framework and lint/format tooling**, wired up in the same change that
   introduces the code they check, not deferred.

Alongside that first change, add the things whose absence is currently a real
gap: a `.gitignore` matched to the chosen stack, a README that actually explains
the project, and CI that runs the test and lint commands.

Then **rewrite this file**: replace the "repository is empty" framing with the
real structure, the exact commands to install, run, test, and lint, and the
conventions the code actually follows. A CLAUDE.md that describes a layout the
code no longer has is worse than none at all.

## Working conventions

- **Verify, don't assume.** This repository has almost no context to infer from,
  which makes confident guessing especially costly. Read the working tree before
  describing it.
- **Match surrounding code** once code exists — its naming, structure, comment
  density, and idiom — in preference to the conventions you would choose fresh.
- **Keep secrets out of the repository.** No API keys, tokens, or credentials in
  source, config, tests, or commit messages.
- **Report honestly.** If tests fail, say so and include the output; if a step
  was skipped, say which and why.
