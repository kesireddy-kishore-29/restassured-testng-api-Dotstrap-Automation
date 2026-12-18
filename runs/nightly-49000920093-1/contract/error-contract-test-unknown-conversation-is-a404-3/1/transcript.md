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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-7cebc493-1a93-46ba-8be5-7c49014f80c9` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-44d74314-e568-47bd-8426-5ad4e0aceec5` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 6 | `qa-b7b335da-5255-4e62-b809-02b507630829` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-88d244ac-604c-4ced-8004-23aaa6c3746a` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-8dd79185-c82b-43df-95c6-183af0b8fef4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7cebc493-1a93-46ba-8be5-7c49014f80c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cebc493-1a93-46ba-8be5-7c49014f80c9
Content-Type: application/json

--- request body ---
{"handle":"qa-0e544197c728","displayName":"QA 0e544197c728","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cebc493-1a93-46ba-8be5-7c49014f80c9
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
Location: /v1/accounts/qa-0e544197c728
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8db56fc1-3bff-4ebf-aac2-d71d417941cd","handle":"qa-0e544197c728","displayName":"QA 0e544197c728","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.426593247Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-44d74314-e568-47bd-8426-5ad4e0aceec5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44d74314-e568-47bd-8426-5ad4e0aceec5
Content-Type: application/json

--- request body ---
{"handle":"qa-0e544197c728","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-44d74314-e568-47bd-8426-5ad4e0aceec5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8db56fc1-3bff-4ebf-aac2-d71d417941cd"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-b7b335da-5255-4e62-b809-02b507630829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7b335da-5255-4e62-b809-02b507630829
Content-Type: application/json

--- response: 404 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7b335da-5255-4e62-b809-02b507630829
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-b7b335da-5255-4e62-b809-02b507630829"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88d244ac-604c-4ced-8004-23aaa6c3746a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88d244ac-604c-4ced-8004-23aaa6c3746a
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88d244ac-604c-4ced-8004-23aaa6c3746a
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
correlation: qa-8dd79185-c82b-43df-95c6-183af0b8fef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dd79185-c82b-43df-95c6-183af0b8fef4
Content-Type: application/json

--- request body ---
{"handle":"qa-0e544197c728","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8dd79185-c82b-43df-95c6-183af0b8fef4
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8dd79185-c82b-43df-95c6-183af0b8fef4"}
```
