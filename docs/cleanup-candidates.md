# Cleanup candidates (dead-code audit, 2026-12-23)

**Status: recommendation only. Nothing has been deleted.** Consider these items when you next work on
this project. Re-check each item before acting on it: the evidence below was gathered on commit
`9483335` on 2026-12-23 and may have drifted.

- **Proven**: no imports, dynamic references, scripts, CI or scheduled jobs, or callers in Edu's other repos
  and skills were found.
- **Unproven**: it looks dead, but something is still missing (usually a deployed route, a manual use, or Edu's
  confirmation). Close that gap first.
- **Retired AI models**: these need an upgrade, not a deletion.

## How to remove an item without losing history

1. **Tag before deleting.** On the last commit that still has the files, run
   `git tag -a archive/<yyyy-mm>-<topic> -m "<what, why, audit date>"` and then `git push origin --tags`.
   A tag keeps the files reachable even if branches change later.
2. **One small PR per item.** Run the tests before and after. In the PR description, and in `docs/ARCHIVE.md`
   (create it if it doesn't exist), record the tag, the paths and the restore command:
   `git checkout archive/<tag> -- <path>`.
3. **Large binaries and data** that someone may still want: attach them to a GitHub Release on that tag
   (or move them to Drive) instead of keeping them in the tree. Deleting files from the tree does not make
   the clone smaller. Only a history rewrite does that, and it is not recommended.
4. **Docs that carry useful history**: move them to `docs/archive/` with a one-line "superseded by …"
   header instead of deleting them.
5. When an item is done or rejected, update this file and add a `PROGRESS.md` entry.

The cross-repo summary of all 51 repos is in Edu's Notion task "Dead-code cleanup across all repos".

## Findings

- Tests: `npm run build` (the gate in `scripts/check.sh`) passes on main. A rebuild leaves `git status` clean.
- Deploy: Vercel (root `middleware.js` uses `@vercel/functions` Routing Middleware, `.vercel` is gitignored, and the site is `brazil-open-data-index.vercel.app`).
- Note: knip's `middleware.js` and `@vercel/functions` hits are **false positives**. Vercel picks up a root `middleware.js` by convention, and that file imports `@vercel/functions`.

### Proven
| # | candidate (paths) | category | lines removed | risk | proof |
|---|---|---|---|---|---|
| 1 | `src/sources.json` (4467 lines, 170 KB) + `public/data/sources.csv` (145 lines) | committed generated output | **4612** | low-med (anything that reads these files must run `build:data` first; `dev`, `build` and check.sh already do) | `scripts/build-data.mjs:7,151,153` writes both files. `package.json` `build` = `build:data && vite build` and `dev` = `build:data && vite`. AGENTS.md:69 says "Never edit `src/sources.json` or `public/data/sources.csv` by hand". After `npm run build`, `git status --short` is empty, so the committed files equal the build output. `check-links.mjs` says "run build:data first". Fix: `git rm --cached` + .gitignore. Don't hand-edit. |
| 2 | `@vitejs/plugin-react` in `package.json:15` | unused dependency | 1 (+596 lockfile lines; 2006→1410 with `npm uninstall --package-lock-only`) | low | There is no `vite.config.*` (zsh: no matches), and `git grep "plugin-react"` matches only package.json. Vite's built-in esbuild already handles JSX. |

### Unproven
nothing significant.
