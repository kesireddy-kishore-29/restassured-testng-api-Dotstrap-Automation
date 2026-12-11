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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-e9ff1cce-5a03-42a6-9230-55359ce868d8` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-e4838749-4755-417b-9216-2ddcc0b77b98` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-8d6859c5-88c7-4f51-b70b-2c47e51cdb6c` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-660ba432-63c7-4926-8c65-7e90f3f305e1` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 19 | `qa-3888200e-40fb-4406-93d3-9a9ab6c4601a` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-931cdbc6-5aea-4e50-b4de-9feab2e42762` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-04ce0655-60ae-409c-837f-5d8969aa4112` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-56514ea8-389c-4758-8632-53284090aad8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-eda8f5e9-add5-4d83-ab00-d453bb6c9ec1` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-bcb45215-2389-437d-a1e1-7004594247ec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e9ff1cce-5a03-42a6-9230-55359ce868d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9ff1cce-5a03-42a6-9230-55359ce868d8
Content-Type: application/json

--- request body ---
{"handle":"qa-88af57c69f80","displayName":"QA 88af57c69f80","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9ff1cce-5a03-42a6-9230-55359ce868d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Location: /v1/accounts/qa-88af57c69f80
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a80b2e50-005e-40db-91ed-fafe3b773cff","handle":"qa-88af57c69f80","displayName":"QA 88af57c69f80","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.396770231Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e4838749-4755-417b-9216-2ddcc0b77b98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4838749-4755-417b-9216-2ddcc0b77b98
Content-Type: application/json

--- request body ---
{"handle":"qa-b83c857ef768","displayName":"QA b83c857ef768","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4838749-4755-417b-9216-2ddcc0b77b98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 6
Location: /v1/accounts/qa-b83c857ef768
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b3aa608-682f-4b24-a3e6-b62cd926d7ba","handle":"qa-b83c857ef768","displayName":"QA b83c857ef768","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.457948384Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d6859c5-88c7-4f51-b70b-2c47e51cdb6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d6859c5-88c7-4f51-b70b-2c47e51cdb6c
Content-Type: application/json

--- request body ---
{"handle":"qa-88af57c69f80","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d6859c5-88c7-4f51-b70b-2c47e51cdb6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a80b2e50-005e-40db-91ed-fafe3b773cff"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-660ba432-63c7-4926-8c65-7e90f3f305e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-660ba432-63c7-4926-8c65-7e90f3f305e1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b83c857ef768","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-660ba432-63c7-4926-8c65-7e90f3f305e1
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
Location: /v1/conversations/cnv_edf85bb9-01e7-4654-9a8a-7d8d82cae221
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_edf85bb9-01e7-4654-9a8a-7d8d82cae221","subject":"Error contract","status":"open","region":"eu","participants":["qa-88af57c69f80","qa-b83c857ef768"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.548340499Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_edf85bb9-01e7-4654-9a8a-7d8d82cae221/messages
correlation: qa-3888200e-40fb-4406-93d3-9a9ab6c4601a

--- request headers ---
Accept: application/json
X-Fault-Key: 3f0ab5a9-cbfa-4e57-881c-3a865ee8086d
X-Fault: unavailable-once
X-Correlation-Id: qa-3888200e-40fb-4406-93d3-9a9ab6c4601a
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3888200e-40fb-4406-93d3-9a9ab6c4601a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_edf85bb9-01e7-4654-9a8a-7d8d82cae221/messages","correlationId":"qa-3888200e-40fb-4406-93d3-9a9ab6c4601a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-931cdbc6-5aea-4e50-b4de-9feab2e42762

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-931cdbc6-5aea-4e50-b4de-9feab2e42762
Content-Type: application/json

--- request body ---
{"handle":"qa-b83c857ef768","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-931cdbc6-5aea-4e50-b4de-9feab2e42762
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b3aa608-682f-4b24-a3e6-b62cd926d7ba"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04ce0655-60ae-409c-837f-5d8969aa4112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04ce0655-60ae-409c-837f-5d8969aa4112
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04ce0655-60ae-409c-837f-5d8969aa4112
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
correlation: qa-56514ea8-389c-4758-8632-53284090aad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56514ea8-389c-4758-8632-53284090aad8
Content-Type: application/json

--- request body ---
{"handle":"qa-b83c857ef768","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56514ea8-389c-4758-8632-53284090aad8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56514ea8-389c-4758-8632-53284090aad8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eda8f5e9-add5-4d83-ab00-d453bb6c9ec1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda8f5e9-add5-4d83-ab00-d453bb6c9ec1
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eda8f5e9-add5-4d83-ab00-d453bb6c9ec1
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
correlation: qa-bcb45215-2389-437d-a1e1-7004594247ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcb45215-2389-437d-a1e1-7004594247ec
Content-Type: application/json

--- request body ---
{"handle":"qa-88af57c69f80","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcb45215-2389-437d-a1e1-7004594247ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcb45215-2389-437d-a1e1-7004594247ec"}
```
