# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-a3e80877-a780-422d-a240-631dd2982856` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-d1cf1d49-b5dc-45d1-81e9-78e9899bd098` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-6b927ecb-5f34-4341-9747-bc638eea1ea9` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-0e0a05ab-28ab-4939-8fac-cc994c0edcfc` |
| 5 | `POST /v1/credits/purchases` | 400 | 20 | `qa-cdf5818a-e7c4-4255-ba6f-fd9e4fb24a49` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-0331d3f6-c14a-47f8-9e20-74ee0ec77fcb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-fa20bd62-f0a6-42f7-9120-d1043f92286e` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-8835f4e8-4957-4ea0-b8a0-2a1311eed041` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-61ab0139-0269-4d57-b080-0c37f4195d6f` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-9d9ae02c-52ce-4014-b5af-d89ca05bf3c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a3e80877-a780-422d-a240-631dd2982856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3e80877-a780-422d-a240-631dd2982856
Content-Type: application/json

--- request body ---
{"handle":"qa-cee2c7303159","displayName":"QA cee2c7303159","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3e80877-a780-422d-a240-631dd2982856
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 8
Location: /v1/accounts/qa-cee2c7303159
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c9f9927-71df-44a3-a772-91a9f4686733","handle":"qa-cee2c7303159","displayName":"QA cee2c7303159","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.418657107Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d1cf1d49-b5dc-45d1-81e9-78e9899bd098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1cf1d49-b5dc-45d1-81e9-78e9899bd098
Content-Type: application/json

--- request body ---
{"handle":"qa-f371c305e35b","displayName":"QA f371c305e35b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1cf1d49-b5dc-45d1-81e9-78e9899bd098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 8
Location: /v1/accounts/qa-f371c305e35b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa971612-9f12-408c-b4ed-c3159cd6f0ff","handle":"qa-f371c305e35b","displayName":"QA f371c305e35b","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.430613631Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6b927ecb-5f34-4341-9747-bc638eea1ea9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b927ecb-5f34-4341-9747-bc638eea1ea9
Content-Type: application/json

--- request body ---
{"handle":"qa-cee2c7303159","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b927ecb-5f34-4341-9747-bc638eea1ea9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c9f9927-71df-44a3-a772-91a9f4686733"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0e0a05ab-28ab-4939-8fac-cc994c0edcfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e0a05ab-28ab-4939-8fac-cc994c0edcfc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f371c305e35b","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e0a05ab-28ab-4939-8fac-cc994c0edcfc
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
Location: /v1/conversations/cnv_89ecce7a-7dbf-495c-a136-fd2c065a6972
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_89ecce7a-7dbf-495c-a136-fd2c065a6972","subject":"Error contract","status":"open","region":"eu","participants":["qa-cee2c7303159","qa-f371c305e35b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.490858953Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cdf5818a-e7c4-4255-ba6f-fd9e4fb24a49

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2c3716aff5e54fef990f5c6c04d9e637
X-Correlation-Id: qa-cdf5818a-e7c4-4255-ba6f-fd9e4fb24a49
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdf5818a-e7c4-4255-ba6f-fd9e4fb24a49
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-cdf5818a-e7c4-4255-ba6f-fd9e4fb24a49"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0331d3f6-c14a-47f8-9e20-74ee0ec77fcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0331d3f6-c14a-47f8-9e20-74ee0ec77fcb
Content-Type: application/json

--- request body ---
{"handle":"qa-f371c305e35b","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0331d3f6-c14a-47f8-9e20-74ee0ec77fcb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa971612-9f12-408c-b4ed-c3159cd6f0ff"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa20bd62-f0a6-42f7-9120-d1043f92286e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa20bd62-f0a6-42f7-9120-d1043f92286e
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa20bd62-f0a6-42f7-9120-d1043f92286e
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
correlation: qa-8835f4e8-4957-4ea0-b8a0-2a1311eed041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8835f4e8-4957-4ea0-b8a0-2a1311eed041
Content-Type: application/json

--- request body ---
{"handle":"qa-f371c305e35b","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8835f4e8-4957-4ea0-b8a0-2a1311eed041
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8835f4e8-4957-4ea0-b8a0-2a1311eed041"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61ab0139-0269-4d57-b080-0c37f4195d6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61ab0139-0269-4d57-b080-0c37f4195d6f
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61ab0139-0269-4d57-b080-0c37f4195d6f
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
correlation: qa-9d9ae02c-52ce-4014-b5af-d89ca05bf3c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d9ae02c-52ce-4014-b5af-d89ca05bf3c0
Content-Type: application/json

--- request body ---
{"handle":"qa-cee2c7303159","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d9ae02c-52ce-4014-b5af-d89ca05bf3c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d9ae02c-52ce-4014-b5af-d89ca05bf3c0"}
```
