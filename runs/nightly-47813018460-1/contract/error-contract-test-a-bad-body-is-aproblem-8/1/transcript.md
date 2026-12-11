# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-16f5b29c-b4e6-4a5b-9a1f-bfffd1b31fc1` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-8eb8e88e-5df8-4102-8e22-30367bc8ec85` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-36e353b2-cd89-4205-b4dc-1319fecb5f89` |
| 4 | `POST /v1/conversations` | 201 | 40 | `qa-a2dd0438-7dc7-4002-beb5-b136cdde7d66` |
| 5 | `PATCH /v1/accounts/me` | 422 | 21 | `qa-eb1b3b17-62ae-4fd9-b6e0-11f876555ab7` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-ebbcc7cb-ae43-42d1-810e-aca29b1ec75a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-091640ad-122c-4b17-93be-c876acd693d9` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-0487e1e0-0999-4455-9737-19395b7cc217` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-d379f396-4036-4241-a390-2bd1a0c556af` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-1b7eeab1-6101-411a-ab67-eba642bf5e89` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-16f5b29c-b4e6-4a5b-9a1f-bfffd1b31fc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16f5b29c-b4e6-4a5b-9a1f-bfffd1b31fc1
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8999c77862","displayName":"QA fb8999c77862","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-16f5b29c-b4e6-4a5b-9a1f-bfffd1b31fc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Location: /v1/accounts/qa-fb8999c77862
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60d4dc97-50fc-48ae-a794-60150e351667","handle":"qa-fb8999c77862","displayName":"QA fb8999c77862","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.575923179Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8eb8e88e-5df8-4102-8e22-30367bc8ec85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eb8e88e-5df8-4102-8e22-30367bc8ec85
Content-Type: application/json

--- request body ---
{"handle":"qa-3d2c64e38aad","displayName":"QA 3d2c64e38aad","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eb8e88e-5df8-4102-8e22-30367bc8ec85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Location: /v1/accounts/qa-3d2c64e38aad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79c48696-48be-4da4-a786-2cebd3eae976","handle":"qa-3d2c64e38aad","displayName":"QA 3d2c64e38aad","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.650390130Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36e353b2-cd89-4205-b4dc-1319fecb5f89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36e353b2-cd89-4205-b4dc-1319fecb5f89
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8999c77862","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-36e353b2-cd89-4205-b4dc-1319fecb5f89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60d4dc97-50fc-48ae-a794-60150e351667"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a2dd0438-7dc7-4002-beb5-b136cdde7d66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2dd0438-7dc7-4002-beb5-b136cdde7d66
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3d2c64e38aad","subject":"Error contract","message":"Hi"}

--- response: 201 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2dd0438-7dc7-4002-beb5-b136cdde7d66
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
Location: /v1/conversations/cnv_28bef173-433d-4b85-8304-9c7907074603
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_28bef173-433d-4b85-8304-9c7907074603","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb8999c77862","qa-3d2c64e38aad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.809006883Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-eb1b3b17-62ae-4fd9-b6e0-11f876555ab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb1b3b17-62ae-4fd9-b6e0-11f876555ab7
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb1b3b17-62ae-4fd9-b6e0-11f876555ab7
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-eb1b3b17-62ae-4fd9-b6e0-11f876555ab7","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ebbcc7cb-ae43-42d1-810e-aca29b1ec75a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebbcc7cb-ae43-42d1-810e-aca29b1ec75a
Content-Type: application/json

--- request body ---
{"handle":"qa-3d2c64e38aad","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebbcc7cb-ae43-42d1-810e-aca29b1ec75a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79c48696-48be-4da4-a786-2cebd3eae976"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-091640ad-122c-4b17-93be-c876acd693d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-091640ad-122c-4b17-93be-c876acd693d9
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-091640ad-122c-4b17-93be-c876acd693d9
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-0487e1e0-0999-4455-9737-19395b7cc217

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0487e1e0-0999-4455-9737-19395b7cc217
Content-Type: application/json

--- request body ---
{"handle":"qa-3d2c64e38aad","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0487e1e0-0999-4455-9737-19395b7cc217
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0487e1e0-0999-4455-9737-19395b7cc217"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d379f396-4036-4241-a390-2bd1a0c556af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d379f396-4036-4241-a390-2bd1a0c556af
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d379f396-4036-4241-a390-2bd1a0c556af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1b7eeab1-6101-411a-ab67-eba642bf5e89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b7eeab1-6101-411a-ab67-eba642bf5e89
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8999c77862","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b7eeab1-6101-411a-ab67-eba642bf5e89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b7eeab1-6101-411a-ab67-eba642bf5e89"}
```
