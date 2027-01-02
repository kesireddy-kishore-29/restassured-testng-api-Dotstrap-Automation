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
| 1 | `POST /v1/accounts` | 201 | 566 | `qa-f4895677-2d2d-42ee-9740-bf422f676ff9` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-92e0dd3e-cd99-4e2a-90b3-f3b2590ead6b` |
| 3 | `POST /v1/accounts` | 201 | 41 | `qa-ddd66d27-9097-4cf3-880f-4b4ca1fee331` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-b93cd921-806c-401c-baca-0aee6a0305a3` |
| 5 | `POST /v1/conversations` | 201 | 75 | `qa-5328cab1-4de5-46e7-bf28-2eac3e2e0f46` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-f581036e-6bfc-458f-9ec2-7060513680e4` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 32 | `qa-3d9842fd-ef6f-4097-b733-678b49cde3f5` |
| 8 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-1d35cd44-9dd3-4045-ab7d-50b5b4eef917` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-4fb332af-386f-4a63-be34-5dbd2b8e498e` |
| 10 | `POST /v1/auth/token` | 200 | 41 | `qa-0823377a-6c25-4ef9-9bfe-c02a68bd395d` |
| 11 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-12ed470a-7473-4b61-87a6-7e920f114d7d` |
| 12 | `POST /v1/auth/token` | 401 | 16 | `qa-8d6cea1c-c5b5-4a7b-be32-4495f1f62f38` |
| 13 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-75425eb8-188f-4df6-8fa8-bfec785e95af` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-619fa59c-46c6-45c3-87c1-41a8d3d203ff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f4895677-2d2d-42ee-9740-bf422f676ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4895677-2d2d-42ee-9740-bf422f676ff9
Content-Type: application/json

--- request body ---
{"handle":"qa-368f2ec94734","displayName":"QA 368f2ec94734","password":"****","region":"eu"}

--- response: 201 in 566 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4895677-2d2d-42ee-9740-bf422f676ff9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-368f2ec94734
X-Served-Region: eu
Content-Length: 181

{"id":"acc_720faacb-1d7f-462d-bf76-a65f4f8793d6","handle":"qa-368f2ec94734","displayName":"QA 368f2ec94734","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.618755440Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-92e0dd3e-cd99-4e2a-90b3-f3b2590ead6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92e0dd3e-cd99-4e2a-90b3-f3b2590ead6b
Content-Type: application/json

--- request body ---
{"handle":"qa-352e0c8983c3","displayName":"QA 352e0c8983c3","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-92e0dd3e-cd99-4e2a-90b3-f3b2590ead6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-352e0c8983c3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c242754-8150-45dc-b7e0-c23ec5e7b625","handle":"qa-352e0c8983c3","displayName":"QA 352e0c8983c3","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.930162233Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ddd66d27-9097-4cf3-880f-4b4ca1fee331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddd66d27-9097-4cf3-880f-4b4ca1fee331
Content-Type: application/json

--- request body ---
{"handle":"qa-4d85f09d417f","displayName":"QA 4d85f09d417f","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddd66d27-9097-4cf3-880f-4b4ca1fee331
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-4d85f09d417f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d003a7a4-1128-435f-98cb-262ff22ed9fd","handle":"qa-4d85f09d417f","displayName":"QA 4d85f09d417f","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.003744017Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b93cd921-806c-401c-baca-0aee6a0305a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b93cd921-806c-401c-baca-0aee6a0305a3
Content-Type: application/json

--- request body ---
{"handle":"qa-368f2ec94734","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b93cd921-806c-401c-baca-0aee6a0305a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_720faacb-1d7f-462d-bf76-a65f4f8793d6"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5328cab1-4de5-46e7-bf28-2eac3e2e0f46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5328cab1-4de5-46e7-bf28-2eac3e2e0f46
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-352e0c8983c3","subject":"Error contract","message":"Hi"}

--- response: 201 in 75 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5328cab1-4de5-46e7-bf28-2eac3e2e0f46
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
Location: /v1/conversations/cnv_976cbe19-3118-4a49-bf05-3c1694610ccc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_976cbe19-3118-4a49-bf05-3c1694610ccc","subject":"Error contract","status":"open","region":"eu","participants":["qa-368f2ec94734","qa-352e0c8983c3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.185802762Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f581036e-6bfc-458f-9ec2-7060513680e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f581036e-6bfc-458f-9ec2-7060513680e4
Content-Type: application/json

--- request body ---
{"handle":"qa-4d85f09d417f","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f581036e-6bfc-458f-9ec2-7060513680e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d003a7a4-1128-435f-98cb-262ff22ed9fd"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_976cbe19-3118-4a49-bf05-3c1694610ccc/read
correlation: qa-3d9842fd-ef6f-4097-b733-678b49cde3f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9842fd-ef6f-4097-b733-678b49cde3f5
Content-Type: application/json

--- response: 403 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d9842fd-ef6f-4097-b733-678b49cde3f5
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_976cbe19-3118-4a49-bf05-3c1694610ccc/read","correlationId":"qa-3d9842fd-ef6f-4097-b733-678b49cde3f5"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d35cd44-9dd3-4045-ab7d-50b5b4eef917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d35cd44-9dd3-4045-ab7d-50b5b4eef917
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d35cd44-9dd3-4045-ab7d-50b5b4eef917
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
correlation: qa-4fb332af-386f-4a63-be34-5dbd2b8e498e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb332af-386f-4a63-be34-5dbd2b8e498e
Content-Type: application/json

--- request body ---
{"handle":"qa-4d85f09d417f","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fb332af-386f-4a63-be34-5dbd2b8e498e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4fb332af-386f-4a63-be34-5dbd2b8e498e"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0823377a-6c25-4ef9-9bfe-c02a68bd395d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0823377a-6c25-4ef9-9bfe-c02a68bd395d
Content-Type: application/json

--- request body ---
{"handle":"qa-352e0c8983c3","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0823377a-6c25-4ef9-9bfe-c02a68bd395d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c242754-8150-45dc-b7e0-c23ec5e7b625"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12ed470a-7473-4b61-87a6-7e920f114d7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12ed470a-7473-4b61-87a6-7e920f114d7d
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12ed470a-7473-4b61-87a6-7e920f114d7d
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
correlation: qa-8d6cea1c-c5b5-4a7b-be32-4495f1f62f38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d6cea1c-c5b5-4a7b-be32-4495f1f62f38
Content-Type: application/json

--- request body ---
{"handle":"qa-352e0c8983c3","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d6cea1c-c5b5-4a7b-be32-4495f1f62f38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d6cea1c-c5b5-4a7b-be32-4495f1f62f38"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75425eb8-188f-4df6-8fa8-bfec785e95af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75425eb8-188f-4df6-8fa8-bfec785e95af
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75425eb8-188f-4df6-8fa8-bfec785e95af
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
correlation: qa-619fa59c-46c6-45c3-87c1-41a8d3d203ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-619fa59c-46c6-45c3-87c1-41a8d3d203ff
Content-Type: application/json

--- request body ---
{"handle":"qa-368f2ec94734","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-619fa59c-46c6-45c3-87c1-41a8d3d203ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-619fa59c-46c6-45c3-87c1-41a8d3d203ff"}
```
