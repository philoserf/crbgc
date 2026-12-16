---
title: "Colophon"
description: "How the Club's site is designed, set, written, and built."
---

## Design

The page is cream, the text dark olive, and the links a dusty blue: the Forest palette, taken from a photograph of mossy woodland, with a cream page because Forest has no light tone of its own. Headings are set at normal weight, in the manner of letterpress. The Club's seal sits beside its name at the top of every page.

## Typefaces

Headings are set in your device's own serif, and text in its sans-serif; code uses the system monospace. No webfonts are served: what you see is set in fonts already installed on your device.

## Writing

The governing documents, notices, minutes, and news are written in this site's source. The [notes](/notes/) begin in an [Obsidian](https://obsidian.md/) vault, and a script turns a finished note into a page here and opens a pull request; the note goes live when that request merges.

## Tools

The pages are built with [Hugo](https://gohugo.io/), with [Task](https://taskfile.dev/) running the build and checks, [Bun](https://bun.com/)’s formatter tidying the source, and [Biome](https://biomejs.dev/) checking the stylesheet. A [Cloudflare Worker](https://workers.cloudflare.com/) serves the built site and rebuilds it each Friday morning, so a post dated ahead appears by the first Friday on or after its date. The source is on [GitHub](https://github.com/philoserf/crbgc).

## License

The Club's writing is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), and the source code under the MIT License.
