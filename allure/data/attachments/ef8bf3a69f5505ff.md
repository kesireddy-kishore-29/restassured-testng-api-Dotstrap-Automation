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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-c4e85fb8-3e7c-443d-af0c-ef29fffadc73` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-c7aa59ef-b0ac-4308-9625-e66356ae2a30` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-171ca0b4-99fe-45ec-8b74-5447795d0c2e` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-4503705a-74a6-48be-840e-df4945386d31` |
| 5 | `POST /v1/credits/purchases` | 503 | 11 | `qa-dfe8fe77-d988-4dcb-b98e-e1eee8abdae3` |
| 6 | `POST /v1/auth/token` | 200 | 61 | `qa-f90be0e4-7933-482c-acf4-5fb92f10abc8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-8b562029-a1f2-40db-9951-707625122648` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-f63ed128-28f1-4226-a98c-f1259ce0f633` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-8d1ff88e-820f-4861-a18d-78a79f2597c3` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-50070841-d560-448a-b29c-072c9acdea30` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c4e85fb8-3e7c-443d-af0c-ef29fffadc73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4e85fb8-3e7c-443d-af0c-ef29fffadc73
Content-Type: application/json

--- request body ---
{"handle":"qa-ad1bc2b42c70","displayName":"QA ad1bc2b42c70","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4e85fb8-3e7c-443d-af0c-ef29fffadc73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Location: /v1/accounts/qa-ad1bc2b42c70
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7ef9654-8577-4b33-85e1-f385a4b50f09","handle":"qa-ad1bc2b42c70","displayName":"QA ad1bc2b42c70","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.679465987Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c7aa59ef-b0ac-4308-9625-e66356ae2a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7aa59ef-b0ac-4308-9625-e66356ae2a30
Content-Type: application/json

--- request body ---
{"handle":"qa-6be8450940ae","displayName":"QA 6be8450940ae","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7aa59ef-b0ac-4308-9625-e66356ae2a30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Location: /v1/accounts/qa-6be8450940ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c77bfaf1-52b2-4dbb-a612-93aabde17e46","handle":"qa-6be8450940ae","displayName":"QA 6be8450940ae","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.713318216Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-171ca0b4-99fe-45ec-8b74-5447795d0c2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171ca0b4-99fe-45ec-8b74-5447795d0c2e
Content-Type: application/json

--- request body ---
{"handle":"qa-ad1bc2b42c70","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-171ca0b4-99fe-45ec-8b74-5447795d0c2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7ef9654-8577-4b33-85e1-f385a4b50f09"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4503705a-74a6-48be-840e-df4945386d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4503705a-74a6-48be-840e-df4945386d31
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6be8450940ae","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4503705a-74a6-48be-840e-df4945386d31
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
Location: /v1/conversations/cnv_f6769637-12e0-41d6-b77e-ba9accc481de
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f6769637-12e0-41d6-b77e-ba9accc481de","subject":"Error contract","status":"open","region":"eu","participants":["qa-ad1bc2b42c70","qa-6be8450940ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.787432158Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dfe8fe77-d988-4dcb-b98e-e1eee8abdae3

--- request headers ---
Accept: application/json
X-Fault-Key: 45613eae-b0af-4f06-a8f0-c08505ab2ec9
X-Fault: unavailable-once
Idempotency-Key: qa-5ca31028c5ec443a9c1f65bd131f8d93
X-Correlation-Id: qa-dfe8fe77-d988-4dcb-b98e-e1eee8abdae3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfe8fe77-d988-4dcb-b98e-e1eee8abdae3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-dfe8fe77-d988-4dcb-b98e-e1eee8abdae3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f90be0e4-7933-482c-acf4-5fb92f10abc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f90be0e4-7933-482c-acf4-5fb92f10abc8
Content-Type: application/json

--- request body ---
{"handle":"qa-6be8450940ae","password":"****"}

--- response: 200 in 61 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f90be0e4-7933-482c-acf4-5fb92f10abc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c77bfaf1-52b2-4dbb-a612-93aabde17e46"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b562029-a1f2-40db-9951-707625122648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b562029-a1f2-40db-9951-707625122648
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b562029-a1f2-40db-9951-707625122648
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
correlation: qa-f63ed128-28f1-4226-a98c-f1259ce0f633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f63ed128-28f1-4226-a98c-f1259ce0f633
Content-Type: application/json

--- request body ---
{"handle":"qa-6be8450940ae","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f63ed128-28f1-4226-a98c-f1259ce0f633
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f63ed128-28f1-4226-a98c-f1259ce0f633"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d1ff88e-820f-4861-a18d-78a79f2597c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d1ff88e-820f-4861-a18d-78a79f2597c3
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d1ff88e-820f-4861-a18d-78a79f2597c3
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
correlation: qa-50070841-d560-448a-b29c-072c9acdea30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50070841-d560-448a-b29c-072c9acdea30
Content-Type: application/json

--- request body ---
{"handle":"qa-ad1bc2b42c70","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50070841-d560-448a-b29c-072c9acdea30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-50070841-d560-448a-b29c-072c9acdea30"}
```
