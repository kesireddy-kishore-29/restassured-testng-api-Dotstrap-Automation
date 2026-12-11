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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-66677cd5-4022-472f-ab40-bb1fcd0bcd49` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-46797369-d182-4c73-bc1c-a4e29eb8621f` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 7 | `qa-f795099b-0139-45ab-ac87-895e37e34d74` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-b3af8fda-f250-4a7c-bd2a-2bf6a73e28a8` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-0c81d51b-8401-4316-893e-ebc4860fc368` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66677cd5-4022-472f-ab40-bb1fcd0bcd49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66677cd5-4022-472f-ab40-bb1fcd0bcd49
Content-Type: application/json

--- request body ---
{"handle":"qa-710b089b1d84","displayName":"QA 710b089b1d84","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-66677cd5-4022-472f-ab40-bb1fcd0bcd49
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
Location: /v1/accounts/qa-710b089b1d84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e85ebebc-241d-4c73-a49b-a42227807bce","handle":"qa-710b089b1d84","displayName":"QA 710b089b1d84","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.501389482Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-46797369-d182-4c73-bc1c-a4e29eb8621f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46797369-d182-4c73-bc1c-a4e29eb8621f
Content-Type: application/json

--- request body ---
{"handle":"qa-710b089b1d84","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-46797369-d182-4c73-bc1c-a4e29eb8621f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e85ebebc-241d-4c73-a49b-a42227807bce"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-f795099b-0139-45ab-ac87-895e37e34d74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f795099b-0139-45ab-ac87-895e37e34d74
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f795099b-0139-45ab-ac87-895e37e34d74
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-f795099b-0139-45ab-ac87-895e37e34d74"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3af8fda-f250-4a7c-bd2a-2bf6a73e28a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3af8fda-f250-4a7c-bd2a-2bf6a73e28a8
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3af8fda-f250-4a7c-bd2a-2bf6a73e28a8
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
correlation: qa-0c81d51b-8401-4316-893e-ebc4860fc368

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c81d51b-8401-4316-893e-ebc4860fc368
Content-Type: application/json

--- request body ---
{"handle":"qa-710b089b1d84","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c81d51b-8401-4316-893e-ebc4860fc368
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c81d51b-8401-4316-893e-ebc4860fc368"}
```
