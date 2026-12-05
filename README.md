# Fragrance Notes Dataset

Sourced note lists for 1,064 fragrances from Fragrance Hunter, snapshot of 1 December 2026.

Fragrance Hunter publishes a free dataset of sourced note lists for 1,064 fragrances. The CSV holds 1,315 product rows, because some fragrances are listed under more than one product id. A canonicalRow column flags one row per fragrance, so you can keep 1,064 rows or all 1,315. Each row carries the URL of the page its notes were taken from, the product's accord families, and a normalized note list. Columns cover productId, brand, name, fragranceKey, canonicalRow, rowsForFragrance (how many rows share that fragrance), fragranceGender (the label every row of the fragrance shares: men, women, unisex, or unlabeled, or conflicted when its rows carry different labels), gender (the retail listing label for this product id), noteListConcentration, sourceName, sourceUrl, sourceHost, sourceType, accordsSourceUrl, notes by tier (topNotes, heartNotes, baseNotes, and unplacedNotes), normalizedNotes and noteCount, and accords and accordCount.

Of the 1,315 rows, 841 come from the house's own site and 474 come from another page: a retailer's product page, or a page labeled as both. Every row has a source URL and a source name. Notes are taken from those published pages, not tested. A note is the slug the catalog assigns it. Normalized notes are the distinct slugs across the four tiers, sorted A to Z, with one merge: white-musk is counted as musk. The tier columns keep white-musk as published. Accord families are a separate field. They are not computed from the notes. The snapshot date is 1 Dec 2026, the day the catalog API was read. There are 100 brands and 216 distinct normalized notes.

Full method, data dictionary, and limitations: https://fragrancehunter.ai/studies/fragrance-notes-dataset

## Files

- data/fragrance-notes-dataset.csv: 1,315 data rows. The CSV has 1,315 data rows, one per product id. To get one row per fragrance, keep the rows where canonicalRow is yes.
- data/fragrance-notes-dataset.json: 1,315 product rows. The JSON holds the same rows with each note as an object, plus the license, the snapshot date, and the note index.
- data/fragrance-notes-dataset.notes-index.csv: 216 data rows. Note index, one row per note with counts.

## Limitations

Read these before reusing the data.

1. Rows are product ids, not fragrances. 1,315 rows are 1,064 distinct fragrances. 172 fragrances account for 423 rows. In all 172 the rows carry identical notes, and in 97 of the 172 the rows carry different gender labels. In 13 of the 172 the rows disagree on accord families, and the page uses the canonical row's. Count rows where `canonicalRow` is yes when you need distinct fragrances.
2. The catalog is not the market. It holds what Fragrance Hunter tracks. 1,315 of 7,158 products have a sourced note list, and another 577 products have accord families only. They are not in this file. Al Haramain (72 fragrances), Lattafa (58), Armaf (47), and Mancera (44) have the most fragrances. A count here describes this catalog, not all perfume.
3. Notes are taken from published pages, not tested. The lists are what a brand or retailer page publishes. Marketing note lists are not lab analysis and are not the formula.
4. Note names pass through a vocabulary. The file has 216 distinct notes. Each is a slug from the catalog's note vocabulary, not the wording of the source page, and the file does not hold the page's wording. We cannot confirm from this pull whether a published note outside the vocabulary is dropped. If a house lists a note we have no slug for, it may be missing from the row. Follow `sourceUrl` to see the page's own list.
5. Accord families are not computed from the notes. See the next section.
6. There is no per-row retrieval date. The snapshot date is the day the API was read, not the day each source page was read. Pages change and some links will break. We do not host copies of the source pages.
7. The gender column is the retail listing label. Rows for the same fragrance disagree, as item 1 shows. Do not read it as a fact about the fragrance.
8. The house-official label rests on the source name. We could not check each page by hand.
9. Concentration is mostly absent. 1,012 of the 1,064 fragrances have a note list written for the line and not for one concentration.

### How the accord families are derived

The accord families are a separate field from the notes, and they do not follow from them. On 1 Dec 2026 a fragrance's accord families exactly equal the set of primary families of its notes on 362 of the 1,064 fragrances (34.0%). If the unplaced notes are left out, the match is 290 fragrances (27.3%). Counted on product rows, the same two figures are 441 and 354 of 1,315 rows. On the other fragrances the accord list has families the notes do not have, the notes have families the accord list does not have, or both.

What we could establish from Fragrance Hunter's internal documentation (July and August 2026) and a copy of the backend code dated 27 Nov 2026:

- The 14 families are a fixed vocabulary that Fragrance Hunter defines. They are not taken from Fragrantica or another site.
- A product's accord list is entered when a reviewer reads the cited page and reduces it to the coarse families, leaving out families the page does not back. The list is stored as entered and is not recomputed when the note vocabulary changes.
- A note's primary family is a different label. It comes from the note vocabulary and gives each note one family.
- The internal documentation calls the accord "the site's own editorial derivation" and says the cited page publishes notes, not accords. On 193 rows the page cited for the accords is not the page cited for the notes.

What we could not establish: the seed file and the note vocabulary are not in the copy of the code we checked, so we cannot say for any one row how its accord list was written, or how much of it was entered by hand and how much by keyword matching. Treat the accord families as Fragrance Hunter's coarse labels, not as a statement by the source page.

### What is not in the files

- Prices, merchant names, and purchase links. They come from partner and affiliate feeds, and they change daily.
- Product descriptions and image URLs. They come from retailer feeds and third-party pages.
- Some internal taxonomy fields. They are excluded for licensing reasons.
- Catalog category, seller, and update-time fields. They describe the retail listing, not the notes.
- The 577 products that have accord families but no note list, and the 5,266 products with no scent data at all.

## Canonical source

https://fragrancehunter.ai/studies/fragrance-notes-dataset

The site is the canonical copy. This repository mirrors it.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE](LICENSE) and https://creativecommons.org/licenses/by/4.0/.

Credit Fragrance Hunter (fragrancehunter.ai) and link back.

## How to cite

Source: Fragrance Hunter (fragrancehunter.ai), A Free Dataset of Sourced Note Lists for 1,064 Fragrances (Dec 2026), 2026-12-01

For a count from this dataset, cite the page, the denominator, and the date. Quote the snapshot date. Later versions will carry their own date.
