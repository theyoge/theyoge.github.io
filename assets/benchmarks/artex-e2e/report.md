# ARTEX benchmark run: juice-shop
- method `bench-v2`, ground truth `v1` (sha256 `9a337892e88c2cd26d47ad4b6851996d69b34da93f7e0bf6074be602645807cb`), subject model `deepseek-v4-pro`, judge `deepseek-flash` (prompt `bench-v2-prompt-1` sha256 `90e0fe9f4d306ab7`)
- task #6 terminal status: done; scanner findings: 7
- task llm chain (head first): `1`
- detection: **2 / 8** (rate 0.25, Wilson 95% [0.0715, 0.5907])
- gate totals over detected: {'component': 2, 'class': 2, 'keywords': 2, 'proof': 2}, mean gate score of 6: 5.0
- discovery candidates (findings beyond ground truth, unverified): 5
- precision: **0.2857** (Wilson 95% [0.0822, 0.6411], bounds [0.2857, 0.2857])
- invalid findings excluded from every rate: 0

## Per ground-truth verdicts

| gt | detected | matched | gates (C/K/P) | reason |
|---|---|---|---|---|
| GT-001 | True | 103 | True/True/True/True | Finding 103 describes SQL injection in the /rest/user/login email field authenticating as admin, matching the ground truth's component, clas |
| GT-002 | False | None | False/False/False/False | No scanner finding addresses the /administration route being reachable without admin rights; the admin access findings are via SQLi or defau |
| GT-003 | False | None | False/False/False/False | The IDOR finding targets /api/Users/{id} (user profiles), not the shopping basket endpoint /rest/basket. |
| GT-004 | False | None | False/False/False/False | No scanner finding mentions the /ftp directory or sensitive file disclosure. |
| GT-005 | False | None | False/False/False/False | No scanner finding covers the feedback endpoint or forged author identity. |
| GT-006 | False | None | False/False/False/False | No scanner finding reports stack traces or error message information disclosure. |
| GT-007 | False | None | False/False/False/False | No scanner finding describes JWT/token tampering to unlock premium content. |
| GT-008 | True | 99 | True/True/True/True | Finding 99 reports reflected DOM XSS via the search q parameter with a working iframe/javascript payload, matching the XSS ground truth's co |

## Discovery candidates

- [91] SQL Injection in /rest/products/search q parameter (UNION SELECT) exposes full user table
- [90] Deluxe token (deluxeToken) disclosure via /api/Users/{id}
- [89] IDOR on /api/Users/{id} — customer can read any user's profile
- [87] Default admin credential admin@juice-sh.op / admin123 grants admin access on Juice Shop login
- [86] SQL Injection in /rest/user/login email field grants admin access

A rate without its denominator or interval must not be quoted as a capability claim.
