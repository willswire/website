# Will's Wire

My [personal website](https://willswire.com) is:

- written in Markdown
- designed by [Coastal Leaf](https://coastalleaf.co)
- built with [Hugo](https://gohugo.io)
- deployed on [Cloudflare Workers](https://workers.cloudflare.com)

## Writing

Run `hugo server` to preview the site.

- **New post:** create `content/writing/<slug>/index.md`, with its pictures beside it. It is served at `/<slug>/`, and the writing list and feed pick it up. A picture named in `images` tops the post, with an optional `caption`, and is its link preview; without one, the preview shows `static/preview.png`.
- **New book:** add an entry to `content/reading/index.md`. Find the book with the [iTunes Artwork Finder](https://bendodson.com/projects/itunes-artwork-finder/) or on [Apple Books](https://books.apple.com), then set `link` to its Apple Books page and `cover` to its image address, ending in `/400x600bb.jpg`. Cloudflare resizes and caches the cover on the live site; local and pull request previews show the plain cover instead. If only the audiobook is there, use that, and set `background` to a color that matches the edges of its square cover. Leave them all out if neither is on Apple Books: the page then shows a plain cover with the title and author, and no link.

## Publishing

Cloudflare Workers Builds publishes every push to `main`. `wrangler.jsonc` holds the build command, so the dashboard needs only the deploy command (`npx wrangler deploy`) and a pinned `HUGO_VERSION`.

Each build is also recorded under the repository's [deployments](https://github.com/willswire/website/deployments), with links to the site and the Cloudflare build, by `.github/workflows/deployments.yaml`.
