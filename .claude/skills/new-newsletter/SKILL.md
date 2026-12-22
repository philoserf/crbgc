---
name: new-newsletter
description: Writes a quarterly issue of The Ground Score in content/newsletter/, with every claim about the Club checked against the record as it stood that quarter. Use when drafting, extending, or correcting a newsletter issue.
argument-hint: <season> <year>
---

# New newsletter issue

An issue reports the quarter just ended and looks ahead to the next. The file, its frontmatter, and its date are in README.md, "A newsletter issue"; follow that.

## 1. Gather the quarter's record

- News, notices, and minutes dated in the quarter.
- What changed on the site: `git log --since=<first day> --until=<last day> -- content`.
- What the governing documents said **on the issue's date**, not what they say today:

  ```sh
  c=$(git rev-list -1 --before=<issue date> main)
  git ls-tree -r --name-only "$c"
  git show "${c}:<file>"
  ```

  Before May 25, 2026 the whole site is `README.md`, bylaws included. Later pages describe the early Club from memory; where one disagrees with the site as it stood, the site as it stood wins.

Done when each document the issue will mention has been read at that commit.

## 2. Write it

Read the latest issue first and keep its shape: a lead, Club business, a feature from the notes, "A rule to carry", and "Ahead: <month> to <month>". An empty section is left out. A quarter with no events says so.

## 3. Trace every claim

List each name, date, number, quotation, and statement about the Club, with the file or commit it comes from. Quotations match their source word for word. Colonel Bogey is the opponent; the score is bogey.

Done when every item on the list has a source. Cut a claim that has none.

## 4. Verify

`task check` passes. Show the user the issue's path and the list from step 3.
