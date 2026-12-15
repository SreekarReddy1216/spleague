# SheraaAss Premier League (SPL) — Database-Free Static Deployment

An independent, production-ready static SPA build of the **SheraaAss Premier League (SPL)** tournament platform featuring verified Season 1 records with **zero backend servers, databases, API calls, or environment variables**.

## Verified Snapshot Data Included (`src/data/`)

- `src/data/staticLeagueSnapshot.json` — Read-only archive containing officially closed Season 1 (`COMPLETED`, `Team Ace` Champions 4–1 vs Runner-Up `INTREPID ESPORTS` in Best of 7; Season 1 MVP `Sreekar` [75 elims, 15.0 avg, 3 Match MVPs]; ₹52 Cr Ace / ₹93 Cr INTREPID / ₹145 Cr combined spend / ₹55 Cr remaining purse; M1 `Sreekar`, M2 `Harsh`, M3 `Sreekar`, M4 `Sreekar`, M5 `Sai` [Damage N/A], M6–M7 `NOT_PLAYED`; Original-Base-Anchored `2^((Score - Median)/100)` player market valuations), released `FREE_AGENT` players, `HISTORICAL` captaincy archives, and `UPCOMING` Season 2 (`tour_spl_s2`, pending captains, empty rosters, `auc_spl_s2` opening lots).
- `src/data/staticLiveSession.json` — Completed Season 1 auction draft state (`8/8 SOLD`, ₹145 Cr total expenditure) powering `#rosters`, `#results`, and `#analytics` (`Auction Finance`).

Persistent write actions (live captain bidding, wheel spins, match saving, resets) intentionally display an **Unavailable in Static Demo** notice and never fabricate saved data.

## Local Verification

```bash
npm install
npm run lint
npm test
npm run build
npm run preview
```

## Vercel Static Deployment

- **Framework Preset:** Vite
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- **Environment Variables:** None required
