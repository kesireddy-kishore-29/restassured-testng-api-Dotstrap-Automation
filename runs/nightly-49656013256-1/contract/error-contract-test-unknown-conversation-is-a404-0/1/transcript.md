# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-087e81b4-8c92-48de-a4a4-0194aa20a7b3` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-6baa633b-d887-4f45-8792-75677057f84a` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-ceb3a2ac-bcc8-42ff-90a3-287902ae162b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-5ddf166f-7fbe-441a-9335-ac12a22c22af` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-5b612009-4d33-421c-b3c2-e5528aa7bb96` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-087e81b4-8c92-48de-a4a4-0194aa20a7b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-087e81b4-8c92-48de-a4a4-0194aa20a7b3
Content-Type: application/json

--- request body ---
{"handle":"qa-a35613a9059a","displayName":"QA a35613a9059a","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-087e81b4-8c92-48de-a4a4-0194aa20a7b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 6
Location: /v1/accounts/qa-a35613a9059a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc445fef-417f-491a-b161-752e01d286e0","handle":"qa-a35613a9059a","displayName":"QA a35613a9059a","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.484264497Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6baa633b-d887-4f45-8792-75677057f84a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6baa633b-d887-4f45-8792-75677057f84a
Content-Type: application/json

--- request body ---
{"handle":"qa-a35613a9059a","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6baa633b-d887-4f45-8792-75677057f84a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc445fef-417f-491a-b161-752e01d286e0"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-ceb3a2ac-bcc8-42ff-90a3-287902ae162b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb3a2ac-bcc8-42ff-90a3-287902ae162b
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceb3a2ac-bcc8-42ff-90a3-287902ae162b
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-ceb3a2ac-bcc8-42ff-90a3-287902ae162b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ddf166f-7fbe-441a-9335-ac12a22c22af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ddf166f-7fbe-441a-9335-ac12a22c22af
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ddf166f-7fbe-441a-9335-ac12a22c22af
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
correlation: qa-5b612009-4d33-421c-b3c2-e5528aa7bb96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b612009-4d33-421c-b3c2-e5528aa7bb96
Content-Type: application/json

--- request body ---
{"handle":"qa-a35613a9059a","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b612009-4d33-421c-b3c2-e5528aa7bb96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b612009-4d33-421c-b3c2-e5528aa7bb96"}
```
