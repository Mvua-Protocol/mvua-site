# Changelog

All notable changes to the Mvua Protocol site are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Deployment page lists the `oracle-adapter` redeployed with the rent fix, in use
  since 2027-01-01. The storage rent page now describes the fix as live, and says
  what is still to do before mainnet: renewals are by hand, with no alerts yet.
- Rebuilt the site as a Next.js 15 App Router application. The previous version
  was a build-free static site; the marketing pages and the docs are now React
  and MDX and the project runs with `npm run dev` on port 3000.
- Documentation is now authored in MDX under `content/docs/`, rendered through a
  catch-all route with a sidebar and an on-page table of contents.
- Design system ported from the shared stylesheet into CSS variables and
  Tailwind tokens, preserving the Mvua palette and the signature footer.

### Added

- Storage rent page (`/docs/reference/storage-rent`): how rent works on Stellar, how
  a testnet price jump blocked the rain reports on 2026-12-22 and how it was
  resolved, what the completed 30 day live run shows and does not show, and the
  design changes planned before mainnet. Adds the matching article in `press/`.
- Home page with hero, problem framing, how parametric insurance works, the five
  contract architecture overview, a trust section and a project status strip.
- Architecture and index science page: contract responsibilities, purchase and
  payout flows, trust model, oracle median and challenge window, the rainfall
  shortfall and consecutive dry day index definitions, the severity curve with a
  worked example and the golden test vectors.
- Roadmap and status page: public safe phase framing, current development
  status and the mainnet behind audit posture.
- Documentation section: how Mvua works, the protocol reference and the FAQ.
- Shared layout components: navbar, theme toggle and the signature footer with
  the neumorphic card and the giant masked wordmark.
- Site constants for branding, navigation and repository links.
- Testnet deployment reference page (`/docs/reference/deployment`): the live
  Stellar testnet contract addresses and the finalize, payout and claim
  transactions of the first settled season, linked to Stellar Expert. The home
  page status strip and the roadmap milestone now report the settled season and
  link to it.
- The deployment page lists the redeployed `oracle-adapter` (2026-11-09, the
  replay fix) and notes that the first season ran on the previous oracle.
- Methodology section in the docs (`/docs/methodology/...`): the index
  methodology (data, calibration rule, results for all four regions, validation,
  the indices frozen on testnet, pricing and solvency), choosing pilot regions
  (the second dataset checks against CHIRPS) and fees (publisher costs, earnings
  and the proposed rates). The FAQ moves to the end of the sidebar, and the
  protocol reference and the FAQ link to the methodology.
- Choosing pilot regions now covers 36 sites in 12 countries: Choma (Zambia) and
  Masvingo (Zimbabwe) confirmed, four borderline sites, and why no West African
  site passes on ERA5.
- The index methodology and fees pages add Choma (Zambia) and Masvingo
  (Zimbabwe): their data, calibrated thresholds, trigger years against known
  droughts, pricing, ruin probabilities and publisher earnings.
- Choma and Masvingo are frozen on testnet (indices 3 and 4); the index
  methodology and pilot regions pages list all four frozen regions.
- The testnet deployment page lists the risk-pool, policy and payout-vault
  redeployed on 2026-11-23, keeps the first season's contracts as its proof, and
  adds the proving season on the new contracts with its transactions.
- Security reference page (`/docs/reference/security`): how to report a
  vulnerability, advisory GHSA-j7mx-4cjh-7988 (what was wrong, why the damage
  was limited, the fix and its on chain proof, credit to the reporter), the
  hardening from the pre-redeploy audit, and what comes before mainnet.
- Press folder: the article "Insurance That Pays When the Rain Doesn't" and its
  cover (`press/`, outside the build), with the cover image also served at
  `/press/mvua-protocol-cover.png`.

### Changed

- Site brought up to date with Phase 2. The protocol reference describes the
  oracle as it now works (each publisher's latest reading, accepted once, one
  value per publisher in the median) instead of the replaced observation ring,
  and its parameters table lists the publisher limit per region in place of
  the ring size. The protocol reference, the architecture page and the FAQ say
  that a first calibration from 34 years of rainfall in four candidate regions
  has been run. The FAQ reports the settled testnet season, and the roadmap's
  Phase 2 card lists what is done and what comes next.

### Removed

- The previous static HTML pages and asset bundle (`index.html`,
  `architecture.html`, `roadmap.html`, `docs/`, `assets/`).
