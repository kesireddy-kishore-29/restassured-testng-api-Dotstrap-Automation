# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-70b8824c-94d6-45aa-875b-f51816d8803d` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-54967ad2-4e2f-4930-b1f8-2084d414d1c6` |
| 3 | `GET /v1/accounts/me` | 200 | 9 | `qa-58a4174a-3a6c-4bb2-ade6-bea88650ef89` |
| 4 | `GET /v1/accounts/me` | 200 | 5 | `qa-6a23dca9-1df5-41f4-b0d9-47a6ca999c14` |
| 5 | `GET /v1/accounts/me` | 200 | 3 | `qa-4290a48a-465a-4fe0-8a97-2fb3be3c9063` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-f16bbe2d-6943-4e21-83b8-7a2a5348f06a` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-4ed3f399-e1af-45e0-9c66-25bc69def4fd` |
| 8 | `POST /v1/auth/token` | 200 | 7 | `qa-dd5f8e4c-62c7-43f5-8f40-f4a1538502ed` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-cd1961e5-8233-4dd4-b596-37c3e8d8e801` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-ca151801-ca6a-48e1-ae01-6b7802771936` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70b8824c-94d6-45aa-875b-f51816d8803d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70b8824c-94d6-45aa-875b-f51816d8803d
Content-Type: application/json

--- request body ---
{"handle":"qa-5f934f5e2cc5","displayName":"QA 5f934f5e2cc5","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-70b8824c-94d6-45aa-875b-f51816d8803d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-5f934f5e2cc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7be87b47-ab3f-4a3f-a84e-31d0ca02edab","handle":"qa-5f934f5e2cc5","displayName":"QA 5f934f5e2cc5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.413109585Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-54967ad2-4e2f-4930-b1f8-2084d414d1c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54967ad2-4e2f-4930-b1f8-2084d414d1c6
Content-Type: application/json

--- request body ---
{"handle":"qa-5f934f5e2cc5","password":"****","ttlSeconds":1}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-54967ad2-4e2f-4930-b1f8-2084d414d1c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_7be87b47-ab3f-4a3f-a84e-31d0ca02edab"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-58a4174a-3a6c-4bb2-ade6-bea88650ef89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58a4174a-3a6c-4bb2-ade6-bea88650ef89
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-58a4174a-3a6c-4bb2-ade6-bea88650ef89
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
Content-Length: 181

{"id":"acc_7be87b47-ab3f-4a3f-a84e-31d0ca02edab","handle":"qa-5f934f5e2cc5","displayName":"QA 5f934f5e2cc5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.413109585Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a23dca9-1df5-41f4-b0d9-47a6ca999c14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a23dca9-1df5-41f4-b0d9-47a6ca999c14
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a23dca9-1df5-41f4-b0d9-47a6ca999c14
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
Content-Length: 181

{"id":"acc_7be87b47-ab3f-4a3f-a84e-31d0ca02edab","handle":"qa-5f934f5e2cc5","displayName":"QA 5f934f5e2cc5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.413109585Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-4290a48a-465a-4fe0-8a97-2fb3be3c9063

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4290a48a-465a-4fe0-8a97-2fb3be3c9063
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-4290a48a-465a-4fe0-8a97-2fb3be3c9063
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
Content-Length: 181

{"id":"acc_7be87b47-ab3f-4a3f-a84e-31d0ca02edab","handle":"qa-5f934f5e2cc5","displayName":"QA 5f934f5e2cc5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.413109585Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-f16bbe2d-6943-4e21-83b8-7a2a5348f06a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f16bbe2d-6943-4e21-83b8-7a2a5348f06a
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f16bbe2d-6943-4e21-83b8-7a2a5348f06a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-f16bbe2d-6943-4e21-83b8-7a2a5348f06a"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-4ed3f399-e1af-45e0-9c66-25bc69def4fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ed3f399-e1af-45e0-9c66-25bc69def4fd
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ed3f399-e1af-45e0-9c66-25bc69def4fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-4ed3f399-e1af-45e0-9c66-25bc69def4fd"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-dd5f8e4c-62c7-43f5-8f40-f4a1538502ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd5f8e4c-62c7-43f5-8f40-f4a1538502ed
Content-Type: application/json

--- request body ---
{"handle":"qa-5f934f5e2cc5","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd5f8e4c-62c7-43f5-8f40-f4a1538502ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7be87b47-ab3f-4a3f-a84e-31d0ca02edab"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cd1961e5-8233-4dd4-b596-37c3e8d8e801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd1961e5-8233-4dd4-b596-37c3e8d8e801
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cd1961e5-8233-4dd4-b596-37c3e8d8e801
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ca151801-ca6a-48e1-ae01-6b7802771936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca151801-ca6a-48e1-ae01-6b7802771936
Content-Type: application/json

--- request body ---
{"handle":"qa-5f934f5e2cc5","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca151801-ca6a-48e1-ae01-6b7802771936
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ca151801-ca6a-48e1-ae01-6b7802771936"}
```
