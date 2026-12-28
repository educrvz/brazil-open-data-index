# Progress — Brazil Open Data Index

| ID | Item | Stage | Updated | Link | Context | Next action | Completion criteria | Waiting on | Review date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bodi-1 | Create the GoatCounter site `brazil-open-data-index` (counts are rejected until it exists) | fixed | 2026-11-29 | https://brazil-open-data-index.goatcounter.com |  |  |  |  |  |
| bodi-2 | Connect the project registry and catalog to Notion | fixed | 2026-11-30 | [Workflow receipt](https://github.com/educrvz/brazil-open-data-index/actions/runs/46314900870) | Both named repositories show the secret was set on November 17. The November 29 workflow updated this catalog’s Notion project. | The Notion connection was verified. | Secret exists in both repositories and a completed run identifies the updated project page. |  |  |
| bodi-3 | Recheck ANTT, GeoSGB and MDS VIS DATA | fixed | 2026-11-30 | [GeoSGB](https://geosgb.sgb.gov.br/) · [MDS notice](https://www.gov.br/mds/pt-br/avisos) · [ANTT context](https://www.gov.br/antt/pt-br/assuntos/passageiros/monitriip) | ANTT returned its dataset catalog on retry. GeoSGB returned its data services. MDS redirected to its maintenance notice. | The three sources were checked and the results recorded. | All three endpoints checked for usable content. The MDS data service retains its previous verification date and has a review item. |  |  |
| bodi-4 | Separate the primary and secondary catalog links | fixed | 2026-11-30 | [Catalog](data/sources.csv) · [Portuguese text](data/sources-pt.csv) | The nine combined entries comprised five secondary portals and four API documentation notes. Existing endpoints, qualifiers and API templates were preserved. | The nine entries were cleaned up and the five additional card links were verified. | All 144 primary cells contain one clean URL. Five formerly hidden links are accessible in both languages. The other four Docs fields contain only their documentation URL. | | |
| bodi-5 | Check the catalog links each quarter | in progress | 2026-11-30 | [Link checker](scripts/check-links.mjs) | The November check is recorded below. The next quarterly check is scheduled for the end of February. | Run the quarterly link check and review the failures. | Record the link count and each unresolved group, manually check uncertain outcomes, then set the next review date. |  | 2027-02-28 |
| bodi-6 | Confirm GoatCounter account email; see latest log for handoff and criteria | captured | 2026-11-29 | https://brazil-open-data-index.goatcounter.com/ |  |  |  |  |  |
| bodi-7 | Check whether the unavailable catalog sources have recovered | in progress | 2026-11-30 | [MDS tool](https://aplicacoes.cidadania.gov.br/vis/data3/data-explorer.php) | MDS returns a temporary maintenance notice. The November review logged 25 transport or HTTP failures. ANAC DataSearch worked on direct verification. See the provider list below. | Check the affected portals and record which data services are available again. | Verify relevant data content at each source or record the remaining access limitation and a new check date. | Public data providers | 2026-12-07 |

Dated log of every change, newest first. Each entry says what changed, why, which checks
ran, whether it was deployed, and what is still open. Format: see `AGENTS.md`.

## 2026-12-28 — Make official gazettes discoverable in both languages (Codex GPT-6.3 Astra)

Added 20 state-level portals including the Federal District, the federal DOU and the municipal Querido Diário index. Used public portal checks and bilingual descriptions. Checked source and translated CSVs through the generator. The pre-deploy check passed. Headless Chromium rendered 166 cards including 22 gazette cards in both languages. The link checker returned 168 of 188 OK. Of the 20 warnings, 18 concern existing sources. Minas Gerais loaded in Chromium despite a certificate-chain warning in Node. Querido Diário documentation responded separately, but its API availability varies. No public rollout in this step. Review the source selection and the two warnings in the PR. Notion tracked with the catalog maintenance log.

## 2026-12-23 — Dead-code audit: cleanup candidates recorded, nothing deleted (Claude Opus 5.5, T3 Code)

- Added `docs/cleanup-candidates.md` with the proven and unproven deletion candidates for this repo from a
  read-only audit of all 51 repos, plus the archive-first steps (tag, small PR, `docs/ARCHIVE.md`).
- Why: Edu chose not to delete anything yet. He wants the list to hand when he next works here.
- Checks: documentation only. No code changed.
- Next: when working in an area that the file lists, re-verify the item, then follow its archive steps.

## 2026-11-30 — Restore secondary links and verify the catalog (Codex)

Checked 165 distinct Source and Docs links. The checker counted 140 HTTP successes and 25 exceptions (nine HTTP 403, five HTTP 429, eleven connection, certificate or client errors). Three links changed host. ANTT timed out on the first request and then displayed its actual dataset catalog. GeoSGB displayed data services. The MDS VIS DATA link returned HTTP 200 at the ministry's temporary maintenance notice. Retained its previous data verification date.

- HTTP 403: SICONFI documentation, Ceará transparency, Painel de Preços, SIDRA, IBGE aggregate documentation, IBGE services, IBGE Cidades, IBGE geoscience downloads and ANTAQ's yearbook.
- HTTP 429: Mapa de Empresas, DREI directory, ANAC source and both ANATEL links.
- Connection/certificate/client errors: transparency portals for Amapá, Rio Grande do Sul, Tocantins, Belém and Teresina; Fundação João Pinheiro; JUCAP; CAPES catalog; ANAC DataSearch; and the Bahia and Rio Grande do Sul open data portals. ANAC DataSearch loaded separately with cookies. Recheck the exceptions and the MDS notice December 7. The next quarterly review is February 28.
- Cleaned up all nine source rows identified by mixed URLs, separators or an API pattern. STF, EPE/ONS, ANAC, INPI and CNPq now expose a secondary link through the existing Docs slot. The four other rows were IPEAdata, BCB SGS, CNJ DataJud and ANATEL. The endpoint template and access notes remain in the CSV. Every primary URL and access type is unchanged. Portuguese access descriptions accompany the seven changed descriptions.
- Verified the existing Notion connection in both repositories via GitHub secret metadata. [November 29's run](https://github.com/educrvz/brazil-open-data-index/actions/runs/46314900870) explicitly recorded a successful project-row update.

Checks: project build passed. Headless local page displayed 144 cards and all five secondary links in both languages. Release: local only. Notion: maintenance log updated.

## 2026-11-29 — GoatCounter site active and live counts verified (Edu + Codex)

Completed bodi-1: the owner created site `brazil-open-data-index` under a separate
general-purpose account. The production tag already matched; no application code changed.
Verified in the built-in browser on https://brazil-open-data-index.vercel.app/:
`count.js` loaded with HTTP 200 and the live `/count` request returned HTTP 200.
The dashboard https://brazil-open-data-index.goatcounter.com/ then showed five recorded
entries: `/`, `language/en`, `source/portal-brasileiro-de-dados-abertos-dados-gov-br`,
`docs/portal-brasileiro-de-dados-abertos-dados-gov-br`, and `download/sources-csv`.
These are verification traffic, not evidence of five real visitors.
Checks: `./scripts/check.sh` PASS (144 sources, production build; npm audit: 0 vulnerabilities);
`git diff --check` PASS. bodi-1 Stage = fixed; Updated = 2026-11-29.
Updated CONTEXT, RUNBOOK and ADR 0003 with account separation and verification steps;
no email address, password, API key or login token is stored in the public repo.
Deployed: analytics live through the existing production tag; this commit only updates docs.
Rollback: standard git revert for docs; do not remove the live analytics site.
Open: bodi-6 tracks the remaining account-email confirmation banner. Waiting on: project
owner to click the signup verification email. Review date: 2026-11-30.
Next action: confirm the email, then check that the banner disappears from the dashboard.
Completion criteria for bodi-6: dashboard no longer requests email verification.
Counts already work while that follow-up is pending. Notion: done (maintenance log).

## 2026-11-29 — Separate general-purpose GoatCounter account selected (Edu + Codex)

The owner chose a new general-purpose GoatCounter account using a normal or bot email;
the project-specific analytics account will stay separate. This supersedes the account
sign-in approach in the preceding entry. The built-in browser is prepared at
https://www.goatcounter.com/signup with first-site code `brazil-open-data-index` and
domain `brazil-open-data-index.vercel.app`; nothing has been submitted or created.
Waiting on: owner email selection and manual signup (password, human verification and submission).
Review date: 2026-11-29. Next action: finish signup, then verify live page views and existing
click events in https://brazil-open-data-index.goatcounter.com/.
Completion criteria: separate account owns the required site, live counts are visible,
and project checks pass. bodi-1 stays in progress.
Checks: signup fields inspected; documentation-only update passes `git diff --check`.
The earlier session's `./scripts/check.sh` passed; no application code changed since.
Deployed: no app change; analytics activation pending. Rollback: standard git revert.
Open: email selection, signup, live-count verification. Notion: done (maintenance log).

## 2026-11-29 — GoatCounter setup awaiting account sign-in (Edu + Codex)

bodi-1 is in progress. The built-in browser confirmed that
https://brazil-open-data-index.goatcounter.com/ returns HTTP 400: no site at this domain.
The existing production tag already targets the correct `/count` endpoint; no app code change is needed.
The existing account sign-in is https://soroja.goatcounter.com/user/new.
Waiting on: project owner sign-in in the built-in browser. Review date: 2026-11-29.
Next action: after sign-in, add site code `brazil-open-data-index` for
https://brazil-open-data-index.vercel.app under the existing account, then verify a live
page view and existing click events are accepted and visible in the dashboard.
Completion criteria: site exists under the owner's account, live counts work, and project checks pass.
Corrected the stale `.project-home.json` repo owner to `educrvz`, matching origin, GitHub and ADR 0002.
Checks: `./scripts/check.sh` PASS (144 sources, production build; npm audit: 0 vulnerabilities).
Deployed: no app change; analytics activation remains pending. Rollback: standard git revert for documentation.
Open: account sign-in, site creation and live-count verification. Notion: done (maintenance log).

## 2026-11-28 — Items table for Supervisor (Claude Sonnet, Supervisor U12)
The table at the top lists open items by stage (captured, in progress, fixed, deployed, tested, dropped).
Supervisor reads it for the morning brief; update a row's Stage and Updated date when an item moves.
Drafted from the latest Open lines, Edu to trim.

## 2026-11-19 — Fix high Dependabot alerts (Edu + Claude Code)

Bumped `vite` to ^7.3.7 and refreshed the lockfile so `source-map-js`, `browserslist`,
`nanoid` and `postcss` resolve to patched versions; added an npm `overrides` entry for
`zod` (^4.6.6), which arrives transitively via `@vercel/functions` → `@vercel/oidc`.
Why: 8 high alerts open since 16/11. Checks: `npm run build` PASS; `npm ls` shows patched
versions. Deployed: on merge (Vercel). Open: 5 medium + 1 low alerts not addressed here.

## 2026-11-15 — GoatCounter analytics; NOTION_TOKEN documented (Edu + Claude Code)

Added GoatCounter (cookieless, aggregate) to `index.html` with site code
`brazil-open-data-index`, plus click events from `src/main.jsx`: `source/<slug>` and
`docs/<slug>` (card links and card click), `download/sources-csv`, `language/en|pt`.
Bilingual footer note says visits are counted anonymously, without cookies.
Docs: GoatCounter in CONTEXT integrations and RUNBOOK monitoring; `NOTION_TOKEN` in the
RUNBOOK secrets table (GitHub Actions secret for `notion-signal`).
Checks: `./scripts/check.sh` passes; local preview in headless Chromium: count.js loads,
`goatcounter.count` receives language, source and CSV events, no page errors (GoatCounter
itself ignores localhost/headless, so real counts start on the live site).
Deployed: yes, push to main → Vercel (this commit).
Open (Edu): create the GoatCounter site `brazil-open-data-index` (counts are rejected until
it exists); create the Notion integration "project-kit sync", connect it to the Projects
database, and set `NOTION_TOKEN` here (and in dccrvz/project-kit) so Notion gets Last push /
deploy automatically. Notion: done (maintenance log + Work Log task).

## 2026-11-15 — Link and card audit fixes (Edu + Claude Code)

Audit of all 144 cards and 167 links on the live site (headless browser + HTTP checks).
Fixed in `data/sources.csv`: dead links for Tocantins (domain gone → transparencia.to.gov.br),
INCRA Acervo Fundiário (→ SIGEF), ONR (→ ridigital.org.br), SINESP (dados.mj.gov.br gone →
MJSP statistics page + dados.gov.br dataset), CONAB (/info-agro 404 → gov.br/conab), BCB SGS
(Fonte 502 → bcb.gov.br/estatisticas/sgs; Docs was an API template with `{codigo}` → BCB open
data page, template kept as text), INDE (→ inde.gov.br), Painel PNAB (404 → program page);
redirects stored at their final address (CAR, CEPEA, PNCP, Recife, JUCESP). Replaced the
unsourced "DATASUS - FTP S3 Mirror (community)" card (empty link, unverifiable claims) with
the real community tools microdatasus / PySUS. Alagoas really has an API → badge now "Open API".
MDS VIS DATA is offline for maintenance (official notice): link kept, limitation noted.
38 cards whose English text was in Portuguese now have English text; new
`data/sources-pt.csv` gives hand-written Portuguese for 60 cards (fixes half-translated PT
cards like SICONFI and Dados RS). Added the missing "Pago/Paid" pill to the legend.
`build-data.mjs` now fails on a source without a URL or an orphan Portuguese row.
Added `npm run check:links` (`scripts/check-links.mjs`). `Last Verified` = 2026-11-15 for
the 141 rows checked; ANTT, GeoSGB and MDS VIS DATA keep their old date (unreachable today).
Checks: `./scripts/check.sh` passes; local preview re-checked in headless Chromium: 144 cards
in EN and PT, no empty links, no English left in PT text, category counts match, no mobile overflow.
Deployed: yes, push to main → Vercel (this commit). Rollback: standard (RUNBOOK).
Open: re-check ANTT/GeoSGB/MDS; 9 CSV rows keep several URLs or notes in one cell (cards use the
first URL); IBGE/ANTAQ/Painel de Preços answer 403 to scripts (bot protection, fine in a browser).
Notion: done (Projects row + Claude Work Log task).

## 2026-11-15 — Adopted into the project-kit standard (project-kit adopt-project)

Canonical folder: `~/Documents/03 Software & AI/Claude/Code/brazil-open-data-index` → repo https://github.com/educrvz/brazil-open-data-index.
Other copies found (not the live home, marked with STALE_COPY.md):
- `~/Documents/Codex/2026-08-12/ad/work/brazil-open-data-index`: 100% identical, 0 files only there, 0 changed and newer there
- `~/Documents/Codex/2026-07-01/this-is/outputs/brazil-open-data-index`: 87% identical, 0 files only there, 0 changed and newer there
Added: .env.example, .github/workflows/check.yml, .github/workflows/notion-signal.yml, AGENTS.md, CLAUDE.md, GEMINI.md, PROGRESS.md, docs/CONTEXT.md, docs/ISSUE_TEMPLATE.md, docs/RUNBOOK.md, docs/decisions/0001-one-project-home.md, docs/decisions/README.md, docs/decisions/_TEMPLATE.md, scripts/check.sh.
Merged: .gitignore (+23 rules).
Docs filled the same day (CONTEXT, RUNBOOK, project rules in AGENTS.md, ADR 0002: repo stays public under educrvz). Notion: done (Projects row created, linked both ways).

