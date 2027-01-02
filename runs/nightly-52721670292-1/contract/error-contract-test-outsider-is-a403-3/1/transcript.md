# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 399 | `qa-a142e635-dcba-4094-bd5a-a3a41326613f` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-98d05397-a270-4918-8572-f4ca70e7b3ea` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-702ff41c-73f0-482b-9825-5f0117dda020` |
| 4 | `POST /v1/auth/token` | 200 | 33 | `qa-965312f0-41a1-4756-9723-84ad57f43615` |
| 5 | `POST /v1/conversations` | 201 | 38 | `qa-72aee51e-a4f6-4113-ad8e-23b8ea2e1188` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-edce53f2-2ae2-4617-8a05-a2f41d48d453` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 31 | `qa-24edc8b7-31af-44f5-a585-e6e7156c9a06` |
| 8 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-0642959e-1e07-45d3-b899-107b2f01e172` |
| 9 | `POST /v1/auth/token` | 401 | 42 | `qa-eca29583-141b-42c9-a61a-f30bf2a4a163` |
| 10 | `POST /v1/auth/token` | 200 | 35 | `qa-a1b61a58-0875-4c5d-91ed-24b33388edbd` |
| 11 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-0b30b465-681b-4ecb-bab7-8d67d25f90e1` |
| 12 | `POST /v1/auth/token` | 401 | 33 | `qa-068d1d5c-4c20-40f9-ba42-a12750c2b442` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-9c656f5e-69d9-4182-ac1e-cc1956ed861c` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-0ed559be-8d76-46c2-86b7-b15e5721ec89` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a142e635-dcba-4094-bd5a-a3a41326613f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a142e635-dcba-4094-bd5a-a3a41326613f
Content-Type: application/json

--- request body ---
{"handle":"qa-506ade8944b6","displayName":"QA 506ade8944b6","password":"****","region":"eu"}

--- response: 201 in 399 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a142e635-dcba-4094-bd5a-a3a41326613f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-506ade8944b6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40c804d2-9de0-48c2-b450-9af9b9905fb9","handle":"qa-506ade8944b6","displayName":"QA 506ade8944b6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.371088170Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-98d05397-a270-4918-8572-f4ca70e7b3ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98d05397-a270-4918-8572-f4ca70e7b3ea
Content-Type: application/json

--- request body ---
{"handle":"qa-1d97940fbd9a","displayName":"QA 1d97940fbd9a","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-98d05397-a270-4918-8572-f4ca70e7b3ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-1d97940fbd9a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_553828cc-41af-43b5-8bfd-5f40f4650298","handle":"qa-1d97940fbd9a","displayName":"QA 1d97940fbd9a","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.813194057Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-702ff41c-73f0-482b-9825-5f0117dda020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-702ff41c-73f0-482b-9825-5f0117dda020
Content-Type: application/json

--- request body ---
{"handle":"qa-f2063c56cb4e","displayName":"QA f2063c56cb4e","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-702ff41c-73f0-482b-9825-5f0117dda020
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-f2063c56cb4e
X-Served-Region: eu
Content-Length: 178

{"id":"acc_505558a2-33e4-444b-b109-bdb4fa494825","handle":"qa-f2063c56cb4e","displayName":"QA f2063c56cb4e","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.865156Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-965312f0-41a1-4756-9723-84ad57f43615

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-965312f0-41a1-4756-9723-84ad57f43615
Content-Type: application/json

--- request body ---
{"handle":"qa-506ade8944b6","password":"****"}

--- response: 200 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-965312f0-41a1-4756-9723-84ad57f43615
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40c804d2-9de0-48c2-b450-9af9b9905fb9"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-72aee51e-a4f6-4113-ad8e-23b8ea2e1188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72aee51e-a4f6-4113-ad8e-23b8ea2e1188
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1d97940fbd9a","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-72aee51e-a4f6-4113-ad8e-23b8ea2e1188
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_195a742a-0346-4439-82e5-6cf6bdd6165c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_195a742a-0346-4439-82e5-6cf6bdd6165c","subject":"Error contract","status":"open","region":"eu","participants":["qa-506ade8944b6","qa-1d97940fbd9a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.016924431Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-edce53f2-2ae2-4617-8a05-a2f41d48d453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edce53f2-2ae2-4617-8a05-a2f41d48d453
Content-Type: application/json

--- request body ---
{"handle":"qa-f2063c56cb4e","password":"****"}

--- response: 200 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-edce53f2-2ae2-4617-8a05-a2f41d48d453
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_505558a2-33e4-444b-b109-bdb4fa494825"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_195a742a-0346-4439-82e5-6cf6bdd6165c/read
correlation: qa-24edc8b7-31af-44f5-a585-e6e7156c9a06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24edc8b7-31af-44f5-a585-e6e7156c9a06
Content-Type: application/json

--- response: 403 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24edc8b7-31af-44f5-a585-e6e7156c9a06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_195a742a-0346-4439-82e5-6cf6bdd6165c/read","correlationId":"qa-24edc8b7-31af-44f5-a585-e6e7156c9a06"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0642959e-1e07-45d3-b899-107b2f01e172

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0642959e-1e07-45d3-b899-107b2f01e172
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0642959e-1e07-45d3-b899-107b2f01e172
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-eca29583-141b-42c9-a61a-f30bf2a4a163

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eca29583-141b-42c9-a61a-f30bf2a4a163
Content-Type: application/json

--- request body ---
{"handle":"qa-f2063c56cb4e","password":"****"}

--- response: 401 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eca29583-141b-42c9-a61a-f30bf2a4a163
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eca29583-141b-42c9-a61a-f30bf2a4a163"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a1b61a58-0875-4c5d-91ed-24b33388edbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1b61a58-0875-4c5d-91ed-24b33388edbd
Content-Type: application/json

--- request body ---
{"handle":"qa-1d97940fbd9a","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1b61a58-0875-4c5d-91ed-24b33388edbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_553828cc-41af-43b5-8bfd-5f40f4650298"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b30b465-681b-4ecb-bab7-8d67d25f90e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b30b465-681b-4ecb-bab7-8d67d25f90e1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b30b465-681b-4ecb-bab7-8d67d25f90e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-068d1d5c-4c20-40f9-ba42-a12750c2b442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-068d1d5c-4c20-40f9-ba42-a12750c2b442
Content-Type: application/json

--- request body ---
{"handle":"qa-1d97940fbd9a","password":"****"}

--- response: 401 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-068d1d5c-4c20-40f9-ba42-a12750c2b442
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-068d1d5c-4c20-40f9-ba42-a12750c2b442"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9c656f5e-69d9-4182-ac1e-cc1956ed861c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c656f5e-69d9-4182-ac1e-cc1956ed861c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9c656f5e-69d9-4182-ac1e-cc1956ed861c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0ed559be-8d76-46c2-86b7-b15e5721ec89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ed559be-8d76-46c2-86b7-b15e5721ec89
Content-Type: application/json

--- request body ---
{"handle":"qa-506ade8944b6","password":"****"}

--- response: 401 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ed559be-8d76-46c2-86b7-b15e5721ec89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ed559be-8d76-46c2-86b7-b15e5721ec89"}
```
