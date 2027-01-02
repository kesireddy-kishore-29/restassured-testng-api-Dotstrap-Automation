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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-e0853c15-ab63-4242-83b7-a9c89450e183` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-525457da-cb32-4610-8de3-98f674c43bbe` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 9 | `qa-b9b2646d-315c-433a-a825-4ff9f917bee3` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-2cb6ce07-580f-45e4-898b-0e904e8b7579` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-d7486f27-4bc8-440f-8ca0-1a331ae78dcb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0853c15-ab63-4242-83b7-a9c89450e183

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0853c15-ab63-4242-83b7-a9c89450e183
Content-Type: application/json

--- request body ---
{"handle":"qa-4ca09a0a70a9","displayName":"QA 4ca09a0a70a9","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0853c15-ab63-4242-83b7-a9c89450e183
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Location: /v1/accounts/qa-4ca09a0a70a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df9a1a1b-70f6-4972-a4d1-bc8c81fbad21","handle":"qa-4ca09a0a70a9","displayName":"QA 4ca09a0a70a9","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.903968030Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-525457da-cb32-4610-8de3-98f674c43bbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525457da-cb32-4610-8de3-98f674c43bbe
Content-Type: application/json

--- request body ---
{"handle":"qa-4ca09a0a70a9","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-525457da-cb32-4610-8de3-98f674c43bbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df9a1a1b-70f6-4972-a4d1-bc8c81fbad21"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-b9b2646d-315c-433a-a825-4ff9f917bee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b2646d-315c-433a-a825-4ff9f917bee3
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9b2646d-315c-433a-a825-4ff9f917bee3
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-b9b2646d-315c-433a-a825-4ff9f917bee3"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cb6ce07-580f-45e4-898b-0e904e8b7579

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cb6ce07-580f-45e4-898b-0e904e8b7579
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cb6ce07-580f-45e4-898b-0e904e8b7579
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
correlation: qa-d7486f27-4bc8-440f-8ca0-1a331ae78dcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7486f27-4bc8-440f-8ca0-1a331ae78dcb
Content-Type: application/json

--- request body ---
{"handle":"qa-4ca09a0a70a9","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7486f27-4bc8-440f-8ca0-1a331ae78dcb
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7486f27-4bc8-440f-8ca0-1a331ae78dcb"}
```
