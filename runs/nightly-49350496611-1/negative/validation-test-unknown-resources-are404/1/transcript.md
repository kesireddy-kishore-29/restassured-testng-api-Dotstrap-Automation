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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-c810d695-a720-49cd-be3a-c66780531f86` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-d6782e0b-d40c-4ad8-9ad3-3b0a6a63da9b` |
| 3 | `GET /v1/conversations/{id}` | 404 | 8 | `qa-89df3fe0-0502-4d47-adee-5e6ada6cc027` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 21 | `qa-82f3fbe1-b2cd-497a-80f1-f0bc64d1e179` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6592a005-c00f-402a-bf5e-a0a71a787484` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-1dfe6701-5feb-423d-a0c9-fb9b412273bd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c810d695-a720-49cd-be3a-c66780531f86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c810d695-a720-49cd-be3a-c66780531f86
Content-Type: application/json

--- request body ---
{"handle":"qa-140b19b18fe9","displayName":"QA 140b19b18fe9","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c810d695-a720-49cd-be3a-c66780531f86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-140b19b18fe9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6359e7b-a024-4428-8ed1-b795df2d15f1","handle":"qa-140b19b18fe9","displayName":"QA 140b19b18fe9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:20.660454837Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d6782e0b-d40c-4ad8-9ad3-3b0a6a63da9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6782e0b-d40c-4ad8-9ad3-3b0a6a63da9b
Content-Type: application/json

--- request body ---
{"handle":"qa-140b19b18fe9","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6782e0b-d40c-4ad8-9ad3-3b0a6a63da9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6359e7b-a024-4428-8ed1-b795df2d15f1"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-89df3fe0-0502-4d47-adee-5e6ada6cc027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89df3fe0-0502-4d47-adee-5e6ada6cc027
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89df3fe0-0502-4d47-adee-5e6ada6cc027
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-89df3fe0-0502-4d47-adee-5e6ada6cc027"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-82f3fbe1-b2cd-497a-80f1-f0bc64d1e179

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82f3fbe1-b2cd-497a-80f1-f0bc64d1e179
Content-Type: application/json

--- response: 404 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82f3fbe1-b2cd-497a-80f1-f0bc64d1e179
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-82f3fbe1-b2cd-497a-80f1-f0bc64d1e179"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6592a005-c00f-402a-bf5e-a0a71a787484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6592a005-c00f-402a-bf5e-a0a71a787484
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6592a005-c00f-402a-bf5e-a0a71a787484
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
correlation: qa-1dfe6701-5feb-423d-a0c9-fb9b412273bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dfe6701-5feb-423d-a0c9-fb9b412273bd
Content-Type: application/json

--- request body ---
{"handle":"qa-140b19b18fe9","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dfe6701-5feb-423d-a0c9-fb9b412273bd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1dfe6701-5feb-423d-a0c9-fb9b412273bd"}
```
