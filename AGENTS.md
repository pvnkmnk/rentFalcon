# AGENTS.md — rentFalcon

🦅 *get the swoop on landlords* — multi-source rental listing
aggregator for York Region, Ontario (Newmarket + ~25 km: Aurora,
Richmond Hill, Bradford, Markham, Vaughan, etc.). Public repo, MIT
(verify licence/source support before promoting as current fact).

## Direction (owner-set, 2026-12-22)

- Major keep. Dormant now, owner intends to return to it; treat
  changes as building on a real product, not a throwaway scraper.
- Framing is sociological, not just convenience: rental search as a
  window on wealth stratification and landlord power in York
  Region. Features that surface price distribution, landlord/
  property-manager concentration, or listing churn fit the vision;
  growth-hack features do not.
- Free, no ads, no subscriptions. Non-technical users are a real
  audience (EASY_SETUP.bat, desktop shortcut, README_FOR_USERS.md);
  do not break the double-click Windows path.

## Stack and layout

- Flask app; sources are Kijiji and Rentals.ca scrapers with
  deduplication. Python baseline needs reconciliation: docs claim
  Python 3.8+ / Flask 3.0+, but 3.8 is end-of-life (2024-10-07) and
  current Flask/Werkzeug need 3.9+. Treat 3.8 as a legacy
  compatibility claim only; check CI, EASY_SETUP.bat, and lockfiles
  for the real supported baseline before relying on any version.
- Root is documentation-heavy (DEPLOYMENT_*, SCRAPER_*,
  IMPLEMENTATION_*, NEWMARKET_* guides). Much of it is historical
  build log; check dates before trusting a guide over the code.
- `.env.example` declares commands and the one generatable secret.
  Containerized deploys require an explicit SECRET_KEY (landed
  2026-09-09, #83); never reintroduce a default/fallback key.
- Any performance figure (e.g. listings-per-seconds) is an
  unverified historical claim until re-benchmarked repeatably and
  A-z approves it as a target.

## Scraper verification bounds

- Live checks are manual/release checks, not repeated CI scraping:
  permitted sources only, few requests, explicit timeouts, stop
  on block/rate-limit. Never bypass authentication, CAPTCHAs,
  blocks, or anti-bot controls.
- Respect source-site terms and rate limits; this is a personal/
  research tool, not a bulk harvester. Cache, back off, identify
  honestly in user-agent where configurable.
- A passing unit test proves nothing about a live source today;
  bounded live verification is required before declaring a
  scraper fixed.

## Data rules

- Minimize listing/contact data in logs and exports: no contact
  details beyond what display needs, no raw corpora in logs.
- Listing data is third-party content: display and link back;
  do not republish or share scraped corpora as a dataset without
  an owner decision.

## Gotchas

- Deduplication quality is the product. A change that returns more
  listings but reintroduces duplicates is a regression.
- Location scope is deliberate (York Region). Expanding geography
  is an owner decision, not a drive-by.
- Dependency bumps arrive via Dependabot pip group; keep Flask/
  werkzeug current, run the app after merging, don't batch-merge
  blind.
- Validation on resume: install from lockfile, run tests/lint,
  run the app, and walk the Windows double-click path
  (EASY_SETUP.bat) — pass = app serves deduped listings and the
  non-technical path still works end to end.

## When work resumes

- First task is a reality check: bounded live run of both
  scrapers, record what still works, then plan. No rewrite first.
