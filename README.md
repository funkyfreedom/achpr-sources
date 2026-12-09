# ACHPR sources

The source texts behind [African Standards](https://github.com/funkyfreedom/africanstandards): the full text of every document published by the African Commission on Human and Peoples' Rights on achpr.au.int and in the ACHPR Digital Library, as collected on 26 and 27 November 2026.

This repository is a safeguard. With it, the site can be rebuilt and corrected without scraping the Commission's sites again.

## What is here

- `texts/`: one plain-text file per document (4,194), in a folder per document type and named by year and title, for example `texts/soft-law/2014-guidelines-on-the-conditions-of-arrest-police-custody-and-pre-trial-detention-in-africa.txt`. Each file starts with a short header (title, type, dates, states, sessions, links, text status), followed by the text of the web page and the full text of its PDF.
- `index.csv`: one row per document, with the file path, title, type, the date on the source site, the best-evidence year and why, states, sessions, page and PDF links, Digital Library id, text status, page count and whether text recognition was used.
- `corrections.json`: every hand-made correction, with its evidence: two session dates, two venue tags, the adoption years of the 33 standards, the 37 documents whose year differs from the date on achpr.au.int, and the 61 records that carried the address of a namesake page (`page_address_recheck`, 9 December 2026).
- `sessions.csv`: the Commission's sessions with dates and host state.
- `activity_report_inventory.csv`: what the activity reports say should exist, checked against what is online.
- `digital_library_records.json`: the 1,132 records of the ACHPR Digital Library as fetched.
- `web/`: for the 2,163 documents the Commission published as text on a web page and not as a file, the body of that page as fetched again on 9 December 2026, one small HTML file per record number, with its paragraphs, lists and tables. Each was checked word for word against the live page and against the November text. (The November copies in `texts/` lost their paragraph breaks, and 112 long pages were cut at 15,000 characters; `web/` holds them whole.)
- `web_pages.csv`: one row per page fetched: record, address, words, language, the result of the checks and whether a View online page is published from it.
- `word/` and `word_files.csv`: 10 documents the Commission published as Word files, converted on 9 December 2026 to small HTML files with their paragraphs, lists and tables, wording unchanged.
- `pdf/` and `pdf_structure.csv`: 674 PDFs read again on 10 December 2026 with their layout (lines, type size, bold), one small HTML file per record with headings, paragraphs and the PDF page each block starts on. `pdf_structure.csv` says for every PDF-read record whether this reading is used and how closely it agrees with `texts/`.
- `pdf_extraction_log.csv`: for each PDF read, its page count, pages read and whether text recognition was used.

## What is not here

- **The PDF files themselves.** These are text extractions. The original PDFs remain on achpr.au.int and in the ACHPR Digital Library, linked from each file and from `index.csv`.
- **Other language versions.** For each document the English PDF was read where one exists; otherwise the version available (French, Portuguese or Arabic).
- **About 27 attachments that are not PDFs** (Word files and links to other sites), and one scanned PDF with no readable text (the second concluding observations on The Gambia).

## Text status

`full`: the PDF was read to its last page. (On 30 November 2026 the 180 decisions on communications marked `partial` were read again: all were already complete and are now marked `full`. The decision on 588/15 was added; see `text_status_recheck` in `corrections.json`.) `partial`: only part could be read. `missing` or `none`: there is no PDF, or it could not be read; the file then holds only the web page text. Scanned PDFs went through text recognition and may contain occasional misread words or figures.

## Rights

The documents are the African Commission's. This repository keeps their text for preservation and to support the index; it adds no rights over them. The index, the corrections and the other files made for this project are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Made by Daniel D'Esposito, November 2026, in support of the African Commission, and offered to the ACHPR along with African Standards. Corrections and questions: https://africanstandards.org/contact/

## Licence and sister repositories

Our tables, checks, corrections and scripts are dedicated to the public domain (CC0, see LICENSE). The documents themselves remain the African Commission's.

Sister projects, also public record:
- [africanstandards](https://github.com/funkyfreedom/africanstandards): the site built from these sources, africanstandards.org
- [interamerican-sources](https://github.com/funkyfreedom/interamerican-sources): the Inter-American sources and the Africamericas site, africamericas.org
- [unsc](https://github.com/funkyfreedom/unsc) and [unsc-sources](https://github.com/funkyfreedom/unsc-sources): Security Council Record, securitycouncilrecord.org
