Analyze the Apache-style access log located at `/app/access.log` and write a JSON report to:

`/app/report.json`

The report must contain the following fields:

* `total_requests`
* `unique_ips`
* `top_path`

Success criteria:

1. The file `/app/report.json` exists and contains valid JSON.
2. `total_requests` equals the total number of log entries in the access log.
3. `unique_ips` equals the number of unique client IP addresses in the access log.
4. `top_path` equals the most frequently requested path in the access log.
