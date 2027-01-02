# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 366 | `qa-c0f38f29-6b52-41bc-bb52-4a896be63283` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-b5ce086a-3b9e-4510-bd88-f7a2c4357db6` |
| 3 | `GET /v1/admin/stats` | 403 | 21 | `qa-d797a475-3b49-4934-bf85-41fa6154e683` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b9992fca-a83d-4d11-9cd8-4822582ab559` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-0db24539-a0f9-473e-a340-29c67f370b64` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0f38f29-6b52-41bc-bb52-4a896be63283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0f38f29-6b52-41bc-bb52-4a896be63283
Content-Type: application/json

--- request body ---
{"handle":"qa-e692dc298777","displayName":"QA e692dc298777","password":"****","region":"eu"}

--- response: 201 in 366 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0f38f29-6b52-41bc-bb52-4a896be63283
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-e692dc298777
X-Served-Region: eu
Content-Length: 181

{"id":"acc_58b7ecfa-af55-4760-a4b5-7ef65e2781f2","handle":"qa-e692dc298777","displayName":"QA e692dc298777","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.715687918Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b5ce086a-3b9e-4510-bd88-f7a2c4357db6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ce086a-3b9e-4510-bd88-f7a2c4357db6
Content-Type: application/json

--- request body ---
{"handle":"qa-e692dc298777","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5ce086a-3b9e-4510-bd88-f7a2c4357db6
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_58b7ecfa-af55-4760-a4b5-7ef65e2781f2"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-d797a475-3b49-4934-bf85-41fa6154e683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d797a475-3b49-4934-bf85-41fa6154e683
Content-Type: application/json

--- response: 403 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d797a475-3b49-4934-bf85-41fa6154e683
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
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-d797a475-3b49-4934-bf85-41fa6154e683"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9992fca-a83d-4d11-9cd8-4822582ab559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9992fca-a83d-4d11-9cd8-4822582ab559
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9992fca-a83d-4d11-9cd8-4822582ab559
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
correlation: qa-0db24539-a0f9-473e-a340-29c67f370b64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0db24539-a0f9-473e-a340-29c67f370b64
Content-Type: application/json

--- request body ---
{"handle":"qa-e692dc298777","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0db24539-a0f9-473e-a340-29c67f370b64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0db24539-a0f9-473e-a340-29c67f370b64"}
```
