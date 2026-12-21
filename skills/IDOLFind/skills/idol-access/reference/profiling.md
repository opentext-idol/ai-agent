# Profiling an IDX file (kd)

`profile_idx {"idxFile": "/abs/path/data.idx"}` is a kd tool (`mcp__kd__profile_idx`). It reads the file on the machine kd runs on, offline: no connection is needed.

It returns one row per field:
- the share of documents that have the field;
- values per document;
- distinct values;
- the average length;
- a type guess;
- examples;
- hints: candidate filters, long searchable text, `|`-separated lists, the day/month order of dates, and impossible dates such as `00/00/yyyy`.

It also gives the document count. Run it again on a cleaned file to confirm the cleaning.
