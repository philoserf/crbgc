# Run the deploy's own checks locally

`task check` asks Wrangler to deploy in a dry run. That gives us one place, `build.command`, to say what has to pass before the site can go out. A local check costs two Hugo builds and replaces the local copy of `public/`.

The first build reads drafts and future posts into memory. A citation in next week's note can fail today's build, while there's still somebody looking at the change. The second starts with an empty directory and writes only what's fit to publish. Hugo leaves old files behind if we let it.

## Considered Options

- **Keep separate tasks.** The old check ran the formatter and Biome. A clean check said nothing about whether Hugo could build the site.
- **Build only what's due.** Quicker, but a bad post could pass review and stop an unattended build on the morning it was due.
