# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-37cc3c39-66d8-4b27-91d4-eb789c9623eb` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-bf8d9b53-538e-47d7-b675-3fa7025aa7be` |
| 3 | `GET /v1/accounts/me` | error | 818 | `qa-1d2de303-d7d9-4763-9c0f-b6810134ab35` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-a7100cbc-b449-4747-9e07-a61c532632ee` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-5b673199-552b-45eb-8fad-2ed63a5b1b27` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-7b76c0ce-ca28-431a-816b-adda307fc501` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-37cc3c39-66d8-4b27-91d4-eb789c9623eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37cc3c39-66d8-4b27-91d4-eb789c9623eb
Content-Type: application/json

--- request body ---
{"handle":"qa-8335c3ebfd56","displayName":"QA 8335c3ebfd56","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-37cc3c39-66d8-4b27-91d4-eb789c9623eb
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
Location: /v1/accounts/qa-8335c3ebfd56
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a30ddfe-f357-453f-9a86-7f7cae84efd5","handle":"qa-8335c3ebfd56","displayName":"QA 8335c3ebfd56","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.185401029Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bf8d9b53-538e-47d7-b675-3fa7025aa7be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf8d9b53-538e-47d7-b675-3fa7025aa7be
Content-Type: application/json

--- request body ---
{"handle":"qa-8335c3ebfd56","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf8d9b53-538e-47d7-b675-3fa7025aa7be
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a30ddfe-f357-453f-9a86-7f7cae84efd5"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1d2de303-d7d9-4763-9c0f-b6810134ab35

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 43c72096-5125-4623-aa52-06c178111cf9
X-Correlation-Id: qa-1d2de303-d7d9-4763-9c0f-b6810134ab35
Content-Type: application/json

--- response: none in 818 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7100cbc-b449-4747-9e07-a61c532632ee

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 43c72096-5125-4623-aa52-06c178111cf9
X-Correlation-Id: qa-a7100cbc-b449-4747-9e07-a61c532632ee
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b673199-552b-45eb-8fad-2ed63a5b1b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b673199-552b-45eb-8fad-2ed63a5b1b27
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b673199-552b-45eb-8fad-2ed63a5b1b27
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7b76c0ce-ca28-431a-816b-adda307fc501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b76c0ce-ca28-431a-816b-adda307fc501
Content-Type: application/json

--- request body ---
{"handle":"qa-8335c3ebfd56","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b76c0ce-ca28-431a-816b-adda307fc501
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b76c0ce-ca28-431a-816b-adda307fc501"}
```
