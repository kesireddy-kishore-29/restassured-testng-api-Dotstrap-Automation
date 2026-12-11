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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-8bfd04a8-094a-412e-a79e-f8b250f84f61` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-e615f2da-d50a-43ac-9eb6-529975b27069` |
| 3 | `POST /v1/auth/token` | 200 | 8 | `qa-04c15ae0-2f5e-4249-a435-4c9bc503b3d6` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-6e8542b3-91e9-4cff-8b3f-4f37ffef2519` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-d245b9c9-1a42-489e-8b04-0bf462f77f67` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 11 | `qa-4a710fd3-1331-47e3-9f3d-61c003178f45` |
| 7 | `POST /v1/auth/token` | 200 | 16 | `qa-02f4676e-f869-46d7-9cd8-156f7dd33b5e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6eab1a13-bd31-45a6-9b33-4824424dabb4` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-0837215b-e168-4c5a-9638-e06eecfe0a94` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-305ac782-da6a-4d59-ac2e-808658c4fbd9` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-36551e04-e771-4704-991c-1527eb946ff1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8bfd04a8-094a-412e-a79e-f8b250f84f61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bfd04a8-094a-412e-a79e-f8b250f84f61
Content-Type: application/json

--- request body ---
{"handle":"qa-0fc5ce8770a9","displayName":"QA 0fc5ce8770a9","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bfd04a8-094a-412e-a79e-f8b250f84f61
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
Location: /v1/accounts/qa-0fc5ce8770a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d317f86a-a55b-4862-adcd-567b5401f823","handle":"qa-0fc5ce8770a9","displayName":"QA 0fc5ce8770a9","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.639254122Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e615f2da-d50a-43ac-9eb6-529975b27069

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e615f2da-d50a-43ac-9eb6-529975b27069
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d71640d505","displayName":"QA a2d71640d505","password":"****","region":"us"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e615f2da-d50a-43ac-9eb6-529975b27069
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
Location: /v1/accounts/qa-a2d71640d505
X-Served-Region: us
Content-Length: 181

{"id":"acc_635c55fe-8dec-4795-ac5f-d12abfe36f6d","handle":"qa-a2d71640d505","displayName":"QA a2d71640d505","region":"us","role":"user","createdAt":"2026-12-05T10:53:44.669266682Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-04c15ae0-2f5e-4249-a435-4c9bc503b3d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04c15ae0-2f5e-4249-a435-4c9bc503b3d6
Content-Type: application/json

--- request body ---
{"handle":"qa-0fc5ce8770a9","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-04c15ae0-2f5e-4249-a435-4c9bc503b3d6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d317f86a-a55b-4862-adcd-567b5401f823"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-a2d71640d505
correlation: qa-6e8542b3-91e9-4cff-8b3f-4f37ffef2519

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e8542b3-91e9-4cff-8b3f-4f37ffef2519
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e8542b3-91e9-4cff-8b3f-4f37ffef2519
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

{"handle":"qa-a2d71640d505","displayName":"QA a2d71640d505","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-a2d71640d505
correlation: qa-d245b9c9-1a42-489e-8b04-0bf462f77f67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d245b9c9-1a42-489e-8b04-0bf462f77f67
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d245b9c9-1a42-489e-8b04-0bf462f77f67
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

{"handle":"qa-a2d71640d505","displayName":"QA a2d71640d505","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-a2d71640d505
correlation: qa-4a710fd3-1331-47e3-9f3d-61c003178f45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a710fd3-1331-47e3-9f3d-61c003178f45
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a710fd3-1331-47e3-9f3d-61c003178f45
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

{"handle":"qa-a2d71640d505","displayName":"QA a2d71640d505","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-02f4676e-f869-46d7-9cd8-156f7dd33b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02f4676e-f869-46d7-9cd8-156f7dd33b5e
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d71640d505","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-02f4676e-f869-46d7-9cd8-156f7dd33b5e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_635c55fe-8dec-4795-ac5f-d12abfe36f6d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6eab1a13-bd31-45a6-9b33-4824424dabb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6eab1a13-bd31-45a6-9b33-4824424dabb4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6eab1a13-bd31-45a6-9b33-4824424dabb4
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
correlation: qa-0837215b-e168-4c5a-9638-e06eecfe0a94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0837215b-e168-4c5a-9638-e06eecfe0a94
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d71640d505","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0837215b-e168-4c5a-9638-e06eecfe0a94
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0837215b-e168-4c5a-9638-e06eecfe0a94"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-305ac782-da6a-4d59-ac2e-808658c4fbd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-305ac782-da6a-4d59-ac2e-808658c4fbd9
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-305ac782-da6a-4d59-ac2e-808658c4fbd9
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
correlation: qa-36551e04-e771-4704-991c-1527eb946ff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36551e04-e771-4704-991c-1527eb946ff1
Content-Type: application/json

--- request body ---
{"handle":"qa-0fc5ce8770a9","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36551e04-e771-4704-991c-1527eb946ff1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36551e04-e771-4704-991c-1527eb946ff1"}
```
