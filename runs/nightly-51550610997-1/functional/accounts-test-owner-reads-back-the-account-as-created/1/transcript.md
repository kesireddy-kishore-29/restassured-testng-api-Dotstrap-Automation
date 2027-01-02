# Transcript: The owner reads back exactly what was created

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#ownerReadsBackTheAccountAsCreated` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-032424a1-2e49-4d06-839f-ad0528b99529` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-30638076-7f65-4778-af52-75bf4c96e0c9` |
| 3 | `GET /v1/accounts/me` | 200 | 8 | `qa-6259fb53-49f2-4626-b0f4-214eeba83cb6` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-9177df1c-29a2-4e3f-bbd7-de129a2dc082` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-b0b66ae6-e100-40b3-a473-cbca68331942` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-032424a1-2e49-4d06-839f-ad0528b99529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-032424a1-2e49-4d06-839f-ad0528b99529
Content-Type: application/json

--- request body ---
{"handle":"qa-9857284c4330","displayName":"QA 9857284c4330","password":"****","region":"in"}

--- response: 201 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-032424a1-2e49-4d06-839f-ad0528b99529
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-9857284c4330
X-Served-Region: in
Content-Length: 181

{"id":"acc_192816dc-c65d-43a3-be04-adf5f7121771","handle":"qa-9857284c4330","displayName":"QA 9857284c4330","region":"in","role":"user","createdAt":"2026-12-24T08:59:10.036170311Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-30638076-7f65-4778-af52-75bf4c96e0c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30638076-7f65-4778-af52-75bf4c96e0c9
Content-Type: application/json

--- request body ---
{"handle":"qa-9857284c4330","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-30638076-7f65-4778-af52-75bf4c96e0c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_192816dc-c65d-43a3-be04-adf5f7121771"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6259fb53-49f2-4626-b0f4-214eeba83cb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6259fb53-49f2-4626-b0f4-214eeba83cb6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6259fb53-49f2-4626-b0f4-214eeba83cb6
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
X-Served-Region: in
Content-Length: 181

{"id":"acc_192816dc-c65d-43a3-be04-adf5f7121771","handle":"qa-9857284c4330","displayName":"QA 9857284c4330","region":"in","role":"user","createdAt":"2026-12-24T08:59:10.036170311Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9177df1c-29a2-4e3f-bbd7-de129a2dc082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9177df1c-29a2-4e3f-bbd7-de129a2dc082
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9177df1c-29a2-4e3f-bbd7-de129a2dc082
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b0b66ae6-e100-40b3-a473-cbca68331942

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0b66ae6-e100-40b3-a473-cbca68331942
Content-Type: application/json

--- request body ---
{"handle":"qa-9857284c4330","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0b66ae6-e100-40b3-a473-cbca68331942
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0b66ae6-e100-40b3-a473-cbca68331942"}
```
