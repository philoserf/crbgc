# Pin each post's address with a slug

Superseded by [ADR 0006](0006-use-the-title-for-the-address.md).

Each dated post carries a `slug` that stays put when the title changes. We filled it in from the addresses Hugo had already made, so the change moved no page. The date at the front of the filename sorts the files in the editor and plays no part in the address.

That leaves a writer three things to name. A title, a filename and a slug can all say different things about the same meeting.

## Considered Options

- **Let Hugo take the slug from the title.** One less field to write, but a better title could break a link from the minutes without a word from Hugo.
