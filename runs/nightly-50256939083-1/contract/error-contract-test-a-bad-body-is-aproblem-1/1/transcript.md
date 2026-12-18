# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 430 | `qa-34dfe3fa-0f78-4a3e-ad55-e3dd29da2e57` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-05d1587e-ed2e-4794-acba-b89c8f20bdf7` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-17bc1cbf-d866-4ff6-90e6-dc83e2f3db61` |
| 4 | `POST /v1/conversations` | 201 | 46 | `qa-fd2eb154-9fff-49b7-af19-4626f1a04943` |
| 5 | `POST /v1/auth/token` | 415 | 40 | `qa-967ff850-91e9-407d-9135-d32c6848e88b` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-2b9630ce-efb8-44f4-a0b4-eb8d8f64df7d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-b0ea8bbd-ccb8-45ed-a329-7bc9eef3edc1` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-d5eefe22-3a77-4269-8f74-724d1d2e6d83` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8951a02e-0d2f-4583-a62d-11dcb67ba1f3` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-edf7d007-8c55-4d2e-a966-ab571d1fda53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34dfe3fa-0f78-4a3e-ad55-e3dd29da2e57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34dfe3fa-0f78-4a3e-ad55-e3dd29da2e57
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc2b48a6891","displayName":"QA 3dc2b48a6891","password":"****","region":"eu"}

--- response: 201 in 430 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-34dfe3fa-0f78-4a3e-ad55-e3dd29da2e57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-3dc2b48a6891
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f38b51b-4de3-4b09-a6f6-a4883d6f624a","handle":"qa-3dc2b48a6891","displayName":"QA 3dc2b48a6891","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.015621230Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-05d1587e-ed2e-4794-acba-b89c8f20bdf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05d1587e-ed2e-4794-acba-b89c8f20bdf7
Content-Type: application/json

--- request body ---
{"handle":"qa-ac183434c668","displayName":"QA ac183434c668","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-05d1587e-ed2e-4794-acba-b89c8f20bdf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-ac183434c668
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3862466-f421-4c48-8444-18b1341b00eb","handle":"qa-ac183434c668","displayName":"QA ac183434c668","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.377631380Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-17bc1cbf-d866-4ff6-90e6-dc83e2f3db61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17bc1cbf-d866-4ff6-90e6-dc83e2f3db61
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc2b48a6891","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-17bc1cbf-d866-4ff6-90e6-dc83e2f3db61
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f38b51b-4de3-4b09-a6f6-a4883d6f624a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fd2eb154-9fff-49b7-af19-4626f1a04943

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd2eb154-9fff-49b7-af19-4626f1a04943
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ac183434c668","subject":"Error contract","message":"Hi"}

--- response: 201 in 46 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd2eb154-9fff-49b7-af19-4626f1a04943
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
Location: /v1/conversations/cnv_db9fb1a3-9bd5-48b7-b1ef-7102353b4dd3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_db9fb1a3-9bd5-48b7-b1ef-7102353b4dd3","subject":"Error contract","status":"open","region":"eu","participants":["qa-3dc2b48a6891","qa-ac183434c668"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.547260077Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-967ff850-91e9-407d-9135-d32c6848e88b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-967ff850-91e9-407d-9135-d32c6848e88b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 40 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-967ff850-91e9-407d-9135-d32c6848e88b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-967ff850-91e9-407d-9135-d32c6848e88b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2b9630ce-efb8-44f4-a0b4-eb8d8f64df7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b9630ce-efb8-44f4-a0b4-eb8d8f64df7d
Content-Type: application/json

--- request body ---
{"handle":"qa-ac183434c668","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b9630ce-efb8-44f4-a0b4-eb8d8f64df7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3862466-f421-4c48-8444-18b1341b00eb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0ea8bbd-ccb8-45ed-a329-7bc9eef3edc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0ea8bbd-ccb8-45ed-a329-7bc9eef3edc1
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0ea8bbd-ccb8-45ed-a329-7bc9eef3edc1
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
correlation: qa-d5eefe22-3a77-4269-8f74-724d1d2e6d83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5eefe22-3a77-4269-8f74-724d1d2e6d83
Content-Type: application/json

--- request body ---
{"handle":"qa-ac183434c668","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5eefe22-3a77-4269-8f74-724d1d2e6d83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d5eefe22-3a77-4269-8f74-724d1d2e6d83"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8951a02e-0d2f-4583-a62d-11dcb67ba1f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8951a02e-0d2f-4583-a62d-11dcb67ba1f3
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8951a02e-0d2f-4583-a62d-11dcb67ba1f3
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
correlation: qa-edf7d007-8c55-4d2e-a966-ab571d1fda53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edf7d007-8c55-4d2e-a966-ab571d1fda53
Content-Type: application/json

--- request body ---
{"handle":"qa-3dc2b48a6891","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edf7d007-8c55-4d2e-a966-ab571d1fda53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-edf7d007-8c55-4d2e-a966-ab571d1fda53"}
```
