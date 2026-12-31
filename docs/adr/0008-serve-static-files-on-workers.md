# Serve Hugo's files on Cloudflare Workers

Cloudflare serves `public/` as Hugo wrote it, right down to the page for a missing address. The Worker has code because the site has a schedule. Its one job on the clock is to call its own deploy hook. A request that reaches the script goes straight back to the file server.

Workers Builds publishes a push to main and builds the other branches for a check. There's no preview address. The schedule lives here beside the build it calls, but the hook, its secret and the connection to GitHub have to be set up in Cloudflare.

## Considered Options

- **GitHub Pages.** The workflow built pull requests, deployed main and kept the clock too. Moving the files alone would have left all three jobs behind.
- **Have almanac run the deploy.** It did, then called the hook instead. Either way you had to look in another project to find out when this one published.
