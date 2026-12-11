# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-427b3f08-521b-40cd-a26b-dd6f820c1b9a` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-90ce93d2-e43c-4e47-a083-41749e5b71f1` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-0bfa8ab0-e408-4bfd-b991-cd63075ac784` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-1b5ee841-5b11-4afd-bda7-fc596c506bc3` |
| 5 | `POST /v1/conversations` | 422 | 26 | `qa-52df8118-380a-42c7-907b-e122c7ea42af` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-51a5bfa2-31b1-4383-812a-13c2f9dfce37` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-3cc0444c-8503-4da1-aea2-7a716a9fa0b1` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-208dc1a8-20d1-4ef4-84de-42ec2c33daaf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a08345a4-2876-45fd-9cca-d22408c686d0` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-7ce7b3e4-6008-4fcd-b5d6-7ab807692138` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-427b3f08-521b-40cd-a26b-dd6f820c1b9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-427b3f08-521b-40cd-a26b-dd6f820c1b9a
Content-Type: application/json

--- request body ---
{"handle":"qa-9b1d97ed64c1","displayName":"QA 9b1d97ed64c1","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-427b3f08-521b-40cd-a26b-dd6f820c1b9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Location: /v1/accounts/qa-9b1d97ed64c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_09d47f10-5b4a-484d-adc3-5bdf9a6f8bd1","handle":"qa-9b1d97ed64c1","displayName":"QA 9b1d97ed64c1","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.830648602Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-90ce93d2-e43c-4e47-a083-41749e5b71f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90ce93d2-e43c-4e47-a083-41749e5b71f1
Content-Type: application/json

--- request body ---
{"handle":"qa-0d91871ece66","displayName":"QA 0d91871ece66","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-90ce93d2-e43c-4e47-a083-41749e5b71f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Location: /v1/accounts/qa-0d91871ece66
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b04930a8-323f-4e67-b835-b6e3d48dec22","handle":"qa-0d91871ece66","displayName":"QA 0d91871ece66","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.863155391Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0bfa8ab0-e408-4bfd-b991-cd63075ac784

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bfa8ab0-e408-4bfd-b991-cd63075ac784
Content-Type: application/json

--- request body ---
{"handle":"qa-9b1d97ed64c1","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bfa8ab0-e408-4bfd-b991-cd63075ac784
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_09d47f10-5b4a-484d-adc3-5bdf9a6f8bd1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1b5ee841-5b11-4afd-bda7-fc596c506bc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b5ee841-5b11-4afd-bda7-fc596c506bc3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d91871ece66","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b5ee841-5b11-4afd-bda7-fc596c506bc3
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
Location: /v1/conversations/cnv_0a984a0b-97cd-4313-8012-385635c9ac97
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0a984a0b-97cd-4313-8012-385635c9ac97","subject":"Error contract","status":"open","region":"eu","participants":["qa-9b1d97ed64c1","qa-0d91871ece66"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.932446232Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-52df8118-380a-42c7-907b-e122c7ea42af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52df8118-380a-42c7-907b-e122c7ea42af
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d91871ece66","subject":" ","message":"Hi"}

--- response: 422 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52df8118-380a-42c7-907b-e122c7ea42af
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-52df8118-380a-42c7-907b-e122c7ea42af","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-51a5bfa2-31b1-4383-812a-13c2f9dfce37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51a5bfa2-31b1-4383-812a-13c2f9dfce37
Content-Type: application/json

--- request body ---
{"handle":"qa-0d91871ece66","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-51a5bfa2-31b1-4383-812a-13c2f9dfce37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b04930a8-323f-4e67-b835-b6e3d48dec22"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3cc0444c-8503-4da1-aea2-7a716a9fa0b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc0444c-8503-4da1-aea2-7a716a9fa0b1
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3cc0444c-8503-4da1-aea2-7a716a9fa0b1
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
correlation: qa-208dc1a8-20d1-4ef4-84de-42ec2c33daaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-208dc1a8-20d1-4ef4-84de-42ec2c33daaf
Content-Type: application/json

--- request body ---
{"handle":"qa-0d91871ece66","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-208dc1a8-20d1-4ef4-84de-42ec2c33daaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-208dc1a8-20d1-4ef4-84de-42ec2c33daaf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a08345a4-2876-45fd-9cca-d22408c686d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a08345a4-2876-45fd-9cca-d22408c686d0
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a08345a4-2876-45fd-9cca-d22408c686d0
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
correlation: qa-7ce7b3e4-6008-4fcd-b5d6-7ab807692138

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ce7b3e4-6008-4fcd-b5d6-7ab807692138
Content-Type: application/json

--- request body ---
{"handle":"qa-9b1d97ed64c1","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ce7b3e4-6008-4fcd-b5d6-7ab807692138
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ce7b3e4-6008-4fcd-b5d6-7ab807692138"}
```
