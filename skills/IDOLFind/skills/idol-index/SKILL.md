---
name: idol-index
description: Get a dataset (IDOL IDX file) into an IDOL Content index well. Profile its fields, choose and configure field types (parametric, numeric, date, index), clean awkward values such as partial dates, create the database, load/reindex/sync, and verify with queries and parametric values. Use when asked to index data, add or change fields, fix how fields are stored, reindex, or check what's in Content. Needs a running Content (idol-component-setup). Config edits on the host; profiling, loading and queries as the idol-access skill says.
---

# Indexing data into Content

## Rules (read first)

1. **Load the idol-access skill before the first request.** It says how to make the requests written here as `aci_read` (queries, status), `aci_write` (index commands such as DREADD and DRESYNC, which go to Content's index port), `aci_admin`, `profile_idx` and `aci_help`, and where Content is. If a request is refused (e.g. indexing isn't allowed), ask the user.
2. **Name the database yourself**: `DatabaseMatch` on queries, `DREDbName` on index commands.
3. **Back up `content.cfg` before editing it**, and restart Content after editing (stop it, wait for that PID to exit, start: step 5).
4. **Field-type changes only apply to documents indexed afterwards.** After changing field processing, wipe and reload (step 5).
5. **Keep the original data file.** Write cleaned data to a new file, in your working folder rather than next to the original.

## Quick reference

Parameters are written as a JSON object of strings (don't URL-encode them); idol-access turns them into a request.
```
profile_idx  {"idxFile": "/abs/path/data.idx"}                                    # fields, coverage, type guesses (offline)
aci_write    DREADD {"Filename": "/abs/path/data.idx", "DREDbName": "Products"}   # -> INDEXID=1 (Content reads the path)
aci_read     IndexerGetStatus {"index": "1"}                                      # job progress
aci_write    DRESYNC                                                              # make indexed documents searchable now
aci_read     GetStatus                                                            # exact document counts per database
aci_read     Query {"text": "tent", "databasematch": "Products", "print": "fields", "printfields": "DRETITLE,PRICE_GBP", "maxresults": "5"}
aci_read     GetQueryTagValues {"text": "*", "fieldname": "CATEGORY", "documentcount": "true", "sort": "documentcount", "maxvalues": "10"}
aci_read     GetTagNames {"fieldtype": "Parametric"}                              # which fields got which type (one type per call)
aci_help     {"topic": "fieldtext"}                                               # also query, text, getquerytagvalues
```

## Workflow

### 1. Profile the data

An IDX file is plain text, one document per block:
```
#DREREFERENCE <unique id>
#DRETITLE <title>
#DREFIELD name="value"          (repeatable; a repeated field is multi-valued)
#DREDBNAME <database>           (optional; otherwise give DREDbName when loading)
#DRECONTENT
<body text>
#DREENDDOC
```

**Start with `profile_idx`** on the file's absolute path. It returns one row per field: the share of documents that have it, values per document, distinct values, average length, a type guess, examples, and hints (candidate filters, long searchable text, `|`-separated lists, day/month order of dates, impossible dates such as `00/00/yyyy`).

Then look closer where the profile raises a question (grep, awk, a short script, whatever is at hand):

| Question | How |
|---|---|
| Is it a date? Any **partial dates** (`2021-06`, `2019`, `00/00/2001`)? | turn digits into `9` and count the shapes (e.g. `sed -E 's/[0-9]/9/g' \| sort \| uniq -c`) |
| Numbers with units or symbols (`£129.00`, `1.2 kg`)? URLs? Inconsistent case (`Navy`, `navy`)? | look at the top values, and at distinct values case-insensitively |

Then pick a type for each field:

| What you see | Field type |
|---|---|
| Few distinct, short values (category, brand, colour, country) | **parametric** (filters / facets) |
| A full date | **date** (becomes the document date, `AUTN_DATE`) |
| A price, a weight, a count, a year | **numeric** (ranges, numeric sorting); a rating or year users pick from a list: parametric with numeric values, or both (see "Field-type rules") |
| Long text (> ~200 characters) | **index** (full-text searchable) |
| Values almost all distinct (titles, ids) | not parametric; index or leave it stored |
| URLs (images, links) | leave it stored, not indexed |
| Many distinct short values (tags, people's names) | parametric still works, but it's a noisy filter; order it last in Find |

### 2. Clean the data, if needed

Write a derived IDX. Common fixes (examples from a product catalogue):
- **Partial dates** must become full dates: `2021-06` → `2021-06-01`, `2019` → `2019-01-01`, `00/00/2001` → `01/01/2001`. Otherwise Content can't parse them and stores the date as 1970 (epoch 0), which breaks date filters, date sorting and trending. A document with **no** usable date gets the time it was indexed, so it sorts as brand new.
- **Dates outside the data's real range** (in the future, or implausibly old) top or tail a date sort. They may be errors, or real (e.g. an announced release date). **Don't change them on your own**: list them (with the document titles) and ask the user whether to keep them, fix them (e.g. from another field), or clamp them. Keep them as they are until the user decides.
- **Numbers with symbols or units** need a clean numeric copy: `price="£129.00"` → add `price_gbp="129.00"` (keep the original for display). Content can't treat `£129.00` as a number.
- **Inconsistent case** in filter values splits one value into several filter entries (`Navy`, `navy`, `NAVY`): normalise it (e.g. Title Case).
- **Add derived fields** for what users will filter or sort on, e.g. `launch_year` from the launch date.
- **Image URLs** (if the UI should show images, via Find's built-in `thumbnailUrl` field): check that a sample of the URLs, one of each file type, returns HTTP 200 before indexing. These are outside IDOL, so any HTTP client you're allowed to use will do; if none is, ask the user to check a few. If you derive smaller thumbnail URLs, follow the image host's documented URL scheme and test those too.

A short script in whatever language is at hand is fine; check its counts (documents in = documents out; how many values it changed). Run `profile_idx` on the cleaned file to confirm.

### 3. Configure Content (`content.cfg`)

**Databases.** The stock config ships `News` and `Archive`. Replace them with yours unless they're used; empty databases clutter Find:
```
[Databases]
NumDBs=1

[Database0]
Name=Products
```
(`aci_write DRECREATEDBASE {"DREDbName": "Products"}` adds a database without a restart, but the stock ones stay; editing the config is cleaner for a new install.)

**Content remembers its databases in the index** (`index/nodetable`), not only in the config. Once it has started with `News` and `Archive` (the first start of a new install does this), taking them out of the config isn't enough: on the next start it adds them back as `DatabaseReadOnly=TRUE` sections (`logs/index.log`: "Adding missing databases to config file as Read-Only."). To remove them, do both **in the same stop**, before loading data: remove them from `[Databases]` (including any read-only sections it added), **then** delete `index/` (step 5). Afterwards `logs/index.log` must say "Creating empty database..." and nothing about missing databases, and `GetStatus` lists only your databases.

**Field types.** `[FieldProcessing]` lists numbered property sections. Add your fields (as `*/NAME`, upper-case) to the stock ones' comma-separated `PropertyFieldCSVs`:

| Kind | Stock section |
|---|---|
| parametric | `[SetParametricFields]` |
| numeric | `[SetNumericFields]` |
| numeric date (epoch seconds) | `[SetNumericDateFields]` |
| date (the document date) | `[SetDateFields]` |
| full-text index | `[SetIndexFields]` (`[SetIndexAndWeightHigher]` for heavier weighting, e.g. titles) |
| title / reference / print / highlight | `[SetTitleFields]`, `[SetReferenceFields]`, `[SetPrintFields]`, `[SetHighlightFields]` |

**Server settings:**
- `[Server] CaseSensitiveParametricValues=TRUE`. Without it, parametric values are stored and shown UPPERCASED.
- Check `DateFormatCSVs` covers your date format. `DD/MM/YYYY`, `YYYY-MM-DD` and others are included by default.

Restart Content (step 5, without deleting the index), then check `aci_read GetStatus` lists your database.

### 4. Load

1. `aci_write DREADD {"Filename": "/abs/path/data.idx", "DREDbName": "Products"}`. Content reads the path itself, so the file must be on the Content host and readable by it. It returns `INDEXID=n` at once and indexes in the background (3,000 small documents take a few seconds; 22,000 documents / 200 MB took 25–75 s). For a small amount of data you can send the IDX text itself: `aci_write DREADDDATA` with `data`.
2. Poll `aci_read IndexerGetStatus {"index": "n"}` (the job is in the reply's `item` list) until its `percentage_processed` is 100 and `documents_processed` is the number of documents. With delayed sync its `description` then reads `Pending commit` (not `Finished`) until the DRESYNC below.
3. `aci_write DRESYNC`. With the shipped `DelayedSync=TRUE` / `MaxSyncDelay=120`, documents aren't searchable for up to 2 minutes otherwise. Until then `GetStatus` counts them under `documents` while `committed_documents` stays lower.

Re-loading the same file replaces documents (`KillDuplicates=*/DREREFERENCE`), but the replaced copies linger as deleted sections for a while and can inflate parametric counts. After changing the data or field types, **wipe and reload** (step 5) rather than loading on top.

### 5. Restart, or wipe and reload (after field-type changes)

1. Note the PID listening on Content's ACI port (`ss -ltnpH 'sport = :ACIPORT'`) and its exact command line (`/proc/PID/cmdline`). Don't look processes up with `ps | grep`: other Content instances (an Agentstore, containers) run the same `content.exe`, with different options. Content's ports are in its `content.cfg` (`[Server] Port`, `IndexPort`, `[Service] ServicePort`).
2. Stop Content: `aci_admin Stop` (on Content's service port), if idol-access allows it, otherwise `kill -TERM PID` (what the shipped `stop-content.sh` does). Then wait until **that PID** has exited (`kill -0 PID` fails). Never delete the index of a running Content.
3. To wipe: first check that `content.cfg` `[Databases]` lists only the databases you want (Content builds the new index from it, step 3), then delete the `index/` folder in the Content folder (the `[Paths]` entries all point inside it by default). Leave `license/` and `uid/` alone.
4. Start Content again from its folder with the same command line as before, wait for `Startup Successful.` in `logs/application.log` (and its ACI port listening), then load again (step 4).

### 6. Verify

- `aci_read GetStatus`: the database's document count (exact) equals the number of documents (`profile_idx`, or `#DREENDDOC` lines).
- `aci_read GetTagNames {"fieldtype": "Parametric"}` (then `Numeric`, `NumericDate`, `Index`): each field got the type you meant.
- `aci_read GetQueryTagValues` for each filter field: sensible values, correct case.
- A query with a FieldText and a sort, e.g. `aci_read Query {"text": "*", "fieldtext": "NRANGE{0,50}:PRICE_GBP", "sort": "PRICE_GBP:numberincreasing", "print": "fields", "printfields": "DRETITLE,PRICE_GBP"}`.

## Field-type rules

- **One property per field.** Listing a field in two `[FieldProcessing]` sections does *not* combine them. Before adding a field, check it isn't already in another property section. For a field that must be both (e.g. a rating users pick from a list *and* sort by), add a combined property:
  ```
  [FieldProcessing]
  29=SetNumericParametricFields      // next free number
  [SetNumericParametricFields]
  Property=NumericParametricFields
  PropertyFieldCSVs=*/RATING,*/LAUNCH_YEAR
  [NumericParametricFields]
  NumericType=TRUE
  ParametricType=TRUE
  ```
  (and remove the field from the single-type sections). `GetTagNames {"fieldtype": "Parametric"}` then lists it, and numeric sorting and `NRANGE` work on it. Parametric fields with numeric values support `NRANGE{a,b}:FIELD` and min/max/average through `ParametricNumericMapping=TRUE`, so often parametric alone is enough.
- **Find shows numeric fields as filters.** Find offers every Parametric/Numeric/NumericDate field (including `AUTN_DATE`) as a sidebar filter. Hide internal ones with Find's `parametricNeverShow` (find-fields-and-filters skill).

## ACI notes

- **`GetQueryTagValues` needs a `text`.** Use `"text": "*"`.
- **`totalresults` is an estimate** (it can be off by a fraction of a percent). `GetStatus` database counts are exact.
- **`getfieldinfo` is not available in 26.4.** Use `GetTagNames {"fieldtype": "…"}`, one type per call. Names come back as `DOCUMENT/FIELD`. An unknown type name returns *every* field.
- **Sort syntax:** `FIELD:numberdecreasing`, `FIELD:alphabetical`, `relevance`, `date`. Combine several with `+`.
- **Ask for the fields you need** (`print: fields`) and page with `start`/`maxresults` rather than `print: all` on many documents. idol-access ("Replies") says how long replies are handled.
- `aci_help` (idol-access) covers Query, Text, FieldText and GetQueryTagValues syntax; an IDOL error names the page that may explain it.
