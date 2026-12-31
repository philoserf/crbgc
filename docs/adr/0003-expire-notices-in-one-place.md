# Decide once which notices are current

The notices page, the front page and `llms.txt` all ask `notices-by-status.html` for the same two lists. Only the notices page shows the expired ones. The notice itself stays where it was.

The first day a meeting notice should be hidden goes in `expires`, so it has to come after the meeting. We write the day by the Club's clock, Eastern time. Hugo makes the split when it builds, so a notice can still lead the front page between midnight and the next build.

## Considered Options

- **Take the latest three notices.** We did. In a test the first one was already out of date.
- **Leave the split to the notices page.** That page got it right while the front page and the list in `llms.txt` still offered expired notices.
