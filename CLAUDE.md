# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Official source PDFs (plus a few `.xlsx`/`.csv` files) of Mississippi election results, scraped from the [Mississippi Secretary of State](http://www.sos.ms.gov/Elections-Voting/Pages/Election-Results-By-Year.aspx). It exists for OpenElections volunteers doing data entry; the transcribed results live in OpenElections' separate data repositories, not here. Content is almost entirely binary PDFs — there is no build, lint, or test infrastructure.

## Layout

- **Year folders** (`2015/`, `2019/`, `2024/`, `2026/`), each holding per-county result PDFs, with optional election-type subfolders: `2026/Democratic Primary/`, `2026/Republican Primary/`, `2026/general/`, `2024/general/`.
- **Statewide recap reports** sit at the year-folder root (e.g. `2026/Recap report Democratic Primary 2026.pdf`), outside the party subfolders.
- **`Residual Reports/`**: 2015/2016 general-election residual vote reports, one PDF per county.
- **`MS 2016 HD by precinct/`**: 2016 state House District results by precinct, as one `.xlsx` per county (some marked `no splits`).

Naming is **not uniform across years** — `2024/general/Adams.pdf`, `2026/Democratic Primary/Adams County.pdf`, `2019/Alcorn MS 2019 General.pdf`. When adding files, follow the convention already used by files in the same directory rather than imposing one style.

## `download_2026_primary.py`

Stdlib-only scraper that pulls the 2026 March primary PDFs from the SoS site and mirrors the site's URL layout into `2026/`:

```bash
python3 download_2026_primary.py              # download into 2026/
python3 download_2026_primary.py --force      # re-download existing files
python3 download_2026_primary.py -o 2026/protest  # different output dir
```

It is idempotent (skips files already on disk unless `--force`). To download results for a different election year/election, copy the script and change `PAGE_URL` and the `local_path()` path marker (`/2026MarchPrimary/`) to match the new SoS URLs.

SoS server quirks these depend on (do not "fix" them blindly):

- It returns **403 for browser-like User-Agents**; the script identifies as `curl/8.7.1`.
- Links contain literal spaces, so paths are percent-encoded with `safe="/%"` to avoid double-encoding already-encoded segments (`Recap%20report`).
- Downloaded bytes are validated against the `%PDF` magic bytes to catch error pages served at PDF URLs.

## Housekeeping

- `.DS_Store` (macOS Finder artifacts) is covered by `.gitignore`; don't commit them.
- `git add` PDFs intentionally — some commits have deliberately modified/replaced files with corrected versions (e.g. `2026/Republican Primary/Leake County.pdf`).
