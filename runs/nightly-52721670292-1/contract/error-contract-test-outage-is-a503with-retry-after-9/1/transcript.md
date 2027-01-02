# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-4cb447bd-8c06-42e4-9e51-c67e17ef3391` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-ea6bfb3d-deed-4e27-93fc-6f397399735d` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-99f11d22-25af-4982-9ace-f56217906f03` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-a1477dab-4f60-4a77-b200-ef1771650daa` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 14 | `qa-c1c490d2-bcb5-4f88-8c8a-aeb95e8a9570` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-898a967a-5737-424c-a418-7bf38864bf73` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-4e9a875b-c285-4aea-a6b3-634739ca05e2` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-edea2264-68ce-4816-896e-4b51bc2e5c64` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-fa09f473-30f8-44ff-96cc-474a49735ef2` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-58c6510c-64bf-4a73-9cef-bd76d61caa98` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4cb447bd-8c06-42e4-9e51-c67e17ef3391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cb447bd-8c06-42e4-9e51-c67e17ef3391
Content-Type: application/json

--- request body ---
{"handle":"qa-07b1a946c093","displayName":"QA 07b1a946c093","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cb447bd-8c06-42e4-9e51-c67e17ef3391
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
Location: /v1/accounts/qa-07b1a946c093
X-Served-Region: eu
Content-Length: 181

{"id":"acc_489de139-2b1a-47ed-a4db-7f792b22407c","handle":"qa-07b1a946c093","displayName":"QA 07b1a946c093","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.528768562Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea6bfb3d-deed-4e27-93fc-6f397399735d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea6bfb3d-deed-4e27-93fc-6f397399735d
Content-Type: application/json

--- request body ---
{"handle":"qa-84990ad31a79","displayName":"QA 84990ad31a79","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea6bfb3d-deed-4e27-93fc-6f397399735d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Location: /v1/accounts/qa-84990ad31a79
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7e1ce5b8-efe2-47ac-b54e-afcc0ed9e91d","handle":"qa-84990ad31a79","displayName":"QA 84990ad31a79","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.571209353Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-99f11d22-25af-4982-9ace-f56217906f03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99f11d22-25af-4982-9ace-f56217906f03
Content-Type: application/json

--- request body ---
{"handle":"qa-07b1a946c093","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-99f11d22-25af-4982-9ace-f56217906f03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_489de139-2b1a-47ed-a4db-7f792b22407c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a1477dab-4f60-4a77-b200-ef1771650daa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1477dab-4f60-4a77-b200-ef1771650daa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-84990ad31a79","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1477dab-4f60-4a77-b200-ef1771650daa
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
Location: /v1/conversations/cnv_b397104c-0857-47c1-95f4-b1cd91053bec
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b397104c-0857-47c1-95f4-b1cd91053bec","subject":"Error contract","status":"open","region":"eu","participants":["qa-07b1a946c093","qa-84990ad31a79"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.643847425Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_b397104c-0857-47c1-95f4-b1cd91053bec/messages
correlation: qa-c1c490d2-bcb5-4f88-8c8a-aeb95e8a9570

--- request headers ---
Accept: application/json
X-Fault-Key: 76279034-4b7d-48fd-87b0-054e0da72fdb
X-Fault: unavailable-once
X-Correlation-Id: qa-c1c490d2-bcb5-4f88-8c8a-aeb95e8a9570
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1c490d2-bcb5-4f88-8c8a-aeb95e8a9570
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_b397104c-0857-47c1-95f4-b1cd91053bec/messages","correlationId":"qa-c1c490d2-bcb5-4f88-8c8a-aeb95e8a9570"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-898a967a-5737-424c-a418-7bf38864bf73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-898a967a-5737-424c-a418-7bf38864bf73
Content-Type: application/json

--- request body ---
{"handle":"qa-84990ad31a79","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-898a967a-5737-424c-a418-7bf38864bf73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e1ce5b8-efe2-47ac-b54e-afcc0ed9e91d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e9a875b-c285-4aea-a6b3-634739ca05e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e9a875b-c285-4aea-a6b3-634739ca05e2
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e9a875b-c285-4aea-a6b3-634739ca05e2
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
correlation: qa-edea2264-68ce-4816-896e-4b51bc2e5c64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edea2264-68ce-4816-896e-4b51bc2e5c64
Content-Type: application/json

--- request body ---
{"handle":"qa-84990ad31a79","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edea2264-68ce-4816-896e-4b51bc2e5c64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-edea2264-68ce-4816-896e-4b51bc2e5c64"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa09f473-30f8-44ff-96cc-474a49735ef2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa09f473-30f8-44ff-96cc-474a49735ef2
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa09f473-30f8-44ff-96cc-474a49735ef2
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
correlation: qa-58c6510c-64bf-4a73-9cef-bd76d61caa98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58c6510c-64bf-4a73-9cef-bd76d61caa98
Content-Type: application/json

--- request body ---
{"handle":"qa-07b1a946c093","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58c6510c-64bf-4a73-9cef-bd76d61caa98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58c6510c-64bf-4a73-9cef-bd76d61caa98"}
```
