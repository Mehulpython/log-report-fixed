An Apache-style access log is at /app/access.log. Each non-empty line has the shape:

<client_ip> - - [<timestamp>] "<method> <path> <protocol>" <status> <bytes>

for example:
192.168.0.1 - - [16/Jun/2026:10:00:01 +0000] "GET /index.html HTTP/1.1" 200 1024

Read the log and write a JSON object to /app/report.json with exactly these keys:

- "total_requests": integer, the number of non-empty request lines in the log.
- "unique_ips": integer, the count of distinct client_ip values (the first whitespace-separated field on each line).
- "top_path": string, the request path that occurs most often across the request lines. The path is the token between the method and the protocol inside the quotes (e.g. /index.html).

Do not modify /app/access.log. The report must be valid JSON written to /app/report.json.

Success criteria:
1. /app/report.json exists, is valid JSON, and contains the keys "total_requests", "unique_ips", and "top_path".
2. "total_requests" equals the number of request lines in /app/access.log.
3. "unique_ips" equals the number of distinct client IP addresses in /app/access.log.
4. "top_path" equals the most frequently occurring request path.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
