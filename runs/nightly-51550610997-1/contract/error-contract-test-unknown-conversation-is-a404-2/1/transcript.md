# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-6a498f0c-28fc-4988-9c35-edaca85e69e3` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-5c92abca-284a-4d2e-a6e6-18d20c5abcdb` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 12 | `qa-60fcdd4f-d74a-4269-ae16-bf388eb3a73b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-93e177b0-a329-4929-86bd-300a3ad5b5ea` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-cfa4b85f-110f-444b-978c-82629a0da666` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6a498f0c-28fc-4988-9c35-edaca85e69e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a498f0c-28fc-4988-9c35-edaca85e69e3
Content-Type: application/json

--- request body ---
{"handle":"qa-5753c382244d","displayName":"QA 5753c382244d","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a498f0c-28fc-4988-9c35-edaca85e69e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-5753c382244d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a2d2e7e-05d3-43cc-8d3d-ca46518a366c","handle":"qa-5753c382244d","displayName":"QA 5753c382244d","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.575872083Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5c92abca-284a-4d2e-a6e6-18d20c5abcdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c92abca-284a-4d2e-a6e6-18d20c5abcdb
Content-Type: application/json

--- request body ---
{"handle":"qa-5753c382244d","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c92abca-284a-4d2e-a6e6-18d20c5abcdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a2d2e7e-05d3-43cc-8d3d-ca46518a366c"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-60fcdd4f-d74a-4269-ae16-bf388eb3a73b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60fcdd4f-d74a-4269-ae16-bf388eb3a73b
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60fcdd4f-d74a-4269-ae16-bf388eb3a73b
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-60fcdd4f-d74a-4269-ae16-bf388eb3a73b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93e177b0-a329-4929-86bd-300a3ad5b5ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93e177b0-a329-4929-86bd-300a3ad5b5ea
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93e177b0-a329-4929-86bd-300a3ad5b5ea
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
correlation: qa-cfa4b85f-110f-444b-978c-82629a0da666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfa4b85f-110f-444b-978c-82629a0da666
Content-Type: application/json

--- request body ---
{"handle":"qa-5753c382244d","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfa4b85f-110f-444b-978c-82629a0da666
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cfa4b85f-110f-444b-978c-82629a0da666"}
```
