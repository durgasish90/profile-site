# Durgasish Dalai — profile site

Static site (no build step). Deploy target: Cloudflare Pages.

## Deploy (Git-connected, recommended)
1. Push this folder to a personal GitHub repo.
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
3. Framework preset: None. Build command: (empty). Output directory: `/`.
4. Add a custom domain under the project's Custom domains tab.

## Deploy (CLI, direct upload)
    npx wrangler login
    npx wrangler pages deploy . --project-name durgasish-profile

## After you have a domain
Make `og:image` / `twitter:image` in index.html absolute, e.g.
`https://yourdomain.com/assets/og.jpg`, so link previews work everywhere.
