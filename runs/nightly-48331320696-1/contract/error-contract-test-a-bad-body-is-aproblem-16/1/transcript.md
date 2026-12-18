# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-0cfac615-3ee3-45ab-89be-1b4bcb46bbb1` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-a148e166-7d87-4b47-9cbd-44398a9e8f31` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-7917428e-7c4a-4638-ae4e-c03ccfdaaba1` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-16974aa3-93e0-47ee-9475-b50f57944b8a` |
| 5 | `POST /v1/credits/purchases` | 415 | 12 | `qa-5537e070-51d7-436d-887a-0d0bbbd11177` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-2645a836-2672-46c8-8ae8-a8afc7f5602c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a4a787ca-a362-44b9-96af-25acb0c4f0a8` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-ce6b155e-6e35-4b81-8a18-a960319488b5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-f574fd96-ad5b-471b-b84f-033dc1010282` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-c7dec3cf-e52b-4036-961b-8afb9209d5b2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0cfac615-3ee3-45ab-89be-1b4bcb46bbb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cfac615-3ee3-45ab-89be-1b4bcb46bbb1
Content-Type: application/json

--- request body ---
{"handle":"qa-936762262399","displayName":"QA 936762262399","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cfac615-3ee3-45ab-89be-1b4bcb46bbb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Location: /v1/accounts/qa-936762262399
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56b4495f-a5f6-47da-afbd-07703bef2f8a","handle":"qa-936762262399","displayName":"QA 936762262399","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.492336712Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a148e166-7d87-4b47-9cbd-44398a9e8f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a148e166-7d87-4b47-9cbd-44398a9e8f31
Content-Type: application/json

--- request body ---
{"handle":"qa-6987fcc0abcf","displayName":"QA 6987fcc0abcf","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a148e166-7d87-4b47-9cbd-44398a9e8f31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-6987fcc0abcf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92a62cab-cfba-4e25-bb18-b1d934fa241a","handle":"qa-6987fcc0abcf","displayName":"QA 6987fcc0abcf","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.516052842Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7917428e-7c4a-4638-ae4e-c03ccfdaaba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7917428e-7c4a-4638-ae4e-c03ccfdaaba1
Content-Type: application/json

--- request body ---
{"handle":"qa-936762262399","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7917428e-7c4a-4638-ae4e-c03ccfdaaba1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56b4495f-a5f6-47da-afbd-07703bef2f8a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-16974aa3-93e0-47ee-9475-b50f57944b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16974aa3-93e0-47ee-9475-b50f57944b8a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6987fcc0abcf","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-16974aa3-93e0-47ee-9475-b50f57944b8a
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
Location: /v1/conversations/cnv_b0e2f04c-bea2-4983-86ec-85b4c1f06131
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b0e2f04c-bea2-4983-86ec-85b4c1f06131","subject":"Error contract","status":"open","region":"eu","participants":["qa-936762262399","qa-6987fcc0abcf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.546751212Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5537e070-51d7-436d-887a-0d0bbbd11177

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6fac27f44429457d828008d6603babe7
X-Correlation-Id: qa-5537e070-51d7-436d-887a-0d0bbbd11177
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5537e070-51d7-436d-887a-0d0bbbd11177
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-5537e070-51d7-436d-887a-0d0bbbd11177"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2645a836-2672-46c8-8ae8-a8afc7f5602c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2645a836-2672-46c8-8ae8-a8afc7f5602c
Content-Type: application/json

--- request body ---
{"handle":"qa-6987fcc0abcf","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2645a836-2672-46c8-8ae8-a8afc7f5602c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92a62cab-cfba-4e25-bb18-b1d934fa241a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4a787ca-a362-44b9-96af-25acb0c4f0a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4a787ca-a362-44b9-96af-25acb0c4f0a8
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4a787ca-a362-44b9-96af-25acb0c4f0a8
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
correlation: qa-ce6b155e-6e35-4b81-8a18-a960319488b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce6b155e-6e35-4b81-8a18-a960319488b5
Content-Type: application/json

--- request body ---
{"handle":"qa-6987fcc0abcf","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce6b155e-6e35-4b81-8a18-a960319488b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce6b155e-6e35-4b81-8a18-a960319488b5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f574fd96-ad5b-471b-b84f-033dc1010282

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f574fd96-ad5b-471b-b84f-033dc1010282
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f574fd96-ad5b-471b-b84f-033dc1010282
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
correlation: qa-c7dec3cf-e52b-4036-961b-8afb9209d5b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7dec3cf-e52b-4036-961b-8afb9209d5b2
Content-Type: application/json

--- request body ---
{"handle":"qa-936762262399","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7dec3cf-e52b-4036-961b-8afb9209d5b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c7dec3cf-e52b-4036-961b-8afb9209d5b2"}
```
