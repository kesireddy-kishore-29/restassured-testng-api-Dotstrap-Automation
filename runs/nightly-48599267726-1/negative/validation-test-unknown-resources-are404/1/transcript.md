# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-a2475758-ff11-4e46-9b79-9c74f70d54c9` |
| 2 | `POST /v1/auth/token` | 200 | 8 | `qa-ec707788-588f-44a1-817b-9c6d6ff34938` |
| 3 | `GET /v1/conversations/{id}` | 404 | 16 | `qa-84af1c6f-c091-4630-9be3-d5d1f4e0017c` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 15 | `qa-4aa9c525-7db7-4013-a0ce-c040965aa235` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-06aafa71-3639-493b-83ab-8edad188f3ba` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-98b812e8-6919-4961-8b11-a3f43a9d5b10` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2475758-ff11-4e46-9b79-9c74f70d54c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2475758-ff11-4e46-9b79-9c74f70d54c9
Content-Type: application/json

--- request body ---
{"handle":"qa-33d5646a2d88","displayName":"QA 33d5646a2d88","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2475758-ff11-4e46-9b79-9c74f70d54c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Location: /v1/accounts/qa-33d5646a2d88
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e62a5a2b-b152-4b47-99a9-450af6040317","handle":"qa-33d5646a2d88","displayName":"QA 33d5646a2d88","region":"eu","role":"user","createdAt":"2026-12-10T16:58:14.567192395Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ec707788-588f-44a1-817b-9c6d6ff34938

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec707788-588f-44a1-817b-9c6d6ff34938
Content-Type: application/json

--- request body ---
{"handle":"qa-33d5646a2d88","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec707788-588f-44a1-817b-9c6d6ff34938
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e62a5a2b-b152-4b47-99a9-450af6040317"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-84af1c6f-c091-4630-9be3-d5d1f4e0017c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84af1c6f-c091-4630-9be3-d5d1f4e0017c
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84af1c6f-c091-4630-9be3-d5d1f4e0017c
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-84af1c6f-c091-4630-9be3-d5d1f4e0017c"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-4aa9c525-7db7-4013-a0ce-c040965aa235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aa9c525-7db7-4013-a0ce-c040965aa235
Content-Type: application/json

--- response: 404 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4aa9c525-7db7-4013-a0ce-c040965aa235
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-4aa9c525-7db7-4013-a0ce-c040965aa235"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-06aafa71-3639-493b-83ab-8edad188f3ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06aafa71-3639-493b-83ab-8edad188f3ba
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-06aafa71-3639-493b-83ab-8edad188f3ba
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-98b812e8-6919-4961-8b11-a3f43a9d5b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98b812e8-6919-4961-8b11-a3f43a9d5b10
Content-Type: application/json

--- request body ---
{"handle":"qa-33d5646a2d88","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98b812e8-6919-4961-8b11-a3f43a9d5b10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-98b812e8-6919-4961-8b11-a3f43a9d5b10"}
```
