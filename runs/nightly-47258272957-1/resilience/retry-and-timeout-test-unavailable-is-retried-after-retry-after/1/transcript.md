# Transcript: A 503 with Retry-After is retried after the wait

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#unavailableIsRetriedAfterRetryAfter` |
| Features | FEAT-RES-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-fa2ae9af-169c-462e-9dab-035835533bd7` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-4c030f88-c069-41dc-86e9-723c8ff48531` |
| 3 | `GET /v1/accounts/me` | 503 | 11 | `qa-e8c42cd5-e14e-443a-b339-c7cdc93c0955` |
| 4 | `GET /v1/accounts/me` | 200 | 8 | `qa-64544a60-11a3-4888-a29d-a9b54298568b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5b73197f-6aa2-43e7-947c-d170bb77c829` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-a196b560-9a81-4fc1-a210-f7f38653e1fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fa2ae9af-169c-462e-9dab-035835533bd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa2ae9af-169c-462e-9dab-035835533bd7
Content-Type: application/json

--- request body ---
{"handle":"qa-a1b9261c7b4e","displayName":"QA a1b9261c7b4e","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa2ae9af-169c-462e-9dab-035835533bd7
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
Location: /v1/accounts/qa-a1b9261c7b4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_afd4e8ef-4e57-4ac8-a0c4-7d5ec91b4c54","handle":"qa-a1b9261c7b4e","displayName":"QA a1b9261c7b4e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.632342550Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4c030f88-c069-41dc-86e9-723c8ff48531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c030f88-c069-41dc-86e9-723c8ff48531
Content-Type: application/json

--- request body ---
{"handle":"qa-a1b9261c7b4e","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c030f88-c069-41dc-86e9-723c8ff48531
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_afd4e8ef-4e57-4ac8-a0c4-7d5ec91b4c54"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e8c42cd5-e14e-443a-b339-c7cdc93c0955

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 15b07046-a55f-491e-aa57-57d21ad13aaa
X-Correlation-Id: qa-e8c42cd5-e14e-443a-b339-c7cdc93c0955
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8c42cd5-e14e-443a-b339-c7cdc93c0955
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-e8c42cd5-e14e-443a-b339-c7cdc93c0955"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-64544a60-11a3-4888-a29d-a9b54298568b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 15b07046-a55f-491e-aa57-57d21ad13aaa
X-Correlation-Id: qa-64544a60-11a3-4888-a29d-a9b54298568b
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-64544a60-11a3-4888-a29d-a9b54298568b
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

{"id":"acc_afd4e8ef-4e57-4ac8-a0c4-7d5ec91b4c54","handle":"qa-a1b9261c7b4e","displayName":"QA a1b9261c7b4e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.632342550Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b73197f-6aa2-43e7-947c-d170bb77c829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b73197f-6aa2-43e7-947c-d170bb77c829
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b73197f-6aa2-43e7-947c-d170bb77c829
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a196b560-9a81-4fc1-a210-f7f38653e1fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a196b560-9a81-4fc1-a210-f7f38653e1fd
Content-Type: application/json

--- request body ---
{"handle":"qa-a1b9261c7b4e","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a196b560-9a81-4fc1-a210-f7f38653e1fd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a196b560-9a81-4fc1-a210-f7f38653e1fd"}
```
