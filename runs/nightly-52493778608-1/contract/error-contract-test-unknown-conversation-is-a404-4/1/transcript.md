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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-9fc61594-7b8f-49e7-a422-282d43d48621` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-9232db30-3f97-43f0-ae16-09153ffdd6cb` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 9 | `qa-492d140c-e6d6-4bdd-b6ad-f603135853fa` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-284ecdb0-7d3a-4425-b5d6-26e09b706a5b` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-9dbea668-1f5b-4e08-ae30-9671c3fb849e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9fc61594-7b8f-49e7-a422-282d43d48621

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fc61594-7b8f-49e7-a422-282d43d48621
Content-Type: application/json

--- request body ---
{"handle":"qa-363262a9f694","displayName":"QA 363262a9f694","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fc61594-7b8f-49e7-a422-282d43d48621
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Location: /v1/accounts/qa-363262a9f694
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cdacbde7-2220-4338-a748-4b5832561aef","handle":"qa-363262a9f694","displayName":"QA 363262a9f694","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.335658944Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9232db30-3f97-43f0-ae16-09153ffdd6cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9232db30-3f97-43f0-ae16-09153ffdd6cb
Content-Type: application/json

--- request body ---
{"handle":"qa-363262a9f694","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9232db30-3f97-43f0-ae16-09153ffdd6cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cdacbde7-2220-4338-a748-4b5832561aef"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-492d140c-e6d6-4bdd-b6ad-f603135853fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-492d140c-e6d6-4bdd-b6ad-f603135853fa
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-492d140c-e6d6-4bdd-b6ad-f603135853fa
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-492d140c-e6d6-4bdd-b6ad-f603135853fa"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-284ecdb0-7d3a-4425-b5d6-26e09b706a5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-284ecdb0-7d3a-4425-b5d6-26e09b706a5b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-284ecdb0-7d3a-4425-b5d6-26e09b706a5b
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
correlation: qa-9dbea668-1f5b-4e08-ae30-9671c3fb849e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dbea668-1f5b-4e08-ae30-9671c3fb849e
Content-Type: application/json

--- request body ---
{"handle":"qa-363262a9f694","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9dbea668-1f5b-4e08-ae30-9671c3fb849e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9dbea668-1f5b-4e08-ae30-9671c3fb849e"}
```
