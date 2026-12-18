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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-c99a4b3e-b638-4783-877c-73fe43667698` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-eb44d54c-a41a-4965-a0b6-507f284e6f44` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 11 | `qa-f6897060-b4b0-4b56-841c-74b68a123742` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3583846d-7c08-4abd-8e58-f645b7da8bf5` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-b26ba775-1722-45ec-b4ed-b4e6b1ac0776` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c99a4b3e-b638-4783-877c-73fe43667698

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c99a4b3e-b638-4783-877c-73fe43667698
Content-Type: application/json

--- request body ---
{"handle":"qa-2f94a9c0b705","displayName":"QA 2f94a9c0b705","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c99a4b3e-b638-4783-877c-73fe43667698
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
Location: /v1/accounts/qa-2f94a9c0b705
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dcf5c818-184d-478a-a03b-8afdb23239de","handle":"qa-2f94a9c0b705","displayName":"QA 2f94a9c0b705","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.494220918Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-eb44d54c-a41a-4965-a0b6-507f284e6f44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb44d54c-a41a-4965-a0b6-507f284e6f44
Content-Type: application/json

--- request body ---
{"handle":"qa-2f94a9c0b705","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb44d54c-a41a-4965-a0b6-507f284e6f44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dcf5c818-184d-478a-a03b-8afdb23239de"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-f6897060-b4b0-4b56-841c-74b68a123742

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6897060-b4b0-4b56-841c-74b68a123742
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f6897060-b4b0-4b56-841c-74b68a123742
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-f6897060-b4b0-4b56-841c-74b68a123742"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3583846d-7c08-4abd-8e58-f645b7da8bf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3583846d-7c08-4abd-8e58-f645b7da8bf5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3583846d-7c08-4abd-8e58-f645b7da8bf5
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
correlation: qa-b26ba775-1722-45ec-b4ed-b4e6b1ac0776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b26ba775-1722-45ec-b4ed-b4e6b1ac0776
Content-Type: application/json

--- request body ---
{"handle":"qa-2f94a9c0b705","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b26ba775-1722-45ec-b4ed-b4e6b1ac0776
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b26ba775-1722-45ec-b4ed-b4e6b1ac0776"}
```
