# documentyour.life

My blog, built with [Eleventy](https://www.11ty.dev/) (started from [eleventy-base-blog](https://github.com/11ty/eleventy-base-blog)) and hosted on Cloudflare Workers (static assets).

## Working on it

```sh
npm install     # first time only
npm start       # local preview at http://localhost:8080
npm run build   # build the site into _site/
```

- Posts: `content/blog/YYYY-MM-DD-slug.md`, with `title`, `date` and `tags` in the front matter.
- Drafts: add `draft: true` to show a post in `npm start` but leave it out of builds.
- Images and other static files: `public/` (copied to the site root).
- Site name, URL and author: `_data/metadata.js`.
- Redirects from the old Hugo URLs: `public/_redirects`.

## Deploying

Pushing to `main` deploys automatically via Cloudflare Workers. Cloudflare runs `npm run build`, then `npx wrangler deploy`, which uploads `_site/` (configured in `wrangler.jsonc`).
