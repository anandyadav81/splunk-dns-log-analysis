# SPL Queries – DNS Log Analysis

These queries were run against Zeek DNS logs ingested into Splunk (JSON source
type), uploaded with:
- **File name:** `dns_logs.json`
- **Source type:** `_json`
- **Host:** `dns_lab`
- **Index:** default (`main`)

Since a custom index wasn't created, `host="dns_lab"` is used to scope the
search to this dataset specifically (instead of `index=dns_lab`). If you later
create a dedicated index, swap `source="dns_logs.json" host="dns_lab"` for
`index=dns_lab` in each query below.

---

## Task 1: Most Frequently Queried Domain Names

```spl
source="dns_logs.json" host="dns_lab" sourcetype="_json"
| stats count by query
| sort -count
```

**What it does:** Groups all DNS events by the `query` field (the domain name
being resolved) and counts occurrences, sorted from highest to lowest.

---

## Task 2: Most Active Source IPs Generating DNS Traffic

```spl
source="dns_logs.json"
| stats count by "id.orig_h"
| sort -count
```

**What it does:** Groups events by `id.orig_h` (the Zeek field for the
originating/source host IP) to identify which hosts are generating the most
DNS queries.

---

## Task 3: Breakdown of DNS Query Types

```spl
source="dns_logs.json"
| stats count by qtype
```

**What it does:** Groups events by `qtype` (query type — A, AAAA, CNAME, PTR,
etc.) to show the distribution of DNS record types being requested across the
network.
