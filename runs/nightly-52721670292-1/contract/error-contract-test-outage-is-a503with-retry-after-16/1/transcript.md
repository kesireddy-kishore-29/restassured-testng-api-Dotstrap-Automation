# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-45919b12-9a46-44e9-89fa-6dc32272c135` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-772e5e4c-ae6a-41cf-ae8d-a3f5aca7c9af` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-ef64cf34-a04e-476c-8d4f-03bec5f11e5e` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-4de6f637-fa48-4011-a76b-d2f3a740cd73` |
| 5 | `GET /v1/admin/stats` | 503 | 13 | `qa-5b83d301-fb05-45c3-84c4-70e85f7356fe` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-01cec9dd-433c-441c-9950-c131151bddc5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-f065af10-ae53-44cc-bc15-354b5d92fd5a` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-695ff15e-4039-43ae-97df-4134dabcdea8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-07f4510e-8ca8-4501-be09-cb46d4ec9ad9` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-15f4aa08-5c27-42a4-9114-39b5edda43fa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-45919b12-9a46-44e9-89fa-6dc32272c135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45919b12-9a46-44e9-89fa-6dc32272c135
Content-Type: application/json

--- request body ---
{"handle":"qa-5588741fff46","displayName":"QA 5588741fff46","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-45919b12-9a46-44e9-89fa-6dc32272c135
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Location: /v1/accounts/qa-5588741fff46
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1efa6d43-6aeb-4856-9466-b6a1b051d10b","handle":"qa-5588741fff46","displayName":"QA 5588741fff46","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.388065726Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-772e5e4c-ae6a-41cf-ae8d-a3f5aca7c9af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-772e5e4c-ae6a-41cf-ae8d-a3f5aca7c9af
Content-Type: application/json

--- request body ---
{"handle":"qa-af7d447cfc19","displayName":"QA af7d447cfc19","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-772e5e4c-ae6a-41cf-ae8d-a3f5aca7c9af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Location: /v1/accounts/qa-af7d447cfc19
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2d226ac-01f3-4cdb-befc-0ea8a7a14aba","handle":"qa-af7d447cfc19","displayName":"QA af7d447cfc19","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.434252602Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ef64cf34-a04e-476c-8d4f-03bec5f11e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef64cf34-a04e-476c-8d4f-03bec5f11e5e
Content-Type: application/json

--- request body ---
{"handle":"qa-5588741fff46","password":"****"}

--- response: 200 in 31 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef64cf34-a04e-476c-8d4f-03bec5f11e5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1efa6d43-6aeb-4856-9466-b6a1b051d10b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4de6f637-fa48-4011-a76b-d2f3a740cd73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4de6f637-fa48-4011-a76b-d2f3a740cd73
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-af7d447cfc19","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4de6f637-fa48-4011-a76b-d2f3a740cd73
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
Location: /v1/conversations/cnv_2b1877b3-6898-4930-bb7a-7182eff69f5b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2b1877b3-6898-4930-bb7a-7182eff69f5b","subject":"Error contract","status":"open","region":"eu","participants":["qa-5588741fff46","qa-af7d447cfc19"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.492212552Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-5b83d301-fb05-45c3-84c4-70e85f7356fe

--- request headers ---
Accept: application/json
X-Fault-Key: e450f0d5-927b-4429-97b7-ef4f55982656
X-Fault: unavailable-once
X-Correlation-Id: qa-5b83d301-fb05-45c3-84c4-70e85f7356fe
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b83d301-fb05-45c3-84c4-70e85f7356fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-5b83d301-fb05-45c3-84c4-70e85f7356fe"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-01cec9dd-433c-441c-9950-c131151bddc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01cec9dd-433c-441c-9950-c131151bddc5
Content-Type: application/json

--- request body ---
{"handle":"qa-af7d447cfc19","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-01cec9dd-433c-441c-9950-c131151bddc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2d226ac-01f3-4cdb-befc-0ea8a7a14aba"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f065af10-ae53-44cc-bc15-354b5d92fd5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f065af10-ae53-44cc-bc15-354b5d92fd5a
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f065af10-ae53-44cc-bc15-354b5d92fd5a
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
correlation: qa-695ff15e-4039-43ae-97df-4134dabcdea8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-695ff15e-4039-43ae-97df-4134dabcdea8
Content-Type: application/json

--- request body ---
{"handle":"qa-af7d447cfc19","password":"****"}

--- response: 401 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-695ff15e-4039-43ae-97df-4134dabcdea8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-695ff15e-4039-43ae-97df-4134dabcdea8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07f4510e-8ca8-4501-be09-cb46d4ec9ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f4510e-8ca8-4501-be09-cb46d4ec9ad9
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07f4510e-8ca8-4501-be09-cb46d4ec9ad9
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
correlation: qa-15f4aa08-5c27-42a4-9114-39b5edda43fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15f4aa08-5c27-42a4-9114-39b5edda43fa
Content-Type: application/json

--- request body ---
{"handle":"qa-5588741fff46","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15f4aa08-5c27-42a4-9114-39b5edda43fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15f4aa08-5c27-42a4-9114-39b5edda43fa"}
```
