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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-1ea0c02e-79b5-41bf-a341-963d3f95b6fe` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-6423d1ce-9008-4e4d-bd05-26377eef3973` |
| 3 | `GET /v1/accounts/me` | 200 | 8 | `qa-b124712a-dde9-494d-92b6-2836f8e20d99` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a6753ecf-f415-4628-a187-bb23db1dbf02` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-8bf99cef-f098-4785-85e8-6dfafe2f1dcd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ea0c02e-79b5-41bf-a341-963d3f95b6fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ea0c02e-79b5-41bf-a341-963d3f95b6fe
Content-Type: application/json

--- request body ---
{"handle":"qa-80584c7754e1","displayName":"QA 80584c7754e1","password":"****","region":"in"}

--- response: 201 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ea0c02e-79b5-41bf-a341-963d3f95b6fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-80584c7754e1
X-Served-Region: in
Content-Length: 181

{"id":"acc_57db72d1-f126-4c2f-b53a-ac576e5d91a5","handle":"qa-80584c7754e1","displayName":"QA 80584c7754e1","region":"in","role":"user","createdAt":"2026-12-09T15:03:24.472163500Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6423d1ce-9008-4e4d-bd05-26377eef3973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6423d1ce-9008-4e4d-bd05-26377eef3973
Content-Type: application/json

--- request body ---
{"handle":"qa-80584c7754e1","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6423d1ce-9008-4e4d-bd05-26377eef3973
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57db72d1-f126-4c2f-b53a-ac576e5d91a5"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-b124712a-dde9-494d-92b6-2836f8e20d99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b124712a-dde9-494d-92b6-2836f8e20d99
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b124712a-dde9-494d-92b6-2836f8e20d99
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

{"id":"acc_57db72d1-f126-4c2f-b53a-ac576e5d91a5","handle":"qa-80584c7754e1","displayName":"QA 80584c7754e1","region":"in","role":"user","createdAt":"2026-12-09T15:03:24.472163500Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a6753ecf-f415-4628-a187-bb23db1dbf02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6753ecf-f415-4628-a187-bb23db1dbf02
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a6753ecf-f415-4628-a187-bb23db1dbf02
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
correlation: qa-8bf99cef-f098-4785-85e8-6dfafe2f1dcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf99cef-f098-4785-85e8-6dfafe2f1dcd
Content-Type: application/json

--- request body ---
{"handle":"qa-80584c7754e1","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bf99cef-f098-4785-85e8-6dfafe2f1dcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8bf99cef-f098-4785-85e8-6dfafe2f1dcd"}
```
