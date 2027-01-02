# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 463 | `qa-3b1b3c5a-33c9-41b5-bac0-1fedd674d008` |
| 2 | `POST /v1/auth/token` | 200 | 76 | `qa-43e6f7b0-b34c-4811-bd4d-de8f54b1f33e` |
| 3 | `GET /v1/accounts/me` | 200 | 45 | `qa-dea772a8-6028-4f78-8a97-7ba0e13a85a6` |
| 4 | `GET /v1/accounts/me` | 200 | 21 | `qa-12a22e6b-6bf0-4af3-b56e-cd301898823d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-8a6c01a8-8a3e-4c9f-9fbb-4512bef153a6` |
| 6 | `POST /v1/auth/token` | 401 | 19 | `qa-d5d80ca0-49c9-484b-bdeb-015d869e960a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b1b3c5a-33c9-41b5-bac0-1fedd674d008

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b1b3c5a-33c9-41b5-bac0-1fedd674d008
Content-Type: application/json

--- request body ---
{"handle":"qa-df7cd8e57dc9","displayName":"QA df7cd8e57dc9","password":"****","region":"eu"}

--- response: 201 in 463 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b1b3c5a-33c9-41b5-bac0-1fedd674d008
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
Location: /v1/accounts/qa-df7cd8e57dc9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_478f30b0-eca8-4a35-95ff-f73d49e9fe39","handle":"qa-df7cd8e57dc9","displayName":"QA df7cd8e57dc9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.032913447Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-43e6f7b0-b34c-4811-bd4d-de8f54b1f33e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43e6f7b0-b34c-4811-bd4d-de8f54b1f33e
Content-Type: application/json

--- request body ---
{"handle":"qa-df7cd8e57dc9","password":"****"}

--- response: 200 in 76 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-43e6f7b0-b34c-4811-bd4d-de8f54b1f33e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_478f30b0-eca8-4a35-95ff-f73d49e9fe39"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-dea772a8-6028-4f78-8a97-7ba0e13a85a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dea772a8-6028-4f78-8a97-7ba0e13a85a6
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-dea772a8-6028-4f78-8a97-7ba0e13a85a6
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

{"id":"acc_478f30b0-eca8-4a35-95ff-f73d49e9fe39","handle":"qa-df7cd8e57dc9","displayName":"QA df7cd8e57dc9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.032913447Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-12a22e6b-6bf0-4af3-b56e-cd301898823d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12a22e6b-6bf0-4af3-b56e-cd301898823d
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-12a22e6b-6bf0-4af3-b56e-cd301898823d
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

{"id":"acc_478f30b0-eca8-4a35-95ff-f73d49e9fe39","handle":"qa-df7cd8e57dc9","displayName":"QA df7cd8e57dc9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.032913447Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a6c01a8-8a3e-4c9f-9fbb-4512bef153a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a6c01a8-8a3e-4c9f-9fbb-4512bef153a6
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a6c01a8-8a3e-4c9f-9fbb-4512bef153a6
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
correlation: qa-d5d80ca0-49c9-484b-bdeb-015d869e960a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5d80ca0-49c9-484b-bdeb-015d869e960a
Content-Type: application/json

--- request body ---
{"handle":"qa-df7cd8e57dc9","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5d80ca0-49c9-484b-bdeb-015d869e960a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d5d80ca0-49c9-484b-bdeb-015d869e960a"}
```
