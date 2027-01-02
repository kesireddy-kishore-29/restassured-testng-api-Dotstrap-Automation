# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-660ef45c-c8a9-4790-b544-ccc6e3db8495` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-1bf2c8c9-8bf4-41ae-ae6e-69a1e6a6a8dc` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-ef22b16f-e19e-4837-a456-9cea93dad369` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-398e1a14-e6bc-485b-85a2-19dc5e9a7d55` |
| 5 | `PATCH /v1/accounts/me` | 422 | 17 | `qa-b43ff8e6-82c8-4722-8047-5825fff6c365` |
| 6 | `POST /v1/auth/token` | 200 | 60 | `qa-2653717e-cec6-48df-9a43-5b6d23b518be` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-618cd194-3dc2-427c-8e07-cbf868772603` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-39d38a0b-50d8-41f7-90f4-feee5065df49` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-3ff7b038-30e8-47a8-9e65-b92017853974` |
| 10 | `POST /v1/auth/token` | 401 | 64 | `qa-2f858be6-dcb8-49e1-9003-7f1ce7eb6b76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-660ef45c-c8a9-4790-b544-ccc6e3db8495

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-660ef45c-c8a9-4790-b544-ccc6e3db8495
Content-Type: application/json

--- request body ---
{"handle":"qa-fb651ab0cedc","displayName":"QA fb651ab0cedc","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-660ef45c-c8a9-4790-b544-ccc6e3db8495
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Location: /v1/accounts/qa-fb651ab0cedc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed596b7f-227f-4dbc-8694-1a902b22b1c0","handle":"qa-fb651ab0cedc","displayName":"QA fb651ab0cedc","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.146137625Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1bf2c8c9-8bf4-41ae-ae6e-69a1e6a6a8dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bf2c8c9-8bf4-41ae-ae6e-69a1e6a6a8dc
Content-Type: application/json

--- request body ---
{"handle":"qa-12aa510ee487","displayName":"QA 12aa510ee487","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bf2c8c9-8bf4-41ae-ae6e-69a1e6a6a8dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-12aa510ee487
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5d73b61-9ab1-401f-8981-9fd673f7825e","handle":"qa-12aa510ee487","displayName":"QA 12aa510ee487","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.190883753Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ef22b16f-e19e-4837-a456-9cea93dad369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef22b16f-e19e-4837-a456-9cea93dad369
Content-Type: application/json

--- request body ---
{"handle":"qa-fb651ab0cedc","password":"****"}

--- response: 200 in 47 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef22b16f-e19e-4837-a456-9cea93dad369
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed596b7f-227f-4dbc-8694-1a902b22b1c0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-398e1a14-e6bc-485b-85a2-19dc5e9a7d55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-398e1a14-e6bc-485b-85a2-19dc5e9a7d55
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-12aa510ee487","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-398e1a14-e6bc-485b-85a2-19dc5e9a7d55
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
Location: /v1/conversations/cnv_b43f2179-9ca9-4011-bc30-6428be963d8b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b43f2179-9ca9-4011-bc30-6428be963d8b","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb651ab0cedc","qa-12aa510ee487"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.313014042Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-b43ff8e6-82c8-4722-8047-5825fff6c365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b43ff8e6-82c8-4722-8047-5825fff6c365
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b43ff8e6-82c8-4722-8047-5825fff6c365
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-b43ff8e6-82c8-4722-8047-5825fff6c365","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2653717e-cec6-48df-9a43-5b6d23b518be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2653717e-cec6-48df-9a43-5b6d23b518be
Content-Type: application/json

--- request body ---
{"handle":"qa-12aa510ee487","password":"****"}

--- response: 200 in 60 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2653717e-cec6-48df-9a43-5b6d23b518be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5d73b61-9ab1-401f-8981-9fd673f7825e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-618cd194-3dc2-427c-8e07-cbf868772603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-618cd194-3dc2-427c-8e07-cbf868772603
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-618cd194-3dc2-427c-8e07-cbf868772603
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
correlation: qa-39d38a0b-50d8-41f7-90f4-feee5065df49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39d38a0b-50d8-41f7-90f4-feee5065df49
Content-Type: application/json

--- request body ---
{"handle":"qa-12aa510ee487","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39d38a0b-50d8-41f7-90f4-feee5065df49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-39d38a0b-50d8-41f7-90f4-feee5065df49"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ff7b038-30e8-47a8-9e65-b92017853974

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ff7b038-30e8-47a8-9e65-b92017853974
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ff7b038-30e8-47a8-9e65-b92017853974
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
correlation: qa-2f858be6-dcb8-49e1-9003-7f1ce7eb6b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f858be6-dcb8-49e1-9003-7f1ce7eb6b76
Content-Type: application/json

--- request body ---
{"handle":"qa-fb651ab0cedc","password":"****"}

--- response: 401 in 64 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f858be6-dcb8-49e1-9003-7f1ce7eb6b76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f858be6-dcb8-49e1-9003-7f1ce7eb6b76"}
```
