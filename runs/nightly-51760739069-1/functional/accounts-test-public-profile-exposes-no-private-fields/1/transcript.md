# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-921be506-4f47-4f2a-9300-010c21533957` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-720d0dfa-ec25-4b6d-92b0-c9a964f55cec` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-c255204e-78c4-4926-a7cc-be6f84004368` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-96c88ca6-4d1f-4fb1-9e0d-1872db8eda98` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-4551fef5-59c2-4933-94cf-1aa4f3e65454` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 13 | `qa-27267f83-759c-4d3b-bb24-4c0f53d02146` |
| 7 | `POST /v1/auth/token` | 200 | 8 | `qa-7221aa11-bb75-4068-ac1e-7b0b3564f80d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3b5ea83a-934d-4afb-9aa6-af20e7e5effd` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-ab819cce-870d-4257-8fca-3eaafd28826a` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1d5454d7-5043-4b52-9866-4249bc27867e` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-bd79662f-90e1-4ee2-95cf-44c954889f85` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-921be506-4f47-4f2a-9300-010c21533957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-921be506-4f47-4f2a-9300-010c21533957
Content-Type: application/json

--- request body ---
{"handle":"qa-50eb8a7b2904","displayName":"QA 50eb8a7b2904","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-921be506-4f47-4f2a-9300-010c21533957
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
Location: /v1/accounts/qa-50eb8a7b2904
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fbfd43cf-07e3-4927-9adf-58c9342a5b26","handle":"qa-50eb8a7b2904","displayName":"QA 50eb8a7b2904","region":"eu","role":"user","createdAt":"2026-12-25T09:11:04.128422446Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-720d0dfa-ec25-4b6d-92b0-c9a964f55cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-720d0dfa-ec25-4b6d-92b0-c9a964f55cec
Content-Type: application/json

--- request body ---
{"handle":"qa-2f214ae88936","displayName":"QA 2f214ae88936","password":"****","region":"us"}

--- response: 201 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-720d0dfa-ec25-4b6d-92b0-c9a964f55cec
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
Location: /v1/accounts/qa-2f214ae88936
X-Served-Region: us
Content-Length: 181

{"id":"acc_c235b070-6099-4f26-8697-b353df5876af","handle":"qa-2f214ae88936","displayName":"QA 2f214ae88936","region":"us","role":"user","createdAt":"2026-12-25T09:11:04.143332751Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c255204e-78c4-4926-a7cc-be6f84004368

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c255204e-78c4-4926-a7cc-be6f84004368
Content-Type: application/json

--- request body ---
{"handle":"qa-50eb8a7b2904","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-c255204e-78c4-4926-a7cc-be6f84004368
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fbfd43cf-07e3-4927-9adf-58c9342a5b26"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-2f214ae88936
correlation: qa-96c88ca6-4d1f-4fb1-9e0d-1872db8eda98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c88ca6-4d1f-4fb1-9e0d-1872db8eda98
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-96c88ca6-4d1f-4fb1-9e0d-1872db8eda98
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
Content-Length: 74

{"handle":"qa-2f214ae88936","displayName":"QA 2f214ae88936","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-2f214ae88936
correlation: qa-4551fef5-59c2-4933-94cf-1aa4f3e65454

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4551fef5-59c2-4933-94cf-1aa4f3e65454
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-4551fef5-59c2-4933-94cf-1aa4f3e65454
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
Content-Length: 74

{"handle":"qa-2f214ae88936","displayName":"QA 2f214ae88936","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-2f214ae88936
correlation: qa-27267f83-759c-4d3b-bb24-4c0f53d02146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27267f83-759c-4d3b-bb24-4c0f53d02146
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-27267f83-759c-4d3b-bb24-4c0f53d02146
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
Content-Length: 74

{"handle":"qa-2f214ae88936","displayName":"QA 2f214ae88936","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7221aa11-bb75-4068-ac1e-7b0b3564f80d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7221aa11-bb75-4068-ac1e-7b0b3564f80d
Content-Type: application/json

--- request body ---
{"handle":"qa-2f214ae88936","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-7221aa11-bb75-4068-ac1e-7b0b3564f80d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c235b070-6099-4f26-8697-b353df5876af"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3b5ea83a-934d-4afb-9aa6-af20e7e5effd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5ea83a-934d-4afb-9aa6-af20e7e5effd
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3b5ea83a-934d-4afb-9aa6-af20e7e5effd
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-ab819cce-870d-4257-8fca-3eaafd28826a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab819cce-870d-4257-8fca-3eaafd28826a
Content-Type: application/json

--- request body ---
{"handle":"qa-2f214ae88936","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab819cce-870d-4257-8fca-3eaafd28826a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab819cce-870d-4257-8fca-3eaafd28826a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d5454d7-5043-4b52-9866-4249bc27867e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d5454d7-5043-4b52-9866-4249bc27867e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d5454d7-5043-4b52-9866-4249bc27867e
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
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-bd79662f-90e1-4ee2-95cf-44c954889f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd79662f-90e1-4ee2-95cf-44c954889f85
Content-Type: application/json

--- request body ---
{"handle":"qa-50eb8a7b2904","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd79662f-90e1-4ee2-95cf-44c954889f85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd79662f-90e1-4ee2-95cf-44c954889f85"}
```
