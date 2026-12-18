# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-0c949dda-4d54-41ac-9daf-e08d646b5ff9` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-d39e309a-0b13-4632-8795-cedc2518ba71` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-de2650cd-aeac-4f06-ac50-0d88cdb25eaf` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-9b1958e3-9ce9-4519-87c6-f03148a255b0` |
| 5 | `GET /v1/credits/ledger` | 503 | 7 | `qa-4847c6a2-3cd1-4c0e-8dd5-71571fd6085b` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-547e621d-5805-42f8-8f50-d853e0e9ecde` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-507332bd-9e26-459a-a2e4-a40fcb351146` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-5312e689-b772-4a06-b9d1-1a9cc3bdf92a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-c1026888-5559-4b51-844f-eed6f35b23d3` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-a8c146d0-d983-4974-8131-e8116bea4b5d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c949dda-4d54-41ac-9daf-e08d646b5ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c949dda-4d54-41ac-9daf-e08d646b5ff9
Content-Type: application/json

--- request body ---
{"handle":"qa-bc6ddd45098d","displayName":"QA bc6ddd45098d","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c949dda-4d54-41ac-9daf-e08d646b5ff9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Location: /v1/accounts/qa-bc6ddd45098d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21993bdd-cdcf-490c-be1b-37606279ee1f","handle":"qa-bc6ddd45098d","displayName":"QA bc6ddd45098d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.082268257Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d39e309a-0b13-4632-8795-cedc2518ba71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d39e309a-0b13-4632-8795-cedc2518ba71
Content-Type: application/json

--- request body ---
{"handle":"qa-101422c195dc","displayName":"QA 101422c195dc","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d39e309a-0b13-4632-8795-cedc2518ba71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Location: /v1/accounts/qa-101422c195dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a58253e8-8f7e-490b-b347-c3b590d06ed2","handle":"qa-101422c195dc","displayName":"QA 101422c195dc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.105408266Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de2650cd-aeac-4f06-ac50-0d88cdb25eaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de2650cd-aeac-4f06-ac50-0d88cdb25eaf
Content-Type: application/json

--- request body ---
{"handle":"qa-bc6ddd45098d","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-de2650cd-aeac-4f06-ac50-0d88cdb25eaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21993bdd-cdcf-490c-be1b-37606279ee1f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9b1958e3-9ce9-4519-87c6-f03148a255b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b1958e3-9ce9-4519-87c6-f03148a255b0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-101422c195dc","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b1958e3-9ce9-4519-87c6-f03148a255b0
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
Location: /v1/conversations/cnv_b13e8629-0260-4982-89a2-34d7116fc691
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b13e8629-0260-4982-89a2-34d7116fc691","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc6ddd45098d","qa-101422c195dc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.176497192Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4847c6a2-3cd1-4c0e-8dd5-71571fd6085b

--- request headers ---
Accept: application/json
X-Fault-Key: c3497a0b-e6c0-4d6d-962f-fa119ba906a7
X-Fault: unavailable-once
X-Correlation-Id: qa-4847c6a2-3cd1-4c0e-8dd5-71571fd6085b
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4847c6a2-3cd1-4c0e-8dd5-71571fd6085b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-4847c6a2-3cd1-4c0e-8dd5-71571fd6085b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-547e621d-5805-42f8-8f50-d853e0e9ecde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-547e621d-5805-42f8-8f50-d853e0e9ecde
Content-Type: application/json

--- request body ---
{"handle":"qa-101422c195dc","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-547e621d-5805-42f8-8f50-d853e0e9ecde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a58253e8-8f7e-490b-b347-c3b590d06ed2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-507332bd-9e26-459a-a2e4-a40fcb351146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-507332bd-9e26-459a-a2e4-a40fcb351146
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-507332bd-9e26-459a-a2e4-a40fcb351146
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
correlation: qa-5312e689-b772-4a06-b9d1-1a9cc3bdf92a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5312e689-b772-4a06-b9d1-1a9cc3bdf92a
Content-Type: application/json

--- request body ---
{"handle":"qa-101422c195dc","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5312e689-b772-4a06-b9d1-1a9cc3bdf92a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5312e689-b772-4a06-b9d1-1a9cc3bdf92a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1026888-5559-4b51-844f-eed6f35b23d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1026888-5559-4b51-844f-eed6f35b23d3
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1026888-5559-4b51-844f-eed6f35b23d3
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a8c146d0-d983-4974-8131-e8116bea4b5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8c146d0-d983-4974-8131-e8116bea4b5d
Content-Type: application/json

--- request body ---
{"handle":"qa-bc6ddd45098d","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8c146d0-d983-4974-8131-e8116bea4b5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8c146d0-d983-4974-8131-e8116bea4b5d"}
```
