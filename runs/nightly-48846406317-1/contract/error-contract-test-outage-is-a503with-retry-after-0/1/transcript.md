# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-5461fc83-267a-4d95-8d4d-cbcf7a8fe450` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-fcfb9463-34db-4cdb-b2d6-b5da69cfda1e` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-9d3a293b-67a3-4de6-a578-b7c14ce7ad43` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-b220def8-2901-49e8-ba24-dc2fb4b530b1` |
| 5 | `POST /v1/auth/token` | 503 | 28 | `qa-453ad2b7-c1d2-44f8-a177-bbcdee6aeefb` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-13ec7c6b-15c1-42e3-8419-3771cd043ecf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-497b4893-3519-4bc4-b74c-8f95c01fc385` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-634a6c28-e406-40ab-89d2-bb809b5b3372` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-9456d510-ae77-4941-adc4-bc0af5d643ca` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-ceb557bc-dddd-437d-911d-5f4ec64cc2a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5461fc83-267a-4d95-8d4d-cbcf7a8fe450

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5461fc83-267a-4d95-8d4d-cbcf7a8fe450
Content-Type: application/json

--- request body ---
{"handle":"qa-0e206ba2c2c5","displayName":"QA 0e206ba2c2c5","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5461fc83-267a-4d95-8d4d-cbcf7a8fe450
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-0e206ba2c2c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b192cc4-91ed-4fdc-a0ea-b4ac54114924","handle":"qa-0e206ba2c2c5","displayName":"QA 0e206ba2c2c5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.732495959Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fcfb9463-34db-4cdb-b2d6-b5da69cfda1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcfb9463-34db-4cdb-b2d6-b5da69cfda1e
Content-Type: application/json

--- request body ---
{"handle":"qa-331ec79d3834","displayName":"QA 331ec79d3834","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcfb9463-34db-4cdb-b2d6-b5da69cfda1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-331ec79d3834
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4cad3da-de5f-4991-b79b-ec60edfe386c","handle":"qa-331ec79d3834","displayName":"QA 331ec79d3834","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.795247765Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d3a293b-67a3-4de6-a578-b7c14ce7ad43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d3a293b-67a3-4de6-a578-b7c14ce7ad43
Content-Type: application/json

--- request body ---
{"handle":"qa-0e206ba2c2c5","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d3a293b-67a3-4de6-a578-b7c14ce7ad43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b192cc4-91ed-4fdc-a0ea-b4ac54114924"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b220def8-2901-49e8-ba24-dc2fb4b530b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b220def8-2901-49e8-ba24-dc2fb4b530b1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-331ec79d3834","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b220def8-2901-49e8-ba24-dc2fb4b530b1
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
Location: /v1/conversations/cnv_ddb70914-68f3-4ac9-a10c-04e520cf75a1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ddb70914-68f3-4ac9-a10c-04e520cf75a1","subject":"Error contract","status":"open","region":"eu","participants":["qa-0e206ba2c2c5","qa-331ec79d3834"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.928302181Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-453ad2b7-c1d2-44f8-a177-bbcdee6aeefb

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 45756017-861b-4803-b833-99d156a52474
X-Correlation-Id: qa-453ad2b7-c1d2-44f8-a177-bbcdee6aeefb
Content-Type: application/json

--- request body ---
{"handle":"qa-0e206ba2c2c5","password":"****"}

--- response: 503 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-453ad2b7-c1d2-44f8-a177-bbcdee6aeefb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-453ad2b7-c1d2-44f8-a177-bbcdee6aeefb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-13ec7c6b-15c1-42e3-8419-3771cd043ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13ec7c6b-15c1-42e3-8419-3771cd043ecf
Content-Type: application/json

--- request body ---
{"handle":"qa-331ec79d3834","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-13ec7c6b-15c1-42e3-8419-3771cd043ecf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4cad3da-de5f-4991-b79b-ec60edfe386c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-497b4893-3519-4bc4-b74c-8f95c01fc385

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-497b4893-3519-4bc4-b74c-8f95c01fc385
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-497b4893-3519-4bc4-b74c-8f95c01fc385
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
correlation: qa-634a6c28-e406-40ab-89d2-bb809b5b3372

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-634a6c28-e406-40ab-89d2-bb809b5b3372
Content-Type: application/json

--- request body ---
{"handle":"qa-331ec79d3834","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-634a6c28-e406-40ab-89d2-bb809b5b3372
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-634a6c28-e406-40ab-89d2-bb809b5b3372"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9456d510-ae77-4941-adc4-bc0af5d643ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9456d510-ae77-4941-adc4-bc0af5d643ca
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9456d510-ae77-4941-adc4-bc0af5d643ca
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ceb557bc-dddd-437d-911d-5f4ec64cc2a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb557bc-dddd-437d-911d-5f4ec64cc2a4
Content-Type: application/json

--- request body ---
{"handle":"qa-0e206ba2c2c5","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceb557bc-dddd-437d-911d-5f4ec64cc2a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ceb557bc-dddd-437d-911d-5f4ec64cc2a4"}
```
