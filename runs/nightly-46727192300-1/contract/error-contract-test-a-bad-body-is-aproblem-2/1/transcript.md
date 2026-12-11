# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-264bc0ce-e1b1-4cc6-8bbb-864fb4900148` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-4b236276-b4a7-401b-be8b-569d0a59a97a` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-bb661701-1f1d-433d-8cd6-235c73699044` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-998dda98-c028-4f5c-b7cd-9f42d6501b25` |
| 5 | `POST /v1/auth/token` | 422 | 63 | `qa-14c44b73-4c1b-473d-bb34-f4c94c4ce2fa` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-8bfc449d-9a90-4563-9e32-8c7001251eee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-a788d121-e679-491a-a71d-f44737a09603` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-2c801ba7-473b-4014-ba38-ee695640c1c1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-4fe08119-bdc0-4f9d-82ba-a2e5d3e560c9` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-6c84481e-c681-4e44-9414-3c0212b3072a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-264bc0ce-e1b1-4cc6-8bbb-864fb4900148

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-264bc0ce-e1b1-4cc6-8bbb-864fb4900148
Content-Type: application/json

--- request body ---
{"handle":"qa-d0187149cf8c","displayName":"QA d0187149cf8c","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-264bc0ce-e1b1-4cc6-8bbb-864fb4900148
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-d0187149cf8c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3f6788e-4353-453f-98c5-887509d819e2","handle":"qa-d0187149cf8c","displayName":"QA d0187149cf8c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.034475734Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4b236276-b4a7-401b-be8b-569d0a59a97a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b236276-b4a7-401b-be8b-569d0a59a97a
Content-Type: application/json

--- request body ---
{"handle":"qa-fa97c7df8c7b","displayName":"QA fa97c7df8c7b","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b236276-b4a7-401b-be8b-569d0a59a97a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-fa97c7df8c7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c6665e6-0501-446f-b8d6-fec5e757d7a9","handle":"qa-fa97c7df8c7b","displayName":"QA fa97c7df8c7b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.100161166Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bb661701-1f1d-433d-8cd6-235c73699044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb661701-1f1d-433d-8cd6-235c73699044
Content-Type: application/json

--- request body ---
{"handle":"qa-d0187149cf8c","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb661701-1f1d-433d-8cd6-235c73699044
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3f6788e-4353-453f-98c5-887509d819e2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-998dda98-c028-4f5c-b7cd-9f42d6501b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-998dda98-c028-4f5c-b7cd-9f42d6501b25
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fa97c7df8c7b","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-998dda98-c028-4f5c-b7cd-9f42d6501b25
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
Location: /v1/conversations/cnv_dbd3f6f2-5b77-4f3b-89d3-57a9db3dd366
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dbd3f6f2-5b77-4f3b-89d3-57a9db3dd366","subject":"Error contract","status":"open","region":"eu","participants":["qa-d0187149cf8c","qa-fa97c7df8c7b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.208271541Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-14c44b73-4c1b-473d-bb34-f4c94c4ce2fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14c44b73-4c1b-473d-bb34-f4c94c4ce2fa
Content-Type: application/json

--- request body ---
{"handle":"qa-d0187149cf8c","password":"****","ttlSeconds":0}

--- response: 422 in 63 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14c44b73-4c1b-473d-bb34-f4c94c4ce2fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-14c44b73-4c1b-473d-bb34-f4c94c4ce2fa","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8bfc449d-9a90-4563-9e32-8c7001251eee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bfc449d-9a90-4563-9e32-8c7001251eee
Content-Type: application/json

--- request body ---
{"handle":"qa-fa97c7df8c7b","password":"****"}

--- response: 200 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bfc449d-9a90-4563-9e32-8c7001251eee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c6665e6-0501-446f-b8d6-fec5e757d7a9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a788d121-e679-491a-a71d-f44737a09603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a788d121-e679-491a-a71d-f44737a09603
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a788d121-e679-491a-a71d-f44737a09603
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
correlation: qa-2c801ba7-473b-4014-ba38-ee695640c1c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c801ba7-473b-4014-ba38-ee695640c1c1
Content-Type: application/json

--- request body ---
{"handle":"qa-fa97c7df8c7b","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c801ba7-473b-4014-ba38-ee695640c1c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c801ba7-473b-4014-ba38-ee695640c1c1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4fe08119-bdc0-4f9d-82ba-a2e5d3e560c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fe08119-bdc0-4f9d-82ba-a2e5d3e560c9
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4fe08119-bdc0-4f9d-82ba-a2e5d3e560c9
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
correlation: qa-6c84481e-c681-4e44-9414-3c0212b3072a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c84481e-c681-4e44-9414-3c0212b3072a
Content-Type: application/json

--- request body ---
{"handle":"qa-d0187149cf8c","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c84481e-c681-4e44-9414-3c0212b3072a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c84481e-c681-4e44-9414-3c0212b3072a"}
```
