# Have Hugo check the content it builds

Hugo runs one check over the site as it builds it. That gives us the addresses and heading anchors Hugo actually made. Change a heading in the bylaws and the build can name the file that still cites the old heading.

We started with slugs and meeting dates. The slug rule has since changed twice, from requiring one to checking the filename against the address and then the title too. The place to make the check has held up. It reaches a new section even if nobody remembers to add its name to a list.

A link from one page to another has to use the current address. An alias works for a reader with an old bookmark, but it isn't a page in Hugo's list. The same check would turn away a link written that way to a file in `static/`.

## Considered Options

- **Check when we start a post.** The writing tools could give a meeting notice a sensible expiry and still let an edit in review take it down the morning of the meeting.
- **Check only citations with a heading.** That left 142 of the 151 links we counted unchecked, even for the existence of the page.
