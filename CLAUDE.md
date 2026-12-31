# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hugo-built static site for the Common & Recent Bogeymens Golf Club (C&RBGC), served as Cloudflare Worker static assets at crbgc.org.

This repo is not the authoritative copy of the governance documents — they render here, but adoption history lives in the meeting minutes. Amending bylaws or standing rules means editing the document, bumping `last_amended` in its frontmatter, and recording the vote in the minutes.

`WALKTHROUGH.md` (linear code tour) and `THEORY.md` (domain model and load-bearing abstractions) are **generated** by the `code-walkthrough` and `code-theory` skills, not maintained by hand. They are tracked, and they are allowed to drift: do not edit them to track a code change, do not correct stale line numbers or transcribed output, and do not treat their drift as a finding. When they are wrong enough to matter, regenerate them — patching them between generations is wasted churn.

## The notes

The club's informal writing — essays, history surveys, course architecture — lives in `content/notes/`, which is **written by the notes vault's `publish.py`, never by hand**. A vault note with `site: crbgc` at `status: publish` becomes a note here through a pull request that `publish.py sync` opens and `task check` gates like any other, and `sync` reconciles the whole folder (keeping `_index.md`), so a hand edit is lost at the next publish. The sibling repo `../crbgc-notes/` ([philoserf/crbgc-notes](https://github.com/philoserf/crbgc-notes)) is not authoritative either. Flowershow, the service that used to publish them, is decommissioned; no link to `crbgc-philoserf.flowershow.me` survives anywhere in this repo, and this sentence is the last mention of it. Do not add one.

Notes follow the same URL discipline as every other section — the URL is the title as Hugo normalizes it, the filename is that same string, and `validate-content.html` fails the build when they disagree. A vault note's filename is its title, so `publish.py` writes the file this discipline expects. They are prose rather than record, so the governance rules about amendment and minutes do not apply to them.

Notes are dated in the vault, one a Friday and no earlier than any note they cite; the build still fails a dated post without a `date:`. The dating history, both orderings, and the one known exception are in the vault note "How crbgc notes are dated".

Deliberately left behind, and not to be imported without a fresh decision:

- **The 2023 Rules of Golf** — 62,000 words of verbatim current R&A/USGA licensed text. This is a copyright question, not a curation one.
- **The 1960 Rules** — also verbatim, and its status is genuinely unclear rather than clearly fine.
- **Nine index notes** — Obsidian maps of content that were pure wikilink lists. Sentences that pointed at them were rewritten to point at real pages; do not reintroduce references to a "Rules of Golf Editions" or "Course Architecture" hub, because neither exists.
- **Five of six `Drafts/`**.

One open editorial question, recorded so it is not mistaken for an oversight: `content/news/from-a-standing-game-to-a-standing-club.md` says "The Club keeps two homes online, and the line between them is deliberate," and both of its bullets now point at crbgc.org. That was true the day it was published and it is the Club's record of its own founding, so the prose has been left alone and only the link updated. Whether a dated post should be amended when the world it describes changes is a call for the Club, not a defect to fix in passing.

## Conventions

Read [docs/adr/](docs/adr/) before proposing an architectural change. Follow the existing records for new decisions, using the next four-digit number and a lowercase, hyphenated name. Link a replacement and its predecessor both ways.

- Run `task format` before committing.
- `bun fmt` formats everything except what `bunfig.toml` excludes: `layouts/`, because Hugo templates are hand-formatted (its HTML formatter would mangle them), `assets/`, because Biome owns the CSS, and `content/notes/`, because the vault's `publish.py` overwrites it. Formatter exclusions go in `bunfig.toml`'s `ignorePatterns`; `bun fmt` also skips whatever `.gitignore` ignores.
- Do not add a `fmt` script to `package.json`: `bun fmt` would run it instead of formatting.
- **A content filename is its title, normalized by Hugo's `urlize`** — lowercased, punctuation dropped, spaces to hyphens. Nothing else goes in it: no Jekyll-style `YYYY-MM-DD-` prefix, and no date at all, because a year that matters is already in the title.
- **The title is the URL, in the dated sections.** There is no `slug:` anywhere in this repo — `[permalinks]` uses `:slug`, whose fallback is the normalized title, so title, filename and URL are one string. `validate-content.html` fails the build when a filename and its URL segment disagree, which is what catches a retitle that was not accompanied by a rename. **`governance` is exempt on purpose**: it is not in `[permalinks]`, so its URLs derive from the filename and are immune to a retitle — the right property for the documents everything else cites. Those are checked in the other direction, normalized title against filename, so a retitle there still has to be accompanied by a rename.
- **Retitling a published post moves its URL**, and nothing can detect that after the fact. When you must, rename the file to match and add the old path under `aliases:` — `content/news/from-a-standing-game-to-a-standing-club.md` is the worked example. Hugo drops `&` from a URL rather than spelling it "and", so write "and" in the title if you want it in the URL.
- Scaffold new posts with the project skills `/new-notice`, `/new-minutes`, `/new-news` (user-invoked) rather than hand-writing frontmatter.
- Every date field is a bare `YYYY-MM-DD` — no time, no offset. `hugo.toml` sets `timeZone = "America/New_York"`, so Hugo reads them as Eastern midnight; do not reintroduce a timestamp to order posts within a day.
- Anything that _lists_ notices goes through `layouts/partials/notices-by-status.html`, which returns the section split into `current` and `expired`. Never query the notices section directly for a listing — a naive "most recent N" silently shows expired notices, which is how issues #36 and #38 arose. The site feed is the documented exception: it is an archive rather than a listing, so `home.rss.xml` queries the section directly and keeps expired notices. See the Feeds note in README.
- No taxonomies. `notice_type` and `meeting_type` are frontmatter fields, queried directly in templates.
- **No `tags:` and no `lastmod:` in any content file.** `disableKinds` removes taxonomy and term pages, so 300 tag entries across the notes rendered nowhere and appeared in no feed — they were Obsidian metadata, like the wikilinks and the `created:` field. Editing a note in Obsidian will offer to put tags back; decline. `lastmod:` had one consumer, the feed's `lastBuildDate`, and that is gone too — see the header comment in `layouts/home.rss.xml` for what it would take to restore a real one.
- `<abbr>` HTML tags in content (e.g., C&RBGC tooltips) are intentional.
- Frontmatter conventions for each content type are documented in the project README.
- Keep the copyright year range in `layouts/_default/baseof.html` current.
- The homepage intentionally has no `h1` — a design choice, reaffirmed 2026-05-26. Do not flag it as an accessibility or SEO issue or try to restore one.
- Workers Builds, Cloudflare's git integration, is the verifier and the publisher. Every push to `main` runs `bunx wrangler deploy`, and every other branch runs `bunx wrangler versions upload`, which builds and validates it but gives no preview URL. Both run `wrangler.jsonc`'s `build.command` first — the one definition of the gate, which `task check` runs locally through `wrangler deploy --dry-run`: the format and CSS checks, the validate pass over drafts and future-dated posts, then the clean production build. A branch whose preview build fails would fail on `main` too. A daily cron trigger runs `worker.js`, the Worker's only code, which POSTs the Worker's deploy hook (the secret `DEPLOY_HOOK`), so a future-dated post appears on its date unless someone publishes sooner (`task deploy`, or any merge). The build image's Hugo is set by the `HUGO_VERSION` build variable in the dashboard.
