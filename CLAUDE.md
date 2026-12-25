# CLAUDE.md

The whole app is `index.html`: no build step, no dependencies. UI text, code comments and identifiers are in Dutch.

## Preview URL

After pushing a branch, report its Vercel preview URL in the final reply. Build it from the branch name, with every `/` replaced by `-`:

    https://italia-git-<branch-name-with-slashes-replaced-by-dashes>-sajdak.vercel.app

Example: branch `claude/busy-franklin-dixorb` becomes `https://italia-git-claude-busy-franklin-dixorb-sajdak.vercel.app`.

The session cannot reach vercel.app, so do not try to open the URL; just report it. To check that Vercel deployed the commit, run `gh api 'repos/kristofsajdak/italia/deployments?ref=<branch>'`. An empty list means there is no preview: say so instead of reporting the URL as live.

## Merging

Merge only when asked. Several sessions may work on `index.html` at once, so fetch `origin/main` first. Then merge the current branch into `main` (fast-forward if possible), push `main`, and report the production URL:

    https://kristofsajdak.github.io/italia/

If a step is refused, report the exact error and stop.
