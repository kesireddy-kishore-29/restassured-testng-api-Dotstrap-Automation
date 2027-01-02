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
| 1 | `POST /v1/accounts` | 201 | 366 | `qa-1217a0b1-0be2-4b23-bf15-909d03eadb82` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-9b718eeb-4dac-4995-8961-a6ab48e31f6d` |
| 3 | `GET /v1/accounts/me` | 200 | 52 | `qa-b7ea9ac8-52e0-4862-8f2d-bace86d2113f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-81ee0ed7-b868-45f5-b1b4-56b21c76a2fe` |
| 5 | `POST /v1/auth/token` | 401 | 26 | `qa-1129bb85-7126-4f15-8b81-60fb6502b3ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1217a0b1-0be2-4b23-bf15-909d03eadb82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1217a0b1-0be2-4b23-bf15-909d03eadb82
Content-Type: application/json

--- request body ---
{"handle":"qa-f4adc5dfce14","displayName":"QA f4adc5dfce14","password":"****","region":"in"}

--- response: 201 in 366 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1217a0b1-0be2-4b23-bf15-909d03eadb82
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
Location: /v1/accounts/qa-f4adc5dfce14
X-Served-Region: in
Content-Length: 181

{"id":"acc_b7134c3c-c309-4d1c-b0a5-c52baa0852da","handle":"qa-f4adc5dfce14","displayName":"QA f4adc5dfce14","region":"in","role":"user","createdAt":"2027-01-01T09:55:13.098552694Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9b718eeb-4dac-4995-8961-a6ab48e31f6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b718eeb-4dac-4995-8961-a6ab48e31f6d
Content-Type: application/json

--- request body ---
{"handle":"qa-f4adc5dfce14","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b718eeb-4dac-4995-8961-a6ab48e31f6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7134c3c-c309-4d1c-b0a5-c52baa0852da"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7ea9ac8-52e0-4862-8f2d-bace86d2113f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7ea9ac8-52e0-4862-8f2d-bace86d2113f
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7ea9ac8-52e0-4862-8f2d-bace86d2113f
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

{"id":"acc_b7134c3c-c309-4d1c-b0a5-c52baa0852da","handle":"qa-f4adc5dfce14","displayName":"QA f4adc5dfce14","region":"in","role":"user","createdAt":"2027-01-01T09:55:13.098552694Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81ee0ed7-b868-45f5-b1b4-56b21c76a2fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81ee0ed7-b868-45f5-b1b4-56b21c76a2fe
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81ee0ed7-b868-45f5-b1b4-56b21c76a2fe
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
correlation: qa-1129bb85-7126-4f15-8b81-60fb6502b3ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1129bb85-7126-4f15-8b81-60fb6502b3ed
Content-Type: application/json

--- request body ---
{"handle":"qa-f4adc5dfce14","password":"****"}

--- response: 401 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1129bb85-7126-4f15-8b81-60fb6502b3ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1129bb85-7126-4f15-8b81-60fb6502b3ed"}
```
