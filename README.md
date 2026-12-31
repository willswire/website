# Will's Wire

My [personal website](https://willswire.com) is:

- written in Markdown
- designed by [Coastal Leaf](https://coastalleaf.co)
- built with [Hugo](https://gohugo.io)
- deployed on [Cloudflare Workers](https://workers.cloudflare.com)

## Writing

Run `hugo server` to preview the site.

- **New post:** create `content/writing/<slug>/index.md`, with its pictures beside it. It is served at `/<slug>/`, and the writing list and feed pick it up.
- **New book:** add an entry to `content/reading/index.md` with its `olid`, the edition ID in its [Open Library](https://openlibrary.org) address (`openlibrary.org/books/OL31958020M`). Cloudflare fetches the cover from there on the live site; local and pull request previews show the plain cover instead. Some covers on Open Library pages come from an archive.org scan instead: for those, also set `scan` to the ID in the book's archive.org address. If there is no cover, the page shows a plain cover with the title and author until someone adds one there, with no change needed here.

## Publishing

Cloudflare Workers Builds publishes every push to `main`. `wrangler.jsonc` holds the build command, so the dashboard needs only the deploy command (`npx wrangler deploy`) and a pinned `HUGO_VERSION`.

Each build is also recorded under the repository's [deployments](https://github.com/willswire/website/deployments), with links to the site and the Cloudflare build, by `.github/workflows/deployments.yaml`.
