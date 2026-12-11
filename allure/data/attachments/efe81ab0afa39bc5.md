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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-087deb8b-cd79-4aed-9e2a-229621eba7d6` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-70a71981-adb1-4d91-878e-68a7b4ba405a` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-8d4f4a96-4b71-465c-acc2-a29fb1553dfa` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ecf10c7c-ab90-49f1-8497-b75e888816f7` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-6870b383-b471-4b09-af6c-b58902d32fc1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-087deb8b-cd79-4aed-9e2a-229621eba7d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-087deb8b-cd79-4aed-9e2a-229621eba7d6
Content-Type: application/json

--- request body ---
{"handle":"qa-1669ee86c272","displayName":"QA 1669ee86c272","password":"****","region":"in"}

--- response: 201 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-087deb8b-cd79-4aed-9e2a-229621eba7d6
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
Location: /v1/accounts/qa-1669ee86c272
X-Served-Region: in
Content-Length: 181

{"id":"acc_c7338595-13c9-4938-adc1-e9e754b118d4","handle":"qa-1669ee86c272","displayName":"QA 1669ee86c272","region":"in","role":"user","createdAt":"2026-12-11T18:22:09.355159049Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-70a71981-adb1-4d91-878e-68a7b4ba405a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70a71981-adb1-4d91-878e-68a7b4ba405a
Content-Type: application/json

--- request body ---
{"handle":"qa-1669ee86c272","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-70a71981-adb1-4d91-878e-68a7b4ba405a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7338595-13c9-4938-adc1-e9e754b118d4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8d4f4a96-4b71-465c-acc2-a29fb1553dfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d4f4a96-4b71-465c-acc2-a29fb1553dfa
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d4f4a96-4b71-465c-acc2-a29fb1553dfa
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

{"id":"acc_c7338595-13c9-4938-adc1-e9e754b118d4","handle":"qa-1669ee86c272","displayName":"QA 1669ee86c272","region":"in","role":"user","createdAt":"2026-12-11T18:22:09.355159049Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ecf10c7c-ab90-49f1-8497-b75e888816f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecf10c7c-ab90-49f1-8497-b75e888816f7
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ecf10c7c-ab90-49f1-8497-b75e888816f7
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
correlation: qa-6870b383-b471-4b09-af6c-b58902d32fc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6870b383-b471-4b09-af6c-b58902d32fc1
Content-Type: application/json

--- request body ---
{"handle":"qa-1669ee86c272","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6870b383-b471-4b09-af6c-b58902d32fc1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6870b383-b471-4b09-af6c-b58902d32fc1"}
```
