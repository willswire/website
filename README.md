# Will's Wire

My [personal website](https://willswire.com) is:

- written in Markdown
- designed by [Coastal Leaf](https://coastalleaf.co)
- built with [Hugo](https://gohugo.io)
- deployed on [Cloudflare Workers](https://workers.cloudflare.com)

## Writing

Run `hugo server` to preview the site.

- **New post:** create `content/writing/<slug>/index.md`, with its pictures beside it. It is served at `/<slug>/`, and the writing list and feed pick it up.
- **New book:** add an entry to `content/reading/index.md` and its cover to `content/reading/covers/`.

[DESIGN.md](DESIGN.md) explains why the site looks the way it does. Read it before changing the layout or styles.

## Publishing

Cloudflare Workers Builds publishes every push to `main`. `wrangler.jsonc` holds the build command, so the dashboard needs only the deploy command (`npx wrangler deploy`) and a pinned `HUGO_VERSION`.

Every pull request gets a preview, and Cloudflare comments with its address.
