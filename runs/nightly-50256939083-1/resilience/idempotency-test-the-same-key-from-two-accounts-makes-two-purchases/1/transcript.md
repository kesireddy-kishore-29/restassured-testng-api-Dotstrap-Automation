# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 7 | `qa-bf138845-1980-468e-8fb4-4ea93270768a` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-14c3199a-dafa-460a-8bdc-37ca5d09fbdc` |
| 3 | `POST /v1/auth/token` | 200 | 7 | `qa-03886671-e836-4281-bf5a-fa0e2beab2eb` |
| 4 | `POST /v1/credits/purchases` | 201 | 5 | `qa-ed448d51-ab70-4470-96d0-5a73756056f6` |
| 5 | `POST /v1/auth/token` | 200 | 5 | `qa-decc7e3f-caf7-491c-ba32-5f200cecbed1` |
| 6 | `POST /v1/credits/purchases` | 201 | 4 | `qa-aa86a870-4ceb-4278-8719-890131bcebe1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-1a346b18-6ef6-4d17-9845-40789ddf5cdf` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-0f56d195-1f71-4181-a3e7-711014589fdc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-65d96aab-6a20-47d9-ac3b-ef8c6b3fa1c4` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-dd4c100a-127a-4add-9eab-593cd7bd5c01` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bf138845-1980-468e-8fb4-4ea93270768a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf138845-1980-468e-8fb4-4ea93270768a
Content-Type: application/json

--- request body ---
{"handle":"qa-f72bbcbf324d","displayName":"QA f72bbcbf324d","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf138845-1980-468e-8fb4-4ea93270768a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-f72bbcbf324d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3f4df64-0e6d-481d-ab76-b0cf74806f49","handle":"qa-f72bbcbf324d","displayName":"QA f72bbcbf324d","region":"eu","role":"user","createdAt":"2026-12-18T08:28:01.471979862Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-14c3199a-dafa-460a-8bdc-37ca5d09fbdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14c3199a-dafa-460a-8bdc-37ca5d09fbdc
Content-Type: application/json

--- request body ---
{"handle":"qa-bfc4e540cec2","displayName":"QA bfc4e540cec2","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-14c3199a-dafa-460a-8bdc-37ca5d09fbdc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-bfc4e540cec2
X-Served-Region: us
Content-Length: 181

{"id":"acc_36dee430-b8dc-4a0c-8ffa-63fb922dd866","handle":"qa-bfc4e540cec2","displayName":"QA bfc4e540cec2","region":"us","role":"user","createdAt":"2026-12-18T08:28:01.485164113Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-03886671-e836-4281-bf5a-fa0e2beab2eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03886671-e836-4281-bf5a-fa0e2beab2eb
Content-Type: application/json

--- request body ---
{"handle":"qa-f72bbcbf324d","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-03886671-e836-4281-bf5a-fa0e2beab2eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3f4df64-0e6d-481d-ab76-b0cf74806f49"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ed448d51-ab70-4470-96d0-5a73756056f6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-75bd27a2d202462991589517a79ca206
X-Correlation-Id: qa-ed448d51-ab70-4470-96d0-5a73756056f6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed448d51-ab70-4470-96d0-5a73756056f6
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
Location: /v1/credits/purchases/pur_aabce011-6a55-433d-87ff-21534eaaa3dd
Content-Length: 144

{"id":"pur_aabce011-6a55-433d-87ff-21534eaaa3dd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:01.511673409Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-decc7e3f-caf7-491c-ba32-5f200cecbed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-decc7e3f-caf7-491c-ba32-5f200cecbed1
Content-Type: application/json

--- request body ---
{"handle":"qa-bfc4e540cec2","password":"****"}

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-decc7e3f-caf7-491c-ba32-5f200cecbed1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_36dee430-b8dc-4a0c-8ffa-63fb922dd866"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-aa86a870-4ceb-4278-8719-890131bcebe1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-75bd27a2d202462991589517a79ca206
X-Correlation-Id: qa-aa86a870-4ceb-4278-8719-890131bcebe1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa86a870-4ceb-4278-8719-890131bcebe1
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_fd622869-c2ea-49a7-936e-b9683df41e07
Content-Length: 144

{"id":"pur_fd622869-c2ea-49a7-936e-b9683df41e07","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:01.528755777Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a346b18-6ef6-4d17-9845-40789ddf5cdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a346b18-6ef6-4d17-9845-40789ddf5cdf
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a346b18-6ef6-4d17-9845-40789ddf5cdf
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-0f56d195-1f71-4181-a3e7-711014589fdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f56d195-1f71-4181-a3e7-711014589fdc
Content-Type: application/json

--- request body ---
{"handle":"qa-bfc4e540cec2","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f56d195-1f71-4181-a3e7-711014589fdc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f56d195-1f71-4181-a3e7-711014589fdc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65d96aab-6a20-47d9-ac3b-ef8c6b3fa1c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65d96aab-6a20-47d9-ac3b-ef8c6b3fa1c4
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65d96aab-6a20-47d9-ac3b-ef8c6b3fa1c4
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
correlation: qa-dd4c100a-127a-4add-9eab-593cd7bd5c01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd4c100a-127a-4add-9eab-593cd7bd5c01
Content-Type: application/json

--- request body ---
{"handle":"qa-f72bbcbf324d","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd4c100a-127a-4add-9eab-593cd7bd5c01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd4c100a-127a-4add-9eab-593cd7bd5c01"}
```
