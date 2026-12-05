# documentyour.life

My blog, built with [Eleventy](https://www.11ty.dev/) (started from [eleventy-base-blog](https://github.com/11ty/eleventy-base-blog)) and hosted on Cloudflare Pages.

## Working on it

```sh
npm install     # first time only
npm start       # local preview at http://localhost:8080
npm run build   # build the site into _site/
```

- Posts: `content/blog/YYYY-MM-DD-slug.md`, with `title`, `date` and `tags` in the front matter.
- Images and other static files: `public/` (copied to the site root).
- Site name, URL and author: `_data/metadata.js`.
- Redirects from the old Hugo URLs: `public/_redirects`.

## Deploying

Pushing to `main` deploys automatically via Cloudflare Pages (build command `npm run build`, output directory `_site`).
