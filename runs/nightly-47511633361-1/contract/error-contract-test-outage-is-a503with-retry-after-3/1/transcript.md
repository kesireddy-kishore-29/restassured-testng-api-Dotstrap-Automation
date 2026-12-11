# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-cbbcb7c2-e361-42fb-b2e8-3f3b65767460` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-4fb69eb9-1cdd-4d07-afee-4ff9e5ff28a3` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-60bf6495-f768-4c60-a063-fd946fbab8af` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-9e6bc5ef-e16a-4b2a-9209-9b079c69c525` |
| 5 | `PATCH /v1/accounts/me` | 503 | 24 | `qa-0b3fa273-d099-4b56-8e73-e680cafe9400` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-3d69ddb4-55f0-492c-8321-ec7c5b5bc772` |
| 7 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-a18e4ff9-7bc8-4fb9-9ed3-fbb3fc52450e` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-c51a1b23-118f-4219-9cab-fb89bcda699f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-284bbde1-b183-4158-b01d-713edda204a0` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-61092e60-541d-4bad-8664-a1f509e3ef07` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbbcb7c2-e361-42fb-b2e8-3f3b65767460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbbcb7c2-e361-42fb-b2e8-3f3b65767460
Content-Type: application/json

--- request body ---
{"handle":"qa-d5d8a787d6a1","displayName":"QA d5d8a787d6a1","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbbcb7c2-e361-42fb-b2e8-3f3b65767460
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-d5d8a787d6a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3be3bbaa-e7db-4d1c-8be3-9e027c46dbf9","handle":"qa-d5d8a787d6a1","displayName":"QA d5d8a787d6a1","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.222499833Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4fb69eb9-1cdd-4d07-afee-4ff9e5ff28a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb69eb9-1cdd-4d07-afee-4ff9e5ff28a3
Content-Type: application/json

--- request body ---
{"handle":"qa-f865dfcdf7f8","displayName":"QA f865dfcdf7f8","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fb69eb9-1cdd-4d07-afee-4ff9e5ff28a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-f865dfcdf7f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1701e2b0-b182-4500-a11e-576894ac8743","handle":"qa-f865dfcdf7f8","displayName":"QA f865dfcdf7f8","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.266140251Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-60bf6495-f768-4c60-a063-fd946fbab8af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60bf6495-f768-4c60-a063-fd946fbab8af
Content-Type: application/json

--- request body ---
{"handle":"qa-d5d8a787d6a1","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-60bf6495-f768-4c60-a063-fd946fbab8af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3be3bbaa-e7db-4d1c-8be3-9e027c46dbf9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9e6bc5ef-e16a-4b2a-9209-9b079c69c525

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e6bc5ef-e16a-4b2a-9209-9b079c69c525
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f865dfcdf7f8","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e6bc5ef-e16a-4b2a-9209-9b079c69c525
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
Location: /v1/conversations/cnv_58e24e51-fde7-4b4a-aea4-0561b9797511
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_58e24e51-fde7-4b4a-aea4-0561b9797511","subject":"Error contract","status":"open","region":"eu","participants":["qa-d5d8a787d6a1","qa-f865dfcdf7f8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.323951137Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-0b3fa273-d099-4b56-8e73-e680cafe9400

--- request headers ---
Accept: application/json
X-Fault-Key: c5cc2efe-bc1e-4f47-b350-fa7b6f5399ee
X-Fault: unavailable-once
X-Correlation-Id: qa-0b3fa273-d099-4b56-8e73-e680cafe9400
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b3fa273-d099-4b56-8e73-e680cafe9400
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-0b3fa273-d099-4b56-8e73-e680cafe9400"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3d69ddb4-55f0-492c-8321-ec7c5b5bc772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d69ddb4-55f0-492c-8321-ec7c5b5bc772
Content-Type: application/json

--- request body ---
{"handle":"qa-f865dfcdf7f8","password":"****"}

--- response: 200 in 52 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d69ddb4-55f0-492c-8321-ec7c5b5bc772
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1701e2b0-b182-4500-a11e-576894ac8743"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a18e4ff9-7bc8-4fb9-9ed3-fbb3fc52450e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a18e4ff9-7bc8-4fb9-9ed3-fbb3fc52450e
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a18e4ff9-7bc8-4fb9-9ed3-fbb3fc52450e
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
correlation: qa-c51a1b23-118f-4219-9cab-fb89bcda699f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c51a1b23-118f-4219-9cab-fb89bcda699f
Content-Type: application/json

--- request body ---
{"handle":"qa-f865dfcdf7f8","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c51a1b23-118f-4219-9cab-fb89bcda699f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c51a1b23-118f-4219-9cab-fb89bcda699f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-284bbde1-b183-4158-b01d-713edda204a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-284bbde1-b183-4158-b01d-713edda204a0
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-284bbde1-b183-4158-b01d-713edda204a0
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
correlation: qa-61092e60-541d-4bad-8664-a1f509e3ef07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61092e60-541d-4bad-8664-a1f509e3ef07
Content-Type: application/json

--- request body ---
{"handle":"qa-d5d8a787d6a1","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61092e60-541d-4bad-8664-a1f509e3ef07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-61092e60-541d-4bad-8664-a1f509e3ef07"}
```
