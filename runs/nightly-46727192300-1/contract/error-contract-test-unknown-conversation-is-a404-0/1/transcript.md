# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-5e5d39dd-daf6-4a6d-9eda-ec65b00cf80c` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-a00ee102-4d2d-4b5b-b1ec-5071b2be6d44` |
| 3 | `GET /v1/conversations/{id}` | 404 | 21 | `qa-a484fe4e-5565-4ad5-b654-8efdcdecea7c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f061c0f8-9d48-4543-a1fc-674e5adf774f` |
| 5 | `POST /v1/auth/token` | 401 | 22 | `qa-9cde56bf-f7ea-46a8-90d0-39ec8415b7f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5e5d39dd-daf6-4a6d-9eda-ec65b00cf80c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e5d39dd-daf6-4a6d-9eda-ec65b00cf80c
Content-Type: application/json

--- request body ---
{"handle":"qa-a70eeec17fd4","displayName":"QA a70eeec17fd4","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e5d39dd-daf6-4a6d-9eda-ec65b00cf80c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 5
Location: /v1/accounts/qa-a70eeec17fd4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4762b92e-90b5-433a-8ac5-b86808b82799","handle":"qa-a70eeec17fd4","displayName":"QA a70eeec17fd4","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.978254665Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a00ee102-4d2d-4b5b-b1ec-5071b2be6d44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a00ee102-4d2d-4b5b-b1ec-5071b2be6d44
Content-Type: application/json

--- request body ---
{"handle":"qa-a70eeec17fd4","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a00ee102-4d2d-4b5b-b1ec-5071b2be6d44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4762b92e-90b5-433a-8ac5-b86808b82799"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-a484fe4e-5565-4ad5-b654-8efdcdecea7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a484fe4e-5565-4ad5-b654-8efdcdecea7c
Content-Type: application/json

--- response: 404 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a484fe4e-5565-4ad5-b654-8efdcdecea7c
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-a484fe4e-5565-4ad5-b654-8efdcdecea7c"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f061c0f8-9d48-4543-a1fc-674e5adf774f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f061c0f8-9d48-4543-a1fc-674e5adf774f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f061c0f8-9d48-4543-a1fc-674e5adf774f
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
correlation: qa-9cde56bf-f7ea-46a8-90d0-39ec8415b7f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cde56bf-f7ea-46a8-90d0-39ec8415b7f8
Content-Type: application/json

--- request body ---
{"handle":"qa-a70eeec17fd4","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cde56bf-f7ea-46a8-90d0-39ec8415b7f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9cde56bf-f7ea-46a8-90d0-39ec8415b7f8"}
```
