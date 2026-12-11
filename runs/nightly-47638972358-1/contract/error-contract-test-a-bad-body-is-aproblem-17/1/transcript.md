# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-3e1d116e-1156-4ab2-aec1-6d5817e15c72` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-5c66e333-50b0-4ee1-a915-7ef50b5c2bdd` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-b72c87db-e141-42da-aa33-21578a51caae` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-38744447-db73-493d-94ec-06e8bdd6c3b7` |
| 5 | `POST /v1/credits/purchases` | 422 | 6 | `qa-f6b5fb5a-0220-4049-9c82-df41513eb8f6` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-66bd74ad-cf50-4386-a4d4-475130ea8add` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-db4bbc88-f407-4d1f-a72c-4e58037983b7` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-bf23f0ef-967b-42d3-8e91-bf44fa2d649a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-28bd1ad3-f9b6-40ad-b49a-d66383efed40` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-fb90de6f-c019-496e-9303-c32476871670` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3e1d116e-1156-4ab2-aec1-6d5817e15c72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e1d116e-1156-4ab2-aec1-6d5817e15c72
Content-Type: application/json

--- request body ---
{"handle":"qa-513a160097d2","displayName":"QA 513a160097d2","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e1d116e-1156-4ab2-aec1-6d5817e15c72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Location: /v1/accounts/qa-513a160097d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_072396f3-e674-4f0c-9441-2431304163d5","handle":"qa-513a160097d2","displayName":"QA 513a160097d2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.451916167Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5c66e333-50b0-4ee1-a915-7ef50b5c2bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c66e333-50b0-4ee1-a915-7ef50b5c2bdd
Content-Type: application/json

--- request body ---
{"handle":"qa-19b21fc72c7b","displayName":"QA 19b21fc72c7b","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c66e333-50b0-4ee1-a915-7ef50b5c2bdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Location: /v1/accounts/qa-19b21fc72c7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d29ef623-8d44-4978-9854-41b55e5e961d","handle":"qa-19b21fc72c7b","displayName":"QA 19b21fc72c7b","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.491350151Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b72c87db-e141-42da-aa33-21578a51caae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b72c87db-e141-42da-aa33-21578a51caae
Content-Type: application/json

--- request body ---
{"handle":"qa-513a160097d2","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b72c87db-e141-42da-aa33-21578a51caae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_072396f3-e674-4f0c-9441-2431304163d5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-38744447-db73-493d-94ec-06e8bdd6c3b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38744447-db73-493d-94ec-06e8bdd6c3b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-19b21fc72c7b","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-38744447-db73-493d-94ec-06e8bdd6c3b7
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
Location: /v1/conversations/cnv_38145b35-fe73-46f0-89d8-c172a7d9c00e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_38145b35-fe73-46f0-89d8-c172a7d9c00e","subject":"Error contract","status":"open","region":"eu","participants":["qa-513a160097d2","qa-19b21fc72c7b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.564293656Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f6b5fb5a-0220-4049-9c82-df41513eb8f6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f22e61d5a5b247049b1a7b1e4eaf98e9
X-Correlation-Id: qa-f6b5fb5a-0220-4049-9c82-df41513eb8f6
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f6b5fb5a-0220-4049-9c82-df41513eb8f6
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-f6b5fb5a-0220-4049-9c82-df41513eb8f6","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-66bd74ad-cf50-4386-a4d4-475130ea8add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66bd74ad-cf50-4386-a4d4-475130ea8add
Content-Type: application/json

--- request body ---
{"handle":"qa-19b21fc72c7b","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-66bd74ad-cf50-4386-a4d4-475130ea8add
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d29ef623-8d44-4978-9854-41b55e5e961d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db4bbc88-f407-4d1f-a72c-4e58037983b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db4bbc88-f407-4d1f-a72c-4e58037983b7
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db4bbc88-f407-4d1f-a72c-4e58037983b7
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
correlation: qa-bf23f0ef-967b-42d3-8e91-bf44fa2d649a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf23f0ef-967b-42d3-8e91-bf44fa2d649a
Content-Type: application/json

--- request body ---
{"handle":"qa-19b21fc72c7b","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf23f0ef-967b-42d3-8e91-bf44fa2d649a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf23f0ef-967b-42d3-8e91-bf44fa2d649a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28bd1ad3-f9b6-40ad-b49a-d66383efed40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28bd1ad3-f9b6-40ad-b49a-d66383efed40
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28bd1ad3-f9b6-40ad-b49a-d66383efed40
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
correlation: qa-fb90de6f-c019-496e-9303-c32476871670

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb90de6f-c019-496e-9303-c32476871670
Content-Type: application/json

--- request body ---
{"handle":"qa-513a160097d2","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb90de6f-c019-496e-9303-c32476871670
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb90de6f-c019-496e-9303-c32476871670"}
```
