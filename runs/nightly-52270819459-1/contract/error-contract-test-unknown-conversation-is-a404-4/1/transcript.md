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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-afe25608-cffb-4493-8965-3940af00d1d0` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-5381b625-f67b-4d7c-a9a7-4e4032ee447d` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 14 | `qa-31ce801e-687e-4b6a-95a5-94fcdc576790` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-1f4c3cef-95b3-4b51-8803-9edd34762d2a` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-fbaf5957-0154-40a7-b7d0-4d82c192724f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-afe25608-cffb-4493-8965-3940af00d1d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe25608-cffb-4493-8965-3940af00d1d0
Content-Type: application/json

--- request body ---
{"handle":"qa-88b5ac61f147","displayName":"QA 88b5ac61f147","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-afe25608-cffb-4493-8965-3940af00d1d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Location: /v1/accounts/qa-88b5ac61f147
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77146841-ba57-4886-b4ac-90b535203087","handle":"qa-88b5ac61f147","displayName":"QA 88b5ac61f147","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.744940474Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5381b625-f67b-4d7c-a9a7-4e4032ee447d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5381b625-f67b-4d7c-a9a7-4e4032ee447d
Content-Type: application/json

--- request body ---
{"handle":"qa-88b5ac61f147","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5381b625-f67b-4d7c-a9a7-4e4032ee447d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77146841-ba57-4886-b4ac-90b535203087"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-31ce801e-687e-4b6a-95a5-94fcdc576790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31ce801e-687e-4b6a-95a5-94fcdc576790
Content-Type: application/json

--- response: 404 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31ce801e-687e-4b6a-95a5-94fcdc576790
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-31ce801e-687e-4b6a-95a5-94fcdc576790"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1f4c3cef-95b3-4b51-8803-9edd34762d2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f4c3cef-95b3-4b51-8803-9edd34762d2a
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1f4c3cef-95b3-4b51-8803-9edd34762d2a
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
correlation: qa-fbaf5957-0154-40a7-b7d0-4d82c192724f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbaf5957-0154-40a7-b7d0-4d82c192724f
Content-Type: application/json

--- request body ---
{"handle":"qa-88b5ac61f147","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbaf5957-0154-40a7-b7d0-4d82c192724f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbaf5957-0154-40a7-b7d0-4d82c192724f"}
```
