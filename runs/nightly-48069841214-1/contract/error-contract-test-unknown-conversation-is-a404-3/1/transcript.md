# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-4884ea18-732f-4182-9cb3-1a9ac9e7b78b` |
| 2 | `POST /v1/auth/token` | 200 | 7 | `qa-dd0a0397-783e-4442-971e-d03e433b2e1d` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 8 | `qa-6ef5483a-dea1-485f-acaa-cd450534fc7c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-3ae47535-35f6-4134-8595-b176c7e64343` |
| 5 | `POST /v1/auth/token` | 401 | 36 | `qa-301f4525-87a0-4169-9381-b91d46e6e6e5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4884ea18-732f-4182-9cb3-1a9ac9e7b78b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4884ea18-732f-4182-9cb3-1a9ac9e7b78b
Content-Type: application/json

--- request body ---
{"handle":"qa-55a32134bc27","displayName":"QA 55a32134bc27","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4884ea18-732f-4182-9cb3-1a9ac9e7b78b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 6
Location: /v1/accounts/qa-55a32134bc27
X-Served-Region: eu
Content-Length: 181

{"id":"acc_119b987b-c2d6-429e-bb80-e1035414cbac","handle":"qa-55a32134bc27","displayName":"QA 55a32134bc27","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.135949665Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dd0a0397-783e-4442-971e-d03e433b2e1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd0a0397-783e-4442-971e-d03e433b2e1d
Content-Type: application/json

--- request body ---
{"handle":"qa-55a32134bc27","password":"****"}

--- response: 200 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd0a0397-783e-4442-971e-d03e433b2e1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_119b987b-c2d6-429e-bb80-e1035414cbac"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-6ef5483a-dea1-485f-acaa-cd450534fc7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ef5483a-dea1-485f-acaa-cd450534fc7c
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ef5483a-dea1-485f-acaa-cd450534fc7c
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-6ef5483a-dea1-485f-acaa-cd450534fc7c"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ae47535-35f6-4134-8595-b176c7e64343

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae47535-35f6-4134-8595-b176c7e64343
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ae47535-35f6-4134-8595-b176c7e64343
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-301f4525-87a0-4169-9381-b91d46e6e6e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-301f4525-87a0-4169-9381-b91d46e6e6e5
Content-Type: application/json

--- request body ---
{"handle":"qa-55a32134bc27","password":"****"}

--- response: 401 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-301f4525-87a0-4169-9381-b91d46e6e6e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-301f4525-87a0-4169-9381-b91d46e6e6e5"}
```
