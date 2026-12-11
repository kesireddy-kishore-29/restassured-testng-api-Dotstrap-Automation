# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-3b8ac110-f06f-4399-96e1-05c4ccc31d41` |
| 2 | `POST /v1/auth/token` | 200 | 7 | `qa-6632cd2c-d493-4d46-9b77-f89c086dfc09` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 5 | `qa-db2ae21a-c4e2-4c25-a356-0de1ffa05943` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-9b4cd7a4-e11e-4f52-9cdd-96caae65ef16` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-51ff1537-ad19-4a4e-ba1f-6ea0ac513676` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b8ac110-f06f-4399-96e1-05c4ccc31d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b8ac110-f06f-4399-96e1-05c4ccc31d41
Content-Type: application/json

--- request body ---
{"handle":"qa-c7381f87bc86","displayName":"QA c7381f87bc86","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b8ac110-f06f-4399-96e1-05c4ccc31d41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Location: /v1/accounts/qa-c7381f87bc86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_36a362fb-e831-40d6-8a30-5c1e390a5add","handle":"qa-c7381f87bc86","displayName":"QA c7381f87bc86","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.996797155Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6632cd2c-d493-4d46-9b77-f89c086dfc09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6632cd2c-d493-4d46-9b77-f89c086dfc09
Content-Type: application/json

--- request body ---
{"handle":"qa-c7381f87bc86","password":"****"}

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-6632cd2c-d493-4d46-9b77-f89c086dfc09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_36a362fb-e831-40d6-8a30-5c1e390a5add"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-db2ae21a-c4e2-4c25-a356-0de1ffa05943

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db2ae21a-c4e2-4c25-a356-0de1ffa05943
Content-Type: application/json

--- response: 404 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db2ae21a-c4e2-4c25-a356-0de1ffa05943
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-db2ae21a-c4e2-4c25-a356-0de1ffa05943"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b4cd7a4-e11e-4f52-9cdd-96caae65ef16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b4cd7a4-e11e-4f52-9cdd-96caae65ef16
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b4cd7a4-e11e-4f52-9cdd-96caae65ef16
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
correlation: qa-51ff1537-ad19-4a4e-ba1f-6ea0ac513676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51ff1537-ad19-4a4e-ba1f-6ea0ac513676
Content-Type: application/json

--- request body ---
{"handle":"qa-c7381f87bc86","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51ff1537-ad19-4a4e-ba1f-6ea0ac513676
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51ff1537-ad19-4a4e-ba1f-6ea0ac513676"}
```
