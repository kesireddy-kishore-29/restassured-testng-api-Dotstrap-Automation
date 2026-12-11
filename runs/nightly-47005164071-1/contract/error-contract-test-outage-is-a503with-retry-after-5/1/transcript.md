# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-af17cd9e-be4f-4f14-a7b5-c719e646c4f4` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-5c3133af-77f7-4fe1-84af-99fac15caf4c` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-d79de491-4db6-4658-84df-508856914580` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-288004ed-a1c8-49a8-9544-9575f6552904` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 11 | `qa-ebf5fa46-c19f-4963-b811-0d1dedea8b63` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-cf0eb743-c095-42dc-b051-eace1d9211df` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-001977a7-1132-4c8e-9c66-c9a86ebc74f6` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-5f540c77-47ec-446e-a800-072b7aa57c10` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-8417ccd3-fe30-4f31-b5cd-1687a669baef` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-86fec175-fc37-4491-b4fb-ce309ec63a2f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-af17cd9e-be4f-4f14-a7b5-c719e646c4f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af17cd9e-be4f-4f14-a7b5-c719e646c4f4
Content-Type: application/json

--- request body ---
{"handle":"qa-dd1ef0e22c2e","displayName":"QA dd1ef0e22c2e","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-af17cd9e-be4f-4f14-a7b5-c719e646c4f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 9
Location: /v1/accounts/qa-dd1ef0e22c2e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5877b781-5e7f-4ffa-992e-28662b33fa54","handle":"qa-dd1ef0e22c2e","displayName":"QA dd1ef0e22c2e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.025965978Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5c3133af-77f7-4fe1-84af-99fac15caf4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c3133af-77f7-4fe1-84af-99fac15caf4c
Content-Type: application/json

--- request body ---
{"handle":"qa-549ae15d6da8","displayName":"QA 549ae15d6da8","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c3133af-77f7-4fe1-84af-99fac15caf4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 9
Location: /v1/accounts/qa-549ae15d6da8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0f35037-1896-4f62-8300-7d1cf4d14a2c","handle":"qa-549ae15d6da8","displayName":"QA 549ae15d6da8","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.080072335Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d79de491-4db6-4658-84df-508856914580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d79de491-4db6-4658-84df-508856914580
Content-Type: application/json

--- request body ---
{"handle":"qa-dd1ef0e22c2e","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d79de491-4db6-4658-84df-508856914580
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5877b781-5e7f-4ffa-992e-28662b33fa54"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-288004ed-a1c8-49a8-9544-9575f6552904

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-288004ed-a1c8-49a8-9544-9575f6552904
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-549ae15d6da8","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-288004ed-a1c8-49a8-9544-9575f6552904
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
Location: /v1/conversations/cnv_bd9b79e6-7630-44c8-8713-2edba378517c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd9b79e6-7630-44c8-8713-2edba378517c","subject":"Error contract","status":"open","region":"eu","participants":["qa-dd1ef0e22c2e","qa-549ae15d6da8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.156626522Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-dd1ef0e22c2e
correlation: qa-ebf5fa46-c19f-4963-b811-0d1dedea8b63

--- request headers ---
Accept: application/json
X-Fault-Key: 677d926a-e0fb-498b-afc8-2737a49f1279
X-Fault: unavailable-once
X-Correlation-Id: qa-ebf5fa46-c19f-4963-b811-0d1dedea8b63
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ebf5fa46-c19f-4963-b811-0d1dedea8b63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-dd1ef0e22c2e","correlationId":"qa-ebf5fa46-c19f-4963-b811-0d1dedea8b63"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cf0eb743-c095-42dc-b051-eace1d9211df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf0eb743-c095-42dc-b051-eace1d9211df
Content-Type: application/json

--- request body ---
{"handle":"qa-549ae15d6da8","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf0eb743-c095-42dc-b051-eace1d9211df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0f35037-1896-4f62-8300-7d1cf4d14a2c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-001977a7-1132-4c8e-9c66-c9a86ebc74f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-001977a7-1132-4c8e-9c66-c9a86ebc74f6
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-001977a7-1132-4c8e-9c66-c9a86ebc74f6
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
correlation: qa-5f540c77-47ec-446e-a800-072b7aa57c10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f540c77-47ec-446e-a800-072b7aa57c10
Content-Type: application/json

--- request body ---
{"handle":"qa-549ae15d6da8","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f540c77-47ec-446e-a800-072b7aa57c10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5f540c77-47ec-446e-a800-072b7aa57c10"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8417ccd3-fe30-4f31-b5cd-1687a669baef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8417ccd3-fe30-4f31-b5cd-1687a669baef
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8417ccd3-fe30-4f31-b5cd-1687a669baef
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
correlation: qa-86fec175-fc37-4491-b4fb-ce309ec63a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86fec175-fc37-4491-b4fb-ce309ec63a2f
Content-Type: application/json

--- request body ---
{"handle":"qa-dd1ef0e22c2e","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86fec175-fc37-4491-b4fb-ce309ec63a2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86fec175-fc37-4491-b4fb-ce309ec63a2f"}
```
