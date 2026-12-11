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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-58f949ec-dbcf-41c5-adcf-95fac621bd69` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-eae271fe-bde9-421d-b79f-13afd9c6e47f` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 11 | `qa-41e5f0ea-3d86-42ee-ba62-fb1ef8d1b649` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-ed970669-4351-48d7-bf8b-cd51a473a234` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-50b6473b-2260-49b6-baa5-08623259dafe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-58f949ec-dbcf-41c5-adcf-95fac621bd69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58f949ec-dbcf-41c5-adcf-95fac621bd69
Content-Type: application/json

--- request body ---
{"handle":"qa-35a95f1a5cb0","displayName":"QA 35a95f1a5cb0","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-58f949ec-dbcf-41c5-adcf-95fac621bd69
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
Location: /v1/accounts/qa-35a95f1a5cb0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95e74b66-6b84-4c13-a502-d4eac7c61826","handle":"qa-35a95f1a5cb0","displayName":"QA 35a95f1a5cb0","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.826635429Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-eae271fe-bde9-421d-b79f-13afd9c6e47f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eae271fe-bde9-421d-b79f-13afd9c6e47f
Content-Type: application/json

--- request body ---
{"handle":"qa-35a95f1a5cb0","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-eae271fe-bde9-421d-b79f-13afd9c6e47f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95e74b66-6b84-4c13-a502-d4eac7c61826"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-41e5f0ea-3d86-42ee-ba62-fb1ef8d1b649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41e5f0ea-3d86-42ee-ba62-fb1ef8d1b649
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41e5f0ea-3d86-42ee-ba62-fb1ef8d1b649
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-41e5f0ea-3d86-42ee-ba62-fb1ef8d1b649"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed970669-4351-48d7-bf8b-cd51a473a234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed970669-4351-48d7-bf8b-cd51a473a234
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed970669-4351-48d7-bf8b-cd51a473a234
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
correlation: qa-50b6473b-2260-49b6-baa5-08623259dafe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b6473b-2260-49b6-baa5-08623259dafe
Content-Type: application/json

--- request body ---
{"handle":"qa-35a95f1a5cb0","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50b6473b-2260-49b6-baa5-08623259dafe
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-50b6473b-2260-49b6-baa5-08623259dafe"}
```
