# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-5b856a1e-f2a7-473e-a3bc-159a84ffed9a` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-4112ea10-c172-4903-9ecd-e3ba92a8ec76` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-10b87070-ecf5-46d0-8a6d-7df052d8c1d2` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-4f654179-f181-4a10-bfb5-3b2ead989915` |
| 5 | `POST /v1/credits/purchases` | 503 | 13 | `qa-078a0534-bf44-4703-831a-5ef5af034232` |
| 6 | `POST /v1/auth/token` | 200 | 72 | `qa-ce084a79-1c9f-4e8e-b022-4019171de2c5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-bb2e09ca-f325-4717-9084-dcfd3fce622e` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-1b880b89-328e-4593-8e26-9b458177d98d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-cdf7057c-16d8-416a-b9ca-e54bd0b470f7` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-55024683-da02-4b2c-aedb-b42de8f300ef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5b856a1e-f2a7-473e-a3bc-159a84ffed9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b856a1e-f2a7-473e-a3bc-159a84ffed9a
Content-Type: application/json

--- request body ---
{"handle":"qa-642ce2f05fdb","displayName":"QA 642ce2f05fdb","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b856a1e-f2a7-473e-a3bc-159a84ffed9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Location: /v1/accounts/qa-642ce2f05fdb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7161cbf9-b190-473e-a1cd-6262ed5cd117","handle":"qa-642ce2f05fdb","displayName":"QA 642ce2f05fdb","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.288943546Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4112ea10-c172-4903-9ecd-e3ba92a8ec76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4112ea10-c172-4903-9ecd-e3ba92a8ec76
Content-Type: application/json

--- request body ---
{"handle":"qa-ad5d6474e44f","displayName":"QA ad5d6474e44f","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4112ea10-c172-4903-9ecd-e3ba92a8ec76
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
Location: /v1/accounts/qa-ad5d6474e44f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9bac9d9-38a2-45e9-a1cb-e2110b6e6442","handle":"qa-ad5d6474e44f","displayName":"QA ad5d6474e44f","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.343692493Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-10b87070-ecf5-46d0-8a6d-7df052d8c1d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10b87070-ecf5-46d0-8a6d-7df052d8c1d2
Content-Type: application/json

--- request body ---
{"handle":"qa-642ce2f05fdb","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-10b87070-ecf5-46d0-8a6d-7df052d8c1d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7161cbf9-b190-473e-a1cd-6262ed5cd117"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4f654179-f181-4a10-bfb5-3b2ead989915

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f654179-f181-4a10-bfb5-3b2ead989915
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ad5d6474e44f","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f654179-f181-4a10-bfb5-3b2ead989915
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
Location: /v1/conversations/cnv_6b663d2f-e87c-4b11-8f77-9577dbf44df3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6b663d2f-e87c-4b11-8f77-9577dbf44df3","subject":"Error contract","status":"open","region":"eu","participants":["qa-642ce2f05fdb","qa-ad5d6474e44f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.445085429Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-078a0534-bf44-4703-831a-5ef5af034232

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
Idempotency-Key: qa-1561b1ade42742e2a6a6526c465c78aa
X-Fault-Key: ecd8999d-c4a2-49ad-881e-2dc686a35bba
X-Correlation-Id: qa-078a0534-bf44-4703-831a-5ef5af034232
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-078a0534-bf44-4703-831a-5ef5af034232
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-078a0534-bf44-4703-831a-5ef5af034232"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ce084a79-1c9f-4e8e-b022-4019171de2c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce084a79-1c9f-4e8e-b022-4019171de2c5
Content-Type: application/json

--- request body ---
{"handle":"qa-ad5d6474e44f","password":"****"}

--- response: 200 in 72 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce084a79-1c9f-4e8e-b022-4019171de2c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9bac9d9-38a2-45e9-a1cb-e2110b6e6442"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb2e09ca-f325-4717-9084-dcfd3fce622e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb2e09ca-f325-4717-9084-dcfd3fce622e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb2e09ca-f325-4717-9084-dcfd3fce622e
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
correlation: qa-1b880b89-328e-4593-8e26-9b458177d98d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b880b89-328e-4593-8e26-9b458177d98d
Content-Type: application/json

--- request body ---
{"handle":"qa-ad5d6474e44f","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b880b89-328e-4593-8e26-9b458177d98d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b880b89-328e-4593-8e26-9b458177d98d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cdf7057c-16d8-416a-b9ca-e54bd0b470f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdf7057c-16d8-416a-b9ca-e54bd0b470f7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cdf7057c-16d8-416a-b9ca-e54bd0b470f7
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
correlation: qa-55024683-da02-4b2c-aedb-b42de8f300ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55024683-da02-4b2c-aedb-b42de8f300ef
Content-Type: application/json

--- request body ---
{"handle":"qa-642ce2f05fdb","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55024683-da02-4b2c-aedb-b42de8f300ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55024683-da02-4b2c-aedb-b42de8f300ef"}
```
