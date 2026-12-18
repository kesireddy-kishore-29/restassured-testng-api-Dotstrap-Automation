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
| 1 | `POST /v1/accounts` | 201 | 5 | `qa-24947863-c3a7-432b-8ec5-f1b34e8ace9c` |
| 2 | `POST /v1/auth/token` | 200 | 7 | `qa-5fa7cffc-8b26-4db7-abcd-d8b7ab808ebd` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 7 | `qa-5ddd4e9a-5eae-4a7c-a9af-16aa67b625d5` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-3339961c-1a0b-4717-a5c8-c93a111c5841` |
| 5 | `POST /v1/auth/token` | 401 | 3 | `qa-2507bc4a-8ed7-4cab-84ae-30764fbc9cee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-24947863-c3a7-432b-8ec5-f1b34e8ace9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24947863-c3a7-432b-8ec5-f1b34e8ace9c
Content-Type: application/json

--- request body ---
{"handle":"qa-031c781b832a","displayName":"QA 031c781b832a","password":"****","region":"eu"}

--- response: 201 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-24947863-c3a7-432b-8ec5-f1b34e8ace9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Location: /v1/accounts/qa-031c781b832a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e65457f9-84c2-4014-804a-83a59b1383c1","handle":"qa-031c781b832a","displayName":"QA 031c781b832a","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.370278047Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5fa7cffc-8b26-4db7-abcd-d8b7ab808ebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fa7cffc-8b26-4db7-abcd-d8b7ab808ebd
Content-Type: application/json

--- request body ---
{"handle":"qa-031c781b832a","password":"****"}

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fa7cffc-8b26-4db7-abcd-d8b7ab808ebd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e65457f9-84c2-4014-804a-83a59b1383c1"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-5ddd4e9a-5eae-4a7c-a9af-16aa67b625d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ddd4e9a-5eae-4a7c-a9af-16aa67b625d5
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ddd4e9a-5eae-4a7c-a9af-16aa67b625d5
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-5ddd4e9a-5eae-4a7c-a9af-16aa67b625d5"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3339961c-1a0b-4717-a5c8-c93a111c5841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3339961c-1a0b-4717-a5c8-c93a111c5841
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3339961c-1a0b-4717-a5c8-c93a111c5841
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
correlation: qa-2507bc4a-8ed7-4cab-84ae-30764fbc9cee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2507bc4a-8ed7-4cab-84ae-30764fbc9cee
Content-Type: application/json

--- request body ---
{"handle":"qa-031c781b832a","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2507bc4a-8ed7-4cab-84ae-30764fbc9cee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2507bc4a-8ed7-4cab-84ae-30764fbc9cee"}
```
