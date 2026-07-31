# 🧪 Splunk Basics – DNS Log Analysis

A hands-on SOC lab analyzing Zeek DNS logs in Splunk using SPL (Search Processing
Language). This project demonstrates basic log ingestion, field extraction, and
query-writing skills commonly used in security monitoring and threat hunting.

## 🎯 Objective

- Ingest and analyze DNS logs in Splunk.
- Extract useful information such as DNS query types, source hosts, and common
  destinations.
- Build basic SPL queries to investigate DNS activity.

## 🖥️ Lab Setup

- **Platform:** Splunk Enterprise (local instance)
- **Data Source:** JSON-formatted Zeek DNS logs (`dns_logs.json`)
- **Source type:** `_json`
- **Host:** `dns_lab`
- **Index:** default (`main`)
- **Total events indexed:** 2,400

### Ingestion Steps
1. Splunk Web → **Settings → Add Data → Upload**
2. Selected `dns_logs.json`
3. Source type set to `_json`
4. Host set to `dns_lab` (used to scope searches, since a custom index wasn't
   created for this run)
5. Reviewed and submitted

![Add Data Review](screenshots/add_data_review.png)

### Sample Raw Event

Each DNS event is a Zeek-style JSON record with fields such as `id.orig_h`
(source IP), `id.resp_h` (destination/DNS server), `query`, `qtype`, `rcode`,
and `answers`.

![Raw Event Sample](screenshots/raw_event_sample.png)

## 🔍 Lab Tasks & Results

### ✅ Task 1: Most Frequently Queried Domain Names

```spl
source="dns_logs.json" host="dns_lab" sourcetype="_json"
| stats count by query
| sort -count
```

![Task 1 Results](screenshots/task1_top_domains.png)

**Top result:** `google.com` and `printer.local` tied at the top with 278
queries each, followed by `example.com` (274) and `yahoo.com` (250).

### ✅ Task 2: Most Active Source IPs Generating DNS Traffic

```spl
source="dns_logs.json"
| stats count by "id.orig_h"
| sort -count
```

![Task 2 Results](screenshots/task2_top_ips.png)

**Top result:** `192.168.1.10` and `192.168.1.18` were the most active hosts,
each generating 226 DNS queries. 12 unique source IPs were observed, all
within the `192.168.1.0/24` range.

### ✅ Task 3: Breakdown of DNS Query Types

```spl
source="dns_logs.json"
| stats count by qtype
```

![Task 3 Results](screenshots/task3_qtype_breakdown.png)

| Query Type | Count |
|------------|-------|
| A          | 626   |
| AAAA       | 642   |
| CNAME      | 514   |
| PTR        | 618   |

## 📁 Repository Structure

```
splunk-dns-log-analysis/
├── README.md
├── LICENSE
├── findings.md
├── data/                          # sample log file
├── queries/
│   └── spl_queries.md
└── screenshots/
    ├── add_data_review.png
    ├── raw_event_sample.png
    ├── task1_top_domains.png
    ├── task2_top_ips.png
    └── task3_qtype_breakdown.png
```

## 📚 Source

Sample dataset from the
[30-Days-SOC-Challenge-Beginner](https://github.com/0xrajneesh/30-Days-SOC-Challenge-Beginner)
repository by 0xrajneesh.

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
