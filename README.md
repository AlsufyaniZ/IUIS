# IUIS – IEI Finder

`index.html` is the whole site: a searchable copy of the IUIS 2024 classification of inborn errors of immunity (Poli et al., J Hum Immun 2025).

## Checking the data before each upload

Run:

```
python3 tools/check_genes.py
```

It compares every row embedded in `index.html` with `tools/iuis2024_source_rows.tsv` (all 603 gene rows of Tables I–X, extracted from the published article) and lists any gene that is missing, misspelled or has a different inheritance. It exits with an error if anything is missing, so do not upload until it prints `OK`.

## Gene symbols

Each entry keeps the gene name exactly as printed in the report (`g`) and also stores the current HGNC symbol (`y`) plus older names (`al`). Search matches all of them, so both `TMEM173` and `STING1`, or `TAZ` and `TAFAZZIN`, find the same entry.

New rows added after the first release are appended to the end of the data with an `at` field (the row they follow), so saved entries and gene panels in users' browsers keep pointing at the right rows.

## OMIM numbers

Every entry now shows two numbers where they exist:

* **Gene MIM** – the OMIM gene entry, taken from HGNC (October 2026 release) for the entry's HGNC symbol.
* **Disease MIM** – the OMIM disease entry given in the report (either the IUIS January 2025 version or the published article), checked against OMIM's disease list. Six numbers that pointed to the wrong gene or disease (C1S ×2, STN1, CTC1, PSMB9 ×2) were corrected and the correction is noted on the entry.

When the report gives no disease number, the entry lists the OMIM disorders linked to that gene instead of guessing one. `tools/omim_numbers.tsv` lists every row with both numbers for review.

## Search synonyms, lab ranking and the step-by-step guide

Three lists near the top of the script in `index.html` hold content written for this site, not taken from the report:

* **`SYN`** – common clinical names the report does not use (Bruton, Job syndrome, Omenn, CGD, LAD, HAE …). Each group has a label shown under the results, the phrases a user may type, and its targets: current HGNC symbols, or `@table/group` (0-based) for a whole group. A search for any phrase also lists those entries. When nothing matches, the search corrects a misspelt word (one letter off for short words, two for longer ones) and says so.
* **`NEWFEAT`** – extra clinical features for the lab pattern finder (Neisseria, warts/HPV, BCG, abscesses, partial albinism, thrombocytopenia …), each found by a pattern in the entry's own wording. A feature the report does not mention is not counted.
* **`GUIDE`** – the questions of the step-by-step guide. Each answer leads to another question or to a filter over the tables (`ts` table/group, `g` symbols, `nm` text in the name, `ft` features; `also` adds further entries). It is a simple orientation along Tables I–X and does not reproduce the IUIS phenotypic decision trees (Bousfiha et al., J Hum Immun 2025, licensed CC BY-ND).

The lab pattern finder now ranks entries by how many picks they match (a level the report states differently counts against an entry); **Only full matches** keeps the earlier strict filter.
