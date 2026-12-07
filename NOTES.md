# ecoevorxiv_metacheck: notes for continuing the work

These are the working notes for the people who maintain this project. The description for readers is in `README.md`.

This repository is a copy of [psyarxiv_metacheck](https://github.com/Lakens/psyarxiv_metacheck), made on 6 December 2026 (Daniel), without its reports and data. Its `NOTES.md` describes the pages, the scripts, the SURF server and the decisions; everything there holds here too, except what is listed below.

## How this copy differs from psyarxiv_metacheck

- Source: EcoEvoRxiv is not on the OSF; it runs on Janeway (the platform of the California Digital Library). `scripts/update.py` lists its preprints with its OAI-PMH list (`https://ecoevorxiv.org/api/oai/`, `oai_records()`), and reads each preprint's details from its page (`https://ecoevorxiv.org/repository/view/<number>/`, `page_details()`): the title, authors and DOI from the `citation_` tags Google Scholar reads, the current version from the text the page shows, and the files. The publication time (UTC) and the DOI come from its JSON API (`https://ecoevorxiv.org/api/preprints/<number>/`, `extra_details()`), because the OAI list's times are not reliable (see Listing) and the page has no DOI tag; that API's list cannot be sorted or filtered, so it is read only per preprint.
- The file: the PDF the page's `citation_pdf_url` names, else the first of the page's other main files (not the supplementary ones) that is a PDF or Word (.docx) file. A file is read only when its type (Content-Type) is PDF, Word or unspecified and it is at most 50 MB, so an archive of data and code is not downloaded; a Word file must contain `word/document.xml`. On SportRxiv some preprints have only a Word file (`1206`, 3 December 2026).
- Names: a preprint is named by its EcoEvoRxiv number and version, for example `16480_v1`; its report is at `<site>/16480_v1/`.
- Versions: New versions of a preprint are not found: the OAI list's datestamp is the first publication, and the JSON API's list cannot be sorted or filtered. A preprint is checked in the version that is newest when it is checked.
- Listing: `newest` in `data/state.json` is the moment of the last listing (UTC, this computer's clock), and `listed` the records that listing saw (number: datestamp). The OAI list is asked from the day before the last listing, so a pause in the runs loses nothing; a record is looked at when it was not in the last listing (EcoEvoRxiv's datestamps moved by 5 and 8 hours between requests on 6 December 2026, time zones, so a record is recognised by its number alone).
- New preprints and 100 older ones: `BACKFILL_LIMIT = 100` (Daniel, 6 December 2026; it was 0 at first). When no new preprint is waiting, `list_older_day()` asks the OAI list for one day at a time (`from` 00:00:00Z `until` 23:59:59Z of that day; EcoEvoRxiv reads a bare `until` day as its first moment), going back from the first run's day, until 100 have been sent to the server (`backfill_sent` in `data/state.json`; a preprint skipped for its file does not count). At most one older preprint an hour (`OLDER_GAP_MINUTES = 60`, Daniel, 6 December 2026; the time of the last one is `older_sent_at` in `data/state.json`): with five sites sending them about 30 an hour, the SURF server's OSF key reached the OSF's limit (10,000 requests a day per account). New preprints and checks again do not wait. A preprint with a report on any version, or already waiting, is left out. The datestamp is the first publication, but its time moves between requests (see Listing), so a preprint near midnight can be missed. The first run notes the records of the last two days and checks none of them. This repository started with `data/state.json` written by hand, so its first report is on `16491_v1` (the test of 6 December 2026).
- The landing page's number of preprints is the size of the OAI list (`completeListSize`), each preprint once.
- No posts on Mastodon or Bluesky: `mastodon_posts.py` is left out, and `watch.py` does not look for posts.
- `watch.py` reports "No new report" after 72 hours, not 24: EcoEvoRxiv has days without a new preprint.
- Left out: the browser extension (`extension/`) and `scripts/extract_files.py` (participants from the data files, run by hand on Daniel's computer). The participants section of the page of totals stays empty.
- pCloud: off until the GitHub secrets `PCLOUD_TOKEN` and `PCLOUD_HOST` are set in this repository (see psyarxiv_metacheck's notes); the files then go to `/metacheck_downloads/ecoevorxiv/`.
- The site: https://lakens.github.io/ecoevorxiv_metacheck/ (GitHub Pages, source "GitHub Actions").

## Sharing the SURF server

This site sends its jobs to the same SURF server as psyarxiv_metacheck, medrxiv_metacheck and the other copies. Each site runs on its own and has at most one job on the server; a site sends a job only while fewer than `SERVER_PLACES` (3) jobs run and none waits, so one of the server's 4 places stays free for other people. The sites take turns without a fixed order. When `SERVER_PLACES`, `REST_SECONDS` or `POLL_SECONDS` change in one site, change them in all.

## Keys

API keys are in `OneDrive\Documents\.Renviron`. Do not put keys in this repository.

The OSF key: each check carries the sites' own OSF key (`key_osf`, from the GitHub secret `OSF_PAT`, an OSF account of its own; Daniel, 7 December 2026), so the checks' OSF requests count against that account and not against the SURF server's key, which stays for the website's visitors. The server's key had reached the OSF's limit (10,000 requests a day per account) on 6 and 7 December.
