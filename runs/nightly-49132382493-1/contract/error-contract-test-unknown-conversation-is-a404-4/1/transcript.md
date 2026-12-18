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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-c95b0bb7-61da-4014-98c7-b310ebfbdc5f` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-1591670b-372b-4e44-9c6e-003e1718638c` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 11 | `qa-1543a7ce-9ec7-47d6-a084-aba92b9c12eb` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5e7b51d5-9709-4020-98d1-17a81c6cb573` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-eb6937ee-538e-4b7b-a98d-065cfbcd9885` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c95b0bb7-61da-4014-98c7-b310ebfbdc5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c95b0bb7-61da-4014-98c7-b310ebfbdc5f
Content-Type: application/json

--- request body ---
{"handle":"qa-b63cf7e6e574","displayName":"QA b63cf7e6e574","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c95b0bb7-61da-4014-98c7-b310ebfbdc5f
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
Location: /v1/accounts/qa-b63cf7e6e574
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71ff62c5-9a78-4b94-852e-227848e09b57","handle":"qa-b63cf7e6e574","displayName":"QA b63cf7e6e574","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.557672868Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1591670b-372b-4e44-9c6e-003e1718638c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1591670b-372b-4e44-9c6e-003e1718638c
Content-Type: application/json

--- request body ---
{"handle":"qa-b63cf7e6e574","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1591670b-372b-4e44-9c6e-003e1718638c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71ff62c5-9a78-4b94-852e-227848e09b57"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-1543a7ce-9ec7-47d6-a084-aba92b9c12eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1543a7ce-9ec7-47d6-a084-aba92b9c12eb
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1543a7ce-9ec7-47d6-a084-aba92b9c12eb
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-1543a7ce-9ec7-47d6-a084-aba92b9c12eb"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e7b51d5-9709-4020-98d1-17a81c6cb573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e7b51d5-9709-4020-98d1-17a81c6cb573
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e7b51d5-9709-4020-98d1-17a81c6cb573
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
correlation: qa-eb6937ee-538e-4b7b-a98d-065cfbcd9885

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb6937ee-538e-4b7b-a98d-065cfbcd9885
Content-Type: application/json

--- request body ---
{"handle":"qa-b63cf7e6e574","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb6937ee-538e-4b7b-a98d-065cfbcd9885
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb6937ee-538e-4b7b-a98d-065cfbcd9885"}
```
