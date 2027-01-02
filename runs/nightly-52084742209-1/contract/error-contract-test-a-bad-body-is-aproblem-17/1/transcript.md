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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-ef15eed4-1ac2-4373-aebc-564569df4433` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-d0ba9fd3-af7f-42f1-ae1b-08b7f97547ff` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-e6e7c16b-cf0b-464b-a976-a489adcf305d` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-54c54403-5010-48ea-a2ea-1ef958c6e5ee` |
| 5 | `POST /v1/credits/purchases` | 422 | 17 | `qa-ef07b700-87b4-49f3-b769-966c5384f8fb` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-63e42543-0c59-42b1-b7ce-27a153a7c2fd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-1ad92ffd-82f5-4647-84e2-f7b49bc05e76` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-bcf5d44a-b3e2-48dc-9215-18e5ed65c1ac` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0fb84181-ff74-481e-9e4c-43d74ea93737` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-77e43f99-7979-40ff-8613-2dcf6bf4efb4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef15eed4-1ac2-4373-aebc-564569df4433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef15eed4-1ac2-4373-aebc-564569df4433
Content-Type: application/json

--- request body ---
{"handle":"qa-c3ae583ba061","displayName":"QA c3ae583ba061","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef15eed4-1ac2-4373-aebc-564569df4433
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 8
Location: /v1/accounts/qa-c3ae583ba061
X-Served-Region: eu
Content-Length: 181

{"id":"acc_49dba907-4104-4427-a7bf-32b5dfcce589","handle":"qa-c3ae583ba061","displayName":"QA c3ae583ba061","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.639429785Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d0ba9fd3-af7f-42f1-ae1b-08b7f97547ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0ba9fd3-af7f-42f1-ae1b-08b7f97547ff
Content-Type: application/json

--- request body ---
{"handle":"qa-b2cc563d02bc","displayName":"QA b2cc563d02bc","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0ba9fd3-af7f-42f1-ae1b-08b7f97547ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 8
Location: /v1/accounts/qa-b2cc563d02bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5aaa49ac-8fdd-4766-aed1-85294edc31d9","handle":"qa-b2cc563d02bc","displayName":"QA b2cc563d02bc","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.661210659Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e6e7c16b-cf0b-464b-a976-a489adcf305d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6e7c16b-cf0b-464b-a976-a489adcf305d
Content-Type: application/json

--- request body ---
{"handle":"qa-c3ae583ba061","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6e7c16b-cf0b-464b-a976-a489adcf305d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_49dba907-4104-4427-a7bf-32b5dfcce589"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-54c54403-5010-48ea-a2ea-1ef958c6e5ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54c54403-5010-48ea-a2ea-1ef958c6e5ee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b2cc563d02bc","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-54c54403-5010-48ea-a2ea-1ef958c6e5ee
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
Location: /v1/conversations/cnv_8e3f2919-0287-4922-a23d-d51c387c42d7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8e3f2919-0287-4922-a23d-d51c387c42d7","subject":"Error contract","status":"open","region":"eu","participants":["qa-c3ae583ba061","qa-b2cc563d02bc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.700843585Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ef07b700-87b4-49f3-b769-966c5384f8fb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-56398052983a4aaea47c17b72748002a
X-Correlation-Id: qa-ef07b700-87b4-49f3-b769-966c5384f8fb
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef07b700-87b4-49f3-b769-966c5384f8fb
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-ef07b700-87b4-49f3-b769-966c5384f8fb","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-63e42543-0c59-42b1-b7ce-27a153a7c2fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63e42543-0c59-42b1-b7ce-27a153a7c2fd
Content-Type: application/json

--- request body ---
{"handle":"qa-b2cc563d02bc","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-63e42543-0c59-42b1-b7ce-27a153a7c2fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5aaa49ac-8fdd-4766-aed1-85294edc31d9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ad92ffd-82f5-4647-84e2-f7b49bc05e76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad92ffd-82f5-4647-84e2-f7b49bc05e76
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ad92ffd-82f5-4647-84e2-f7b49bc05e76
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
correlation: qa-bcf5d44a-b3e2-48dc-9215-18e5ed65c1ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf5d44a-b3e2-48dc-9215-18e5ed65c1ac
Content-Type: application/json

--- request body ---
{"handle":"qa-b2cc563d02bc","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcf5d44a-b3e2-48dc-9215-18e5ed65c1ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcf5d44a-b3e2-48dc-9215-18e5ed65c1ac"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0fb84181-ff74-481e-9e4c-43d74ea93737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fb84181-ff74-481e-9e4c-43d74ea93737
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0fb84181-ff74-481e-9e4c-43d74ea93737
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
correlation: qa-77e43f99-7979-40ff-8613-2dcf6bf4efb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77e43f99-7979-40ff-8613-2dcf6bf4efb4
Content-Type: application/json

--- request body ---
{"handle":"qa-c3ae583ba061","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77e43f99-7979-40ff-8613-2dcf6bf4efb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77e43f99-7979-40ff-8613-2dcf6bf4efb4"}
```
