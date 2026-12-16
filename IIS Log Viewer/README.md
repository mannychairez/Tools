# IIS Log Viewer
 
A single-file, browser-based viewer for IIS W3C extended logs. Import logs, see traffic at a glance, and surface suspicious activity without installing anything.
 
All parsing and analysis happens locally in your browser. Logs are never uploaded.
 
## Quick start
 
1. Open `iis-log-viewer.html` in any modern browser (or use the published artifact link).
2. Click **Choose log files**, drag `.log` files onto the page, or click **Paste log text**.
3. Click **Load sample data** to try the tool with generated traffic that includes example attacks.
 
Multiple files are merged and sorted by time. Use **Clear all** to start over.
 
## Supported log format
 
W3C extended format, the IIS default. The parser reads the `#Fields:` header in each file to find columns, so custom field selections work.
 
Fields used:
 
| Field | Used for |
|---|---|
| `date`, `time` | Timestamps (treated as UTC, which is the IIS default) |
| `cs-method` | Request method |
| `cs-uri-stem`, `cs-uri-query` | URL and query string |
| `c-ip` | Client IP |
| `cs(User-Agent)` | Scanner detection |
| `sc-status` | Status code |
| `time-taken` | Response time in ms |
 
If a file has no `#Fields:` header, the standard IIS field order is assumed. Lines starting with `#` and lines without a valid date/time are skipped.
 
## What you get
 
**Summary stats:** total requests, unique IPs, 4xx/5xx rate, average and 95th percentile response time, and the time range covered.
 
**Traffic chart:** requests over time, stacked by 2xx, 3xx, 4xx and 5xx. Bucket size adjusts automatically (1 minute up to 1 day) to keep the chart readable. Hover or tap a bar for exact counts. Spike intervals are outlined.
 
**Breakdowns:** status codes, top URLs and top client IPs.
 
**Request table:** searchable by IP, URL, query, status or user agent, with a status class filter. Shows the first 200 matches.

![IIS Log Viewer](/Tools/IIS%20Log%20Viewer/IIS%20Log%20Viewer%20Sample%20-%20Copy.png)
![[IIS Log Viewer](/Tools/IIS%20Log%20Viewer/IIS%20Log%20Viewer%20Sample%20-%20Copy_2.png)
 
## Anomaly detection
 
Findings are ranked high, medium or low. Click any finding to filter the request table to the related IP or URL.
 
| Check | Trigger | Severity |
|---|---|---|
| Traffic spike | Interval above mean + 3 standard deviations, at least 2x the mean and 10+ requests (needs 6+ intervals) | Medium |
| 5xx burst | 5+ server errors making up 20%+ of an interval | High |
| Brute force | 10+ 401/403 responses from one IP on one URL | Medium, High at 30+ |
| Path scanning | One IP getting 404s on 15+ distinct URLs | Medium, High at 50+ |
| Suspicious patterns | SQL injection, `../` traversal, `<script`, `cmd.exe`, `.env`, `.git/`, `phpmyadmin`, `wp-login`, `${jndi` and similar in URL or query | Medium, High at 3+ hits |
| Scanner user agent | sqlmap, Nikto, Nmap, Masscan, Nessus, Acunetix, DirBuster, Gobuster, WPScan, zgrab, Havij | Medium |
| High volume client | 50+ requests, above mean + 3 standard deviations, and over 5% of all traffic | Medium |
| Failing client | 80%+ of 20+ requests are 4xx/5xx (when not flagged as a scanner) | Low |
| Slow requests | Response time above the larger of 5000 ms or mean + 4 standard deviations | Low |
 
## Limitations
 
- Detection is rule-based and heuristic. Treat findings as leads to investigate, not verdicts. Expect some false positives (for example, load balancers or monitoring probes hitting the same URL).
- `c-ip` is the connecting address. Behind a load balancer or proxy, every request may share one IP unless you log `X-Forwarded-For` as the client IP.
- Timestamps are assumed UTC. IIS can log local time if configured that way, in which case displayed times will be offset.
- Everything is held in memory. Very large logs (several hundred MB combined) may be slow or exhaust browser memory. Split or pre-filter them first.
- Thresholds and patterns are constants near the top of the script (`SUS`, `BADUA`) and inside `analyze()`. Edit them to fit your traffic.
 
## Ideas for extending
 
- Adjustable thresholds in the UI
- User agent and referrer breakdowns
- GeoIP or ASN grouping
- CSV export of findings and filtered rows
- Support for other `#Fields` such as `cs-username`, `sc-bytes` and `X-Forwarded-For`
 
## Privacy
 
The page is fully self-contained: no external scripts, fonts, or network requests. Close the tab and the data is gone.
 
