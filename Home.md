# ETS2_RadioFix

ETS2_RadioFix provides regularly refreshed `live_streams.sii` and `live_streams.json` files for Euro Truck Simulator 2 and American Truck Simulator.

## Quick links

- Main repository: https://github.com/MichalJes/ETS2_RadioFix
- Installation and scraper usage: https://github.com/MichalJes/ETS2_RadioFix#readme
- Current station status: https://github.com/MichalJes/ETS2_RadioFix/blob/master/STATIONS.md
- Dead-stream validation report: https://github.com/MichalJes/ETS2_RadioFix/blob/master/VALIDATION.md
- Security policy: https://github.com/MichalJes/ETS2_RadioFix/security/policy

## Installing the radio list

1. Open your ETS2 or ATS documents folder:
   - `C:\Users\[USERNAME]\Documents\Euro Truck Simulator 2\`
   - `C:\Users\[USERNAME]\Documents\American Truck Simulator\`
2. Back up the existing `live_streams.sii`.
3. Download the latest `live_streams.sii` from the repository.
4. Replace the file in your game documents folder.

## Generated files

- `live_streams.sii` — file used by ETS2/ATS.
- `live_streams.json` — JSON representation for tooling/downstream consumers.
- `STATIONS.md` — generated per-country/per-region station status.
- `VALIDATION.md` — generated list of streams filtered out as dead during the latest validation run.

## Automation

The repository has a scheduled GitHub Actions workflow that refreshes station data twice per month. When generated files change, it opens an auto-update pull request and auto-merges after checks pass.

A separate CI workflow checks Python compilation, unit tests, scraper smoke output, and consistency between `live_streams.sii` and `live_streams.json`.

## Reporting issues

Use GitHub issues for public station/data problems:

- Dead station reports
- New station suggestions
- Scraper or generated-file bugs

Use GitHub private vulnerability reporting for security issues instead of public issues.
