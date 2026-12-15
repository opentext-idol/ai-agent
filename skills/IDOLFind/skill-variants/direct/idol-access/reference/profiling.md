# Profiling an IDX file (direct)

The skills' `profile_idx` is a short script here. Save this as `profile_idx.py` in your working folder and run `python3 profile_idx.py /abs/path/data.idx` (about 2 s for 200 MB). It reads the file only.

```python
import re, sys, collections
docs, cur = 0, collections.Counter()
seen, vals, length, examples, shapes = collections.Counter(), collections.Counter(), collections.Counter(), {}, collections.defaultdict(collections.Counter)
distinct = collections.defaultdict(set)
zero, piped, dayfirst = collections.Counter(), collections.Counter(), collections.Counter()
for line in open(sys.argv[1], encoding='utf-8', errors='replace'):
    if line.startswith('#DREENDDOC'):
        docs += 1; seen.update(cur.keys()); cur = collections.Counter()
    elif line.startswith('#DREFIELD '):
        m = re.match(r'#DREFIELD ([^=]+)="(.*)"\s*$', line)
        if not m: continue
        f, v = m.group(1).upper(), m.group(2)
        cur[f] += 1; vals[f] += 1; length[f] += len(v)
        if len(distinct[f]) < 100000: distinct[f].add(v)
        examples.setdefault(f, [])
        if len(examples[f]) < 3 and v not in examples[f]: examples[f].append(v[:60])
        if len(shapes[f]) < 50: shapes[f][re.sub(r'[0-9]', '9', v)[:20]] += 1
        if re.fullmatch(r'\d{1,4}[-/]\d{1,2}[-/]\d{1,4}(T.*)?', v):
            zero[f] += bool(re.search(r'(^|[-/])0+([-/]|$|T)', v))
            dayfirst[f] += int(re.split(r'[-/]', v)[0]) > 12 and len(re.split(r'[-/]', v)[0]) <= 2
        piped[f] += '|' in v
for f in sorted(vals, key=lambda f: -seen[f]):
    n, avg = vals[f], length[f] / vals[f]
    d = len(distinct[f]); top = shapes[f].most_common(3)
    if all(re.fullmatch(r'-?9+(\.9+)?', s) for s, _ in top): guess = 'number'
    elif any(re.search(r'9{2,4}[-/]9{1,2}[-/]9{2,4}', s) for s, _ in top): guess = 'date?'
    elif avg > 200: guess = 'long text (index)'
    elif examples[f][0].startswith('http'): guess = 'url (stored)'
    elif d < 0.2 * n: guess = 'parametric'
    else: guess = 'mostly distinct'
    hints = ([f'{zero[f]} partial dates (00 day/month/year)'] if zero[f] else []) + (['day first (DD/MM)'] if dayfirst[f] else []) + ([f"{piped[f]} values with '|' (a list in one value?)"] if piped[f] > 0.1 * n else [])
    print(f"{f}: in {100*seen[f]/docs:.0f}% of docs, {n/max(seen[f],1):.1f}/doc, {d}{'+' if d>=100000 else ''} distinct, avg {avg:.0f} chars, {guess}; shapes {top}; e.g. {examples[f]}" + (f"; HINTS: {', '.join(hints)}" if hints else ''))
print(f"{docs} documents")
```

One line per field, most common first:
- **The field name**, upper-cased (Content's field names aren't case-sensitive, but the file may use lower case: search it case-insensitively).
- **in N% of docs:** the share of documents that have the field.
- **/doc:** values per document. Above 1 means a multi-valued field.
- **distinct:** the number of distinct values (counting stops at 100,000).
- **avg chars:** the average value length.
- **guess:** a first guess at the type (`number`, `date?`, `long text (index)`, `url (stored)`, `parametric`, `mostly distinct`). idol-index's type table decides.
- **shapes:** the commonest value shapes, with digits turned into `9`.
- **e.g.:** example values.
- **HINTS:** partial dates (a `00` day, month or year, which Content can't parse), day-first dates (DD/MM), and values that hold a `|`-separated list.

The last line is the document count (`#DREENDDOC` lines). Run it again on a cleaned file to confirm the cleaning.
