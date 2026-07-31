# 🔎 Findings & Analysis – DNS Log Lab

This document summarizes observations from the DNS log analysis and connects
them to real-world SOC detection use cases.

## Task 1: Domain Query Frequency

The top queried domains split into two categories:

- **External/public domains:** `google.com`, `yahoo.com`, `microsoft.com`,
  `example.com` — consistent with normal user/browser DNS resolution traffic.
- **Internal/local domains:** `printer.local`, `fileserver.local`,
  `router.local`, `internal.lan`, `backup.local`, `ipv6test.local` — typical of
  local network service discovery rather than external lookups.

**Observation:** No single domain stands out with an abnormally high or
suspicious-looking (random/DGA-style) name. Counts scale proportionally with
the earlier run, confirming the distribution is consistent and not
one-off noise. This steady spread suggests no obvious beaconing pattern in
this sample.

**Detection use case:** In a real environment, watch for domains with:
- Randomized/algorithmically generated names (DGA) — a common C2 indicator.
- A single host querying one external domain at high, regular frequency
  (beaconing).
- Newly observed domains that suddenly spike in query volume.

## Task 2: Source Host Activity

12 unique source IPs were observed, all within the `192.168.1.0/24` range.
The busiest hosts (`192.168.1.10`, `.18`, `.21`) generated 224–226 queries
each — a fairly tight, even distribution across all hosts (174–226 range),
with no single outlier dominating traffic.

**Detection use case:** In production, flag hosts whose DNS volume is a
statistical outlier compared to peers (e.g., >3 standard deviations above the
mean), especially if paired with:
- Queries to newly registered or low-reputation domains.
- High volume of NXDOMAIN responses (often indicates malware trying multiple
  C2 domains, or DNS tunneling).
- Traffic outside normal business hours.

## Task 3: DNS Query Type Breakdown

| Query Type | Count | % of Total |
|------------|-------|------------|
| AAAA       | 642   | ~26.8%     |
| A          | 626   | ~26.1%     |
| PTR        | 618   | ~25.8%     |
| CNAME      | 514   | ~21.4%     |

**Observation:** The distribution is fairly even across A, AAAA, PTR, and
CNAME — no single query type dominates in a way that would suggest anomalous
behavior (e.g., an unusually high volume of TXT or NULL record queries, which
are commonly abused for DNS tunneling / data exfiltration).

**Detection use case:** A sudden spike in `TXT` or `NULL` query types, or
abnormally long/high-entropy query names, is a classic indicator of DNS
tunneling and should trigger further investigation.

## Summary

This dataset reflects largely benign, evenly distributed DNS activity — a mix
of internal service lookups and normal external browsing traffic. No strong
indicators of compromise were found in this particular log set, but the
queries built here form a reusable baseline for spotting anomalies (DGA
domains, beaconing, tunneling, and outlier hosts) in real-world DNS traffic.
