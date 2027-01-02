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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-69723cd5-36b2-4ba4-b6bd-73ac83f30cee` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-869dff07-a6a1-4ae2-8515-8df7b6ad465a` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 22 | `qa-b0bac6c6-8491-46f4-8e76-b6e62cf0aa08` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-fd2ca0fb-ad9c-451a-8ee7-681272678297` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-9fb7c4aa-296b-4c10-9c31-d46a44eadf76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-69723cd5-36b2-4ba4-b6bd-73ac83f30cee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69723cd5-36b2-4ba4-b6bd-73ac83f30cee
Content-Type: application/json

--- request body ---
{"handle":"qa-311157ef0bf0","displayName":"QA 311157ef0bf0","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-69723cd5-36b2-4ba4-b6bd-73ac83f30cee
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
Location: /v1/accounts/qa-311157ef0bf0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8b64d7c-054a-4798-a44f-c41f03f736a7","handle":"qa-311157ef0bf0","displayName":"QA 311157ef0bf0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.189597012Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-869dff07-a6a1-4ae2-8515-8df7b6ad465a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-869dff07-a6a1-4ae2-8515-8df7b6ad465a
Content-Type: application/json

--- request body ---
{"handle":"qa-311157ef0bf0","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-869dff07-a6a1-4ae2-8515-8df7b6ad465a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8b64d7c-054a-4798-a44f-c41f03f736a7"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-b0bac6c6-8491-46f4-8e76-b6e62cf0aa08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0bac6c6-8491-46f4-8e76-b6e62cf0aa08
Content-Type: application/json

--- response: 404 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0bac6c6-8491-46f4-8e76-b6e62cf0aa08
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-b0bac6c6-8491-46f4-8e76-b6e62cf0aa08"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd2ca0fb-ad9c-451a-8ee7-681272678297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd2ca0fb-ad9c-451a-8ee7-681272678297
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd2ca0fb-ad9c-451a-8ee7-681272678297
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
correlation: qa-9fb7c4aa-296b-4c10-9c31-d46a44eadf76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fb7c4aa-296b-4c10-9c31-d46a44eadf76
Content-Type: application/json

--- request body ---
{"handle":"qa-311157ef0bf0","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9fb7c4aa-296b-4c10-9c31-d46a44eadf76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9fb7c4aa-296b-4c10-9c31-d46a44eadf76"}
```
