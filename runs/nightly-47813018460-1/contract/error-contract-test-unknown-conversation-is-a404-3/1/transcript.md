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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-1ce31f92-ef62-4269-a3c0-1edf8e4cd3ca` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-e1fec89f-8c74-4017-a230-2f45c7a9485b` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 12 | `qa-53cf3e70-5d25-49f8-80ab-d48cf4039f71` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b10605e6-88d2-42b4-97f1-2bdd3e281b35` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-9341188b-f7f3-4f6f-8120-c43024840d0b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ce31f92-ef62-4269-a3c0-1edf8e4cd3ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce31f92-ef62-4269-a3c0-1edf8e4cd3ca
Content-Type: application/json

--- request body ---
{"handle":"qa-2f981fe9966b","displayName":"QA 2f981fe9966b","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ce31f92-ef62-4269-a3c0-1edf8e4cd3ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 5
Location: /v1/accounts/qa-2f981fe9966b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed00b8b2-3e5e-4f6b-b9b0-2c2f47e71c95","handle":"qa-2f981fe9966b","displayName":"QA 2f981fe9966b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.175816022Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e1fec89f-8c74-4017-a230-2f45c7a9485b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1fec89f-8c74-4017-a230-2f45c7a9485b
Content-Type: application/json

--- request body ---
{"handle":"qa-2f981fe9966b","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1fec89f-8c74-4017-a230-2f45c7a9485b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed00b8b2-3e5e-4f6b-b9b0-2c2f47e71c95"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-53cf3e70-5d25-49f8-80ab-d48cf4039f71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53cf3e70-5d25-49f8-80ab-d48cf4039f71
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53cf3e70-5d25-49f8-80ab-d48cf4039f71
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-53cf3e70-5d25-49f8-80ab-d48cf4039f71"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b10605e6-88d2-42b4-97f1-2bdd3e281b35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b10605e6-88d2-42b4-97f1-2bdd3e281b35
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b10605e6-88d2-42b4-97f1-2bdd3e281b35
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
correlation: qa-9341188b-f7f3-4f6f-8120-c43024840d0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9341188b-f7f3-4f6f-8120-c43024840d0b
Content-Type: application/json

--- request body ---
{"handle":"qa-2f981fe9966b","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9341188b-f7f3-4f6f-8120-c43024840d0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9341188b-f7f3-4f6f-8120-c43024840d0b"}
```
