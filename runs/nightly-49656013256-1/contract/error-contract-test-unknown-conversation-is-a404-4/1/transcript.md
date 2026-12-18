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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-d9c3afc2-3ed7-45c2-930b-131fbd8605e7` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-4a7b7060-d1c9-47d1-8956-ce66412b464c` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 9 | `qa-c5bca716-24f1-4450-b07a-ac70aac18fe9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-2969391a-1514-4b21-b5e7-fa81d8479552` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-e8179cea-7090-4919-a854-25c09885530a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d9c3afc2-3ed7-45c2-930b-131fbd8605e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9c3afc2-3ed7-45c2-930b-131fbd8605e7
Content-Type: application/json

--- request body ---
{"handle":"qa-dc6d1555928c","displayName":"QA dc6d1555928c","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9c3afc2-3ed7-45c2-930b-131fbd8605e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Location: /v1/accounts/qa-dc6d1555928c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2dfe970c-2869-4b3e-bb04-cfcbff604b8e","handle":"qa-dc6d1555928c","displayName":"QA dc6d1555928c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.654292775Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4a7b7060-d1c9-47d1-8956-ce66412b464c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a7b7060-d1c9-47d1-8956-ce66412b464c
Content-Type: application/json

--- request body ---
{"handle":"qa-dc6d1555928c","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a7b7060-d1c9-47d1-8956-ce66412b464c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dfe970c-2869-4b3e-bb04-cfcbff604b8e"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-c5bca716-24f1-4450-b07a-ac70aac18fe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5bca716-24f1-4450-b07a-ac70aac18fe9
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5bca716-24f1-4450-b07a-ac70aac18fe9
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-c5bca716-24f1-4450-b07a-ac70aac18fe9"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2969391a-1514-4b21-b5e7-fa81d8479552

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2969391a-1514-4b21-b5e7-fa81d8479552
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2969391a-1514-4b21-b5e7-fa81d8479552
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
correlation: qa-e8179cea-7090-4919-a854-25c09885530a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8179cea-7090-4919-a854-25c09885530a
Content-Type: application/json

--- request body ---
{"handle":"qa-dc6d1555928c","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8179cea-7090-4919-a854-25c09885530a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e8179cea-7090-4919-a854-25c09885530a"}
```
