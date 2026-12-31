# The title gives a post its address

Hugo makes the last part of a post's address from its title. We give the file that same name, with `.md` on the end. The build checks the three against one another. Changing the day a note is to appear changes neither the file's name nor its address.

This replaces [ADR 0002](0002-pin-post-addresses.md). Only the founding story moved when we took the slugs out. It still answers to `/news/club-formally-established/` through an alias. A retitle without a rename fails the build. Do both and there's nothing in the new files to tell us we owe somebody an alias.

Governance keeps its addresses by filename. Editing the title of the bylaws alone can't move a page the minutes cite, though the build will still ask us to settle the difference.

## Considered Options

- **Keep the explicit slug.** A title could change freely, but you had to read the file to know where it would appear.
- **Keep the date on the filename.** Handy for sorting, but a file could carry the day we wrote the recap long after we'd dated the story to the day we played.
