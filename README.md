# Fragrance Notes Dataset

Sourced note lists for 1,064 fragrances from Fragrance Hunter, snapshot of 1 December 2026.

Fragrance Hunter publishes a free dataset of sourced note lists for 1,064 fragrances. The CSV holds 1,315 product rows, because some fragrances are listed under more than one product id. A canonicalRow column flags one row per fragrance, so you can keep 1,064 rows or all 1,315. Each row carries the URL of the page its notes were taken from, the product's accord families, and a normalized note list. Columns cover the product id, brand, name, fragrance key, canonical-row flag, how many rows share that fragrance, gender labels, the concentration the note list was written for, source name, source URL, source host, source type, the URL cited for the accord families, notes by tier (top, heart, base, and unplaced), the normalized note list and its count, and the accord families and their count.

Of the 1,315 rows, 841 come from the house's own site and 474 come from another page: a retailer's product page, or a page labeled as both. Every row has a source URL and a source name. Notes are taken from those published pages, not tested. A note is the slug the catalog assigns it. Normalized notes are the distinct slugs across the four tiers, sorted A to Z, with one merge: white-musk is counted as musk. The tier columns keep white-musk as published. Accord families are a separate field. They are not computed from the notes. The snapshot date is 1 Dec 2026, the day the catalog API was read. There are 100 brands and 216 distinct normalized notes.

Full method, data dictionary, and limitations: https://fragrancehunter.ai/studies/fragrance-notes-dataset

## Files

- data/fragrance-notes-dataset.csv — 1,315 data rows. The CSV has 1,315 data rows, one per product id. To get one row per fragrance, keep the rows where canonicalRow is yes.
- data/fragrance-notes-dataset.json — 1,315 product rows. The JSON holds the same rows with each note as an object, plus the license, the snapshot date, and the note index.
- data/fragrance-notes-dataset.notes-index.csv — 216 data rows. Note index, one row per note with counts.

## Canonical source

https://fragrancehunter.ai/studies/fragrance-notes-dataset

The site is the canonical copy. This repository mirrors it.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE](LICENSE) and https://creativecommons.org/licenses/by/4.0/.

Credit Fragrance Hunter (fragrancehunter.ai) and link back.

## How to cite

Source: Fragrance Hunter (fragrancehunter.ai), A Free Dataset of Sourced Note Lists for 1,064 Fragrances (Dec 2026), 2026-12-01

For a count from this dataset, cite the page, the denominator, and the date. Quote the snapshot date. Later versions will carry their own date.
