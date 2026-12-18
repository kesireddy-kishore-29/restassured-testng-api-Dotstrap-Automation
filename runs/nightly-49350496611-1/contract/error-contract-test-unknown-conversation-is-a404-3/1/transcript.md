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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-a4daee92-1e61-4258-ba68-57d0b5ab1a8b` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-59bc1ea7-a606-4208-a720-c19d101b1572` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 30 | `qa-4d06592c-4c6f-4dcd-844e-aa848389ae26` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-8e469907-6245-44a4-b38b-df5f19837410` |
| 5 | `POST /v1/auth/token` | 401 | 3 | `qa-f0d93dda-a124-4c10-9b67-492e9c1946eb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a4daee92-1e61-4258-ba68-57d0b5ab1a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4daee92-1e61-4258-ba68-57d0b5ab1a8b
Content-Type: application/json

--- request body ---
{"handle":"qa-0eb1e50161cb","displayName":"QA 0eb1e50161cb","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4daee92-1e61-4258-ba68-57d0b5ab1a8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-0eb1e50161cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ac41bcf-579d-4e08-a86c-ff838baa382f","handle":"qa-0eb1e50161cb","displayName":"QA 0eb1e50161cb","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.270927720Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-59bc1ea7-a606-4208-a720-c19d101b1572

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59bc1ea7-a606-4208-a720-c19d101b1572
Content-Type: application/json

--- request body ---
{"handle":"qa-0eb1e50161cb","password":"****"}

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-59bc1ea7-a606-4208-a720-c19d101b1572
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ac41bcf-579d-4e08-a86c-ff838baa382f"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-4d06592c-4c6f-4dcd-844e-aa848389ae26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d06592c-4c6f-4dcd-844e-aa848389ae26
Content-Type: application/json

--- response: 404 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d06592c-4c6f-4dcd-844e-aa848389ae26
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-4d06592c-4c6f-4dcd-844e-aa848389ae26"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e469907-6245-44a4-b38b-df5f19837410

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e469907-6245-44a4-b38b-df5f19837410
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e469907-6245-44a4-b38b-df5f19837410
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
correlation: qa-f0d93dda-a124-4c10-9b67-492e9c1946eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0d93dda-a124-4c10-9b67-492e9c1946eb
Content-Type: application/json

--- request body ---
{"handle":"qa-0eb1e50161cb","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0d93dda-a124-4c10-9b67-492e9c1946eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0d93dda-a124-4c10-9b67-492e9c1946eb"}
```
