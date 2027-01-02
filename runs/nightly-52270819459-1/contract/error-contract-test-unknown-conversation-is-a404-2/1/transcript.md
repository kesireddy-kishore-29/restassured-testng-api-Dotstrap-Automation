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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-02ffa7b9-0270-47c4-ae1c-ecdbfe680829` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-cc1aad9d-a362-4bf1-8b36-bf2ac21f34f3` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 18 | `qa-6e3990fd-e11c-4711-9614-b3827288d77a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-48055482-3df6-456c-83fd-29035f72976c` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-afb7e0ff-fe90-4ebf-a709-83987624b936` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-02ffa7b9-0270-47c4-ae1c-ecdbfe680829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02ffa7b9-0270-47c4-ae1c-ecdbfe680829
Content-Type: application/json

--- request body ---
{"handle":"qa-72946f1ad6dc","displayName":"QA 72946f1ad6dc","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-02ffa7b9-0270-47c4-ae1c-ecdbfe680829
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Location: /v1/accounts/qa-72946f1ad6dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_44fe6bd3-61ad-445e-b2eb-00a8225f6fcd","handle":"qa-72946f1ad6dc","displayName":"QA 72946f1ad6dc","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.579595589Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cc1aad9d-a362-4bf1-8b36-bf2ac21f34f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc1aad9d-a362-4bf1-8b36-bf2ac21f34f3
Content-Type: application/json

--- request body ---
{"handle":"qa-72946f1ad6dc","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc1aad9d-a362-4bf1-8b36-bf2ac21f34f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_44fe6bd3-61ad-445e-b2eb-00a8225f6fcd"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-6e3990fd-e11c-4711-9614-b3827288d77a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e3990fd-e11c-4711-9614-b3827288d77a
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e3990fd-e11c-4711-9614-b3827288d77a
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-6e3990fd-e11c-4711-9614-b3827288d77a"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48055482-3df6-456c-83fd-29035f72976c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48055482-3df6-456c-83fd-29035f72976c
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48055482-3df6-456c-83fd-29035f72976c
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
correlation: qa-afb7e0ff-fe90-4ebf-a709-83987624b936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afb7e0ff-fe90-4ebf-a709-83987624b936
Content-Type: application/json

--- request body ---
{"handle":"qa-72946f1ad6dc","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afb7e0ff-fe90-4ebf-a709-83987624b936
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afb7e0ff-fe90-4ebf-a709-83987624b936"}
```
