# Work Log

A dated record of what I work on, written by the
[`skill-log-work`](https://github.com/raphael-x-ev/ai-skills) OpenCode skill.

This repo is **private by default**. Entries become public only when their
frontmatter has `public: true`. The portfolio blog renders only public entries.

## Layout

```text
work-log/
├── README.md
├── index.md              # table of contents (newest first)
└── YYYY-MM-DD.md         # one file per day
```

Each day file starts with frontmatter and a `# Work log — YYYY-MM-DD` heading,
then timestamped `## HH:MM — <title>` entries (newest on top).

## Entry frontmatter

```yaml
---
date: 2026-12-12
title: Wiring up the projects page
tags: [nextjs, portfolio]
public: false
---
```

| Field    | Meaning                                                            |
| -------- | ------------------------------------------------------------------ |
| `date`   | ISO date of the day file (`YYYY-MM-DD`).                           |
| `title`  | Headline for the day; shown as the blog post title when published. |
| `tags`   | Topic tags for filtering.                                          |
| `public` | `false` = private note, `true` = publish to the portfolio blog.    |

## Publishing to the portfolio

The portfolio syncs this repo at build time (static export), copying files with
`public: true` into `content/blog/`. To publish an entry, change `public: false`
to `public: true` and commit.

## Rules

- Never log secrets, tokens, private client names, or unfixed security issues.
- One file per day; append new entries, never overwrite earlier ones.
- Review an entry before flipping `public` to `true`.
