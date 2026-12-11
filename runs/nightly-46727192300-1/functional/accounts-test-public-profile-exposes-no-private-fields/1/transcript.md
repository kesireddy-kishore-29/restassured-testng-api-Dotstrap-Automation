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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-af812f4a-71f0-4080-89cb-e9e6c5127e8d` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-4cbcf9c7-3913-4a7f-aa1e-549d02767d50` |
| 3 | `POST /v1/auth/token` | 200 | 8 | `qa-c383972b-8f4d-4999-b651-6519208bb3e7` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 11 | `qa-f5f5bf70-b382-46ad-b1d0-e876d17ce1f9` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-38d36ee4-f0a9-46f4-941e-d442a08ee112` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-d42880aa-9012-4523-b86d-1fc061caf202` |
| 7 | `POST /v1/auth/token` | 200 | 13 | `qa-6dd00233-7a6f-43bd-b005-ac7581ba7f46` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ea1d0fc0-e1f4-44ba-89ea-3e20834a3458` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-d27bf8dd-b7fc-4f2f-8855-505cef5a84b2` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-92ded268-b936-4907-a399-ef0b0df65fa7` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-84e66cf7-c2a4-4991-9052-f3b1a0135969` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-af812f4a-71f0-4080-89cb-e9e6c5127e8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af812f4a-71f0-4080-89cb-e9e6c5127e8d
Content-Type: application/json

--- request body ---
{"handle":"qa-d44c5fa42d6f","displayName":"QA d44c5fa42d6f","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-af812f4a-71f0-4080-89cb-e9e6c5127e8d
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
Location: /v1/accounts/qa-d44c5fa42d6f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4fd9e8e1-5d21-4cfa-9f67-071bfb001c9d","handle":"qa-d44c5fa42d6f","displayName":"QA d44c5fa42d6f","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.996261252Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4cbcf9c7-3913-4a7f-aa1e-549d02767d50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cbcf9c7-3913-4a7f-aa1e-549d02767d50
Content-Type: application/json

--- request body ---
{"handle":"qa-c0cdd8e1b53e","displayName":"QA c0cdd8e1b53e","password":"****","region":"us"}

--- response: 201 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cbcf9c7-3913-4a7f-aa1e-549d02767d50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-c0cdd8e1b53e
X-Served-Region: us
Content-Length: 181

{"id":"acc_fda64ed7-78d4-4f10-a096-f377eea08f3e","handle":"qa-c0cdd8e1b53e","displayName":"QA c0cdd8e1b53e","region":"us","role":"user","createdAt":"2026-12-01T19:31:44.019456250Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c383972b-8f4d-4999-b651-6519208bb3e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c383972b-8f4d-4999-b651-6519208bb3e7
Content-Type: application/json

--- request body ---
{"handle":"qa-d44c5fa42d6f","password":"****"}

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-c383972b-8f4d-4999-b651-6519208bb3e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4fd9e8e1-5d21-4cfa-9f67-071bfb001c9d"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-c0cdd8e1b53e
correlation: qa-f5f5bf70-b382-46ad-b1d0-e876d17ce1f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5f5bf70-b382-46ad-b1d0-e876d17ce1f9
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5f5bf70-b382-46ad-b1d0-e876d17ce1f9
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

{"handle":"qa-c0cdd8e1b53e","displayName":"QA c0cdd8e1b53e","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-c0cdd8e1b53e
correlation: qa-38d36ee4-f0a9-46f4-941e-d442a08ee112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d36ee4-f0a9-46f4-941e-d442a08ee112
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-38d36ee4-f0a9-46f4-941e-d442a08ee112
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

{"handle":"qa-c0cdd8e1b53e","displayName":"QA c0cdd8e1b53e","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-c0cdd8e1b53e
correlation: qa-d42880aa-9012-4523-b86d-1fc061caf202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d42880aa-9012-4523-b86d-1fc061caf202
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d42880aa-9012-4523-b86d-1fc061caf202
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

{"handle":"qa-c0cdd8e1b53e","displayName":"QA c0cdd8e1b53e","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-6dd00233-7a6f-43bd-b005-ac7581ba7f46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dd00233-7a6f-43bd-b005-ac7581ba7f46
Content-Type: application/json

--- request body ---
{"handle":"qa-c0cdd8e1b53e","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6dd00233-7a6f-43bd-b005-ac7581ba7f46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fda64ed7-78d4-4f10-a096-f377eea08f3e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea1d0fc0-e1f4-44ba-89ea-3e20834a3458

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea1d0fc0-e1f4-44ba-89ea-3e20834a3458
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea1d0fc0-e1f4-44ba-89ea-3e20834a3458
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
correlation: qa-d27bf8dd-b7fc-4f2f-8855-505cef5a84b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d27bf8dd-b7fc-4f2f-8855-505cef5a84b2
Content-Type: application/json

--- request body ---
{"handle":"qa-c0cdd8e1b53e","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d27bf8dd-b7fc-4f2f-8855-505cef5a84b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d27bf8dd-b7fc-4f2f-8855-505cef5a84b2"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-92ded268-b936-4907-a399-ef0b0df65fa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92ded268-b936-4907-a399-ef0b0df65fa7
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-92ded268-b936-4907-a399-ef0b0df65fa7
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
correlation: qa-84e66cf7-c2a4-4991-9052-f3b1a0135969

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84e66cf7-c2a4-4991-9052-f3b1a0135969
Content-Type: application/json

--- request body ---
{"handle":"qa-d44c5fa42d6f","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84e66cf7-c2a4-4991-9052-f3b1a0135969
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-84e66cf7-c2a4-4991-9052-f3b1a0135969"}
```
