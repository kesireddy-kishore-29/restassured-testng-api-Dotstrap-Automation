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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-421fa7ee-cd68-4728-90d8-eb223fc4cbff` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-a5664c0f-f9e8-4cd7-8fc3-9928d044b761` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 11 | `qa-9f71607e-dfc8-4797-9eec-b7c3a48aad43` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7a34fe05-306f-4f3a-9f52-ad4a99c4d994` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-a4ee0baf-3284-4a27-b45d-e32a79f600b4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-421fa7ee-cd68-4728-90d8-eb223fc4cbff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-421fa7ee-cd68-4728-90d8-eb223fc4cbff
Content-Type: application/json

--- request body ---
{"handle":"qa-672d1ff33341","displayName":"QA 672d1ff33341","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-421fa7ee-cd68-4728-90d8-eb223fc4cbff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Location: /v1/accounts/qa-672d1ff33341
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8c678d7c-f42a-4157-bf60-b7e332488ee2","handle":"qa-672d1ff33341","displayName":"QA 672d1ff33341","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.702396260Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a5664c0f-f9e8-4cd7-8fc3-9928d044b761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5664c0f-f9e8-4cd7-8fc3-9928d044b761
Content-Type: application/json

--- request body ---
{"handle":"qa-672d1ff33341","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5664c0f-f9e8-4cd7-8fc3-9928d044b761
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8c678d7c-f42a-4157-bf60-b7e332488ee2"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-9f71607e-dfc8-4797-9eec-b7c3a48aad43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f71607e-dfc8-4797-9eec-b7c3a48aad43
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f71607e-dfc8-4797-9eec-b7c3a48aad43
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-9f71607e-dfc8-4797-9eec-b7c3a48aad43"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7a34fe05-306f-4f3a-9f52-ad4a99c4d994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a34fe05-306f-4f3a-9f52-ad4a99c4d994
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7a34fe05-306f-4f3a-9f52-ad4a99c4d994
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
correlation: qa-a4ee0baf-3284-4a27-b45d-e32a79f600b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ee0baf-3284-4a27-b45d-e32a79f600b4
Content-Type: application/json

--- request body ---
{"handle":"qa-672d1ff33341","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4ee0baf-3284-4a27-b45d-e32a79f600b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4ee0baf-3284-4a27-b45d-e32a79f600b4"}
```
