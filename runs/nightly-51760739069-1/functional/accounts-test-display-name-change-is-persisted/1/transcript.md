# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 361 | `qa-4abd65a3-5ef0-4034-bc7f-02206df28e3b` |
| 2 | `POST /v1/auth/token` | 200 | 43 | `qa-5fbafd9c-e4cd-4cdc-a9c0-7751213211b7` |
| 3 | `PATCH /v1/accounts/me` | 200 | 31 | `qa-dbff7646-d660-4c09-8286-be58a8d4d726` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-4ae21b97-f12e-4ee2-bb0a-7c9391649071` |
| 5 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ba399233-7255-4005-867e-61d23d2ac799` |
| 6 | `POST /v1/auth/token` | 401 | 21 | `qa-2ebd27df-3e31-4f33-b875-5714e9a806fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4abd65a3-5ef0-4034-bc7f-02206df28e3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4abd65a3-5ef0-4034-bc7f-02206df28e3b
Content-Type: application/json

--- request body ---
{"handle":"qa-918656fcaf16","displayName":"QA 918656fcaf16","password":"****","region":"eu"}

--- response: 201 in 361 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-4abd65a3-5ef0-4034-bc7f-02206df28e3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-918656fcaf16
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9b4e5332-a48a-4439-9fc4-770b117c84ee","handle":"qa-918656fcaf16","displayName":"QA 918656fcaf16","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.391313529Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5fbafd9c-e4cd-4cdc-a9c0-7751213211b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fbafd9c-e4cd-4cdc-a9c0-7751213211b7
Content-Type: application/json

--- request body ---
{"handle":"qa-918656fcaf16","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fbafd9c-e4cd-4cdc-a9c0-7751213211b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9b4e5332-a48a-4439-9fc4-770b117c84ee"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-dbff7646-d660-4c09-8286-be58a8d4d726

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbff7646-d660-4c09-8286-be58a8d4d726
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbff7646-d660-4c09-8286-be58a8d4d726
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
Content-Length: 179

{"id":"acc_9b4e5332-a48a-4439-9fc4-770b117c84ee","handle":"qa-918656fcaf16","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.391313529Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4ae21b97-f12e-4ee2-bb0a-7c9391649071

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ae21b97-f12e-4ee2-bb0a-7c9391649071
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ae21b97-f12e-4ee2-bb0a-7c9391649071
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
Content-Length: 179

{"id":"acc_9b4e5332-a48a-4439-9fc4-770b117c84ee","handle":"qa-918656fcaf16","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.391313529Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba399233-7255-4005-867e-61d23d2ac799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba399233-7255-4005-867e-61d23d2ac799
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba399233-7255-4005-867e-61d23d2ac799
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2ebd27df-3e31-4f33-b875-5714e9a806fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ebd27df-3e31-4f33-b875-5714e9a806fc
Content-Type: application/json

--- request body ---
{"handle":"qa-918656fcaf16","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ebd27df-3e31-4f33-b875-5714e9a806fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ebd27df-3e31-4f33-b875-5714e9a806fc"}
```
