# Deploying Italia

Italia is one static file, `index.html`: no build, no server, no env vars.

| What | Trigger | Where |
|---|---|---|
| Production | push to `main` | GitHub Pages: **https://kristofsajdak.github.io/italia/** |
| Preview | push to any other branch | Vercel: `https://italia-git-<branch, / becomes ->-sajdak.vercel.app` |

Production stays on GitHub Pages because that address is in the links people have already shared, and
saved favourites live in the browser per address. It is hardcoded in `index.html` as `ADRES` and `og:url`.
Two consequences:

- Share buttons on a preview link to production, not to the preview.
- Favourites saved on a preview do not show up in production, and vice versa.

Vercel also deploys `main` to its own production URL. Don't share that one.

## Connecting Vercel (once)

1. Open https://vercel.com/new in the `sajdak` team and import `kristofsajdak/italia`.
   If it is not listed, give the Vercel GitHub App access to the repo first.
2. Keep the project name `italia` (the preview URLs depend on it), framework preset **Other**,
   no build command, no environment variables. Deploy.
3. Push to a branch and open its preview URL. If Vercel asks for a login and others need to see previews,
   change it under the project's Settings → Deployment Protection.
