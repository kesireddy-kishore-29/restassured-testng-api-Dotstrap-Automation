# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-08e7e038-2943-4e07-975c-f8a2a820d879` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-b704c1c1-b6af-452c-9641-0a535ea00365` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-af7e869e-8cfe-455f-8b52-b47772c9cd4b` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-96239df4-66df-444d-a9e7-cdcbbfe61ea7` |
| 5 | `GET /v1/accounts/me` | 200 | 7 | `qa-ffe14c7e-0ded-4643-9e7a-2ddee15d697e` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-65be4ca3-acb3-436a-b090-0e78afb9df99` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-93432e27-9724-46ed-b3a5-a786131f64a3` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c7e6adde-909d-4cf6-b00b-da85cad31860` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-00d57db4-a442-4fd1-a3a1-488723bcb6b9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-4257bae5-58ee-4d09-a850-1b75265ceb51` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-2599ca24-d498-4431-aefa-686c7b920886` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-08e7e038-2943-4e07-975c-f8a2a820d879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08e7e038-2943-4e07-975c-f8a2a820d879
Content-Type: application/json

--- request body ---
{"handle":"qa-2222020bc970","displayName":"QA 2222020bc970","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-08e7e038-2943-4e07-975c-f8a2a820d879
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
Location: /v1/accounts/qa-2222020bc970
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6bfefd30-97e0-4391-8ddd-67f2ade848b1","handle":"qa-2222020bc970","displayName":"QA 2222020bc970","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.128618177Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b704c1c1-b6af-452c-9641-0a535ea00365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b704c1c1-b6af-452c-9641-0a535ea00365
Content-Type: application/json

--- request body ---
{"handle":"qa-847b87e0360a","displayName":"QA 847b87e0360a","password":"****","region":"us"}

--- response: 201 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b704c1c1-b6af-452c-9641-0a535ea00365
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-847b87e0360a
X-Served-Region: us
Content-Length: 181

{"id":"acc_0ad186e3-63e9-4f5f-a120-fcf0e1bdfdf9","handle":"qa-847b87e0360a","displayName":"QA 847b87e0360a","region":"us","role":"user","createdAt":"2026-12-01T19:31:39.182456660Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af7e869e-8cfe-455f-8b52-b47772c9cd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af7e869e-8cfe-455f-8b52-b47772c9cd4b
Content-Type: application/json

--- request body ---
{"handle":"qa-2222020bc970","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-af7e869e-8cfe-455f-8b52-b47772c9cd4b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6bfefd30-97e0-4391-8ddd-67f2ade848b1"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-96239df4-66df-444d-a9e7-cdcbbfe61ea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96239df4-66df-444d-a9e7-cdcbbfe61ea7
Content-Type: application/json

--- request body ---
{"handle":"qa-2222020bc970","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-96239df4-66df-444d-a9e7-cdcbbfe61ea7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6bfefd30-97e0-4391-8ddd-67f2ade848b1"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-ffe14c7e-0ded-4643-9e7a-2ddee15d697e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffe14c7e-0ded-4643-9e7a-2ddee15d697e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffe14c7e-0ded-4643-9e7a-2ddee15d697e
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

{"id":"acc_6bfefd30-97e0-4391-8ddd-67f2ade848b1","handle":"qa-2222020bc970","displayName":"QA 2222020bc970","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.128618177Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-847b87e0360a
correlation: qa-65be4ca3-acb3-436a-b090-0e78afb9df99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65be4ca3-acb3-436a-b090-0e78afb9df99
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-65be4ca3-acb3-436a-b090-0e78afb9df99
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

{"handle":"qa-847b87e0360a","displayName":"QA 847b87e0360a","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-93432e27-9724-46ed-b3a5-a786131f64a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93432e27-9724-46ed-b3a5-a786131f64a3
Content-Type: application/json

--- request body ---
{"handle":"qa-847b87e0360a","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-93432e27-9724-46ed-b3a5-a786131f64a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0ad186e3-63e9-4f5f-a120-fcf0e1bdfdf9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7e6adde-909d-4cf6-b00b-da85cad31860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7e6adde-909d-4cf6-b00b-da85cad31860
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7e6adde-909d-4cf6-b00b-da85cad31860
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
correlation: qa-00d57db4-a442-4fd1-a3a1-488723bcb6b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d57db4-a442-4fd1-a3a1-488723bcb6b9
Content-Type: application/json

--- request body ---
{"handle":"qa-847b87e0360a","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00d57db4-a442-4fd1-a3a1-488723bcb6b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00d57db4-a442-4fd1-a3a1-488723bcb6b9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4257bae5-58ee-4d09-a850-1b75265ceb51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4257bae5-58ee-4d09-a850-1b75265ceb51
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4257bae5-58ee-4d09-a850-1b75265ceb51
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-2599ca24-d498-4431-aefa-686c7b920886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2599ca24-d498-4431-aefa-686c7b920886
Content-Type: application/json

--- request body ---
{"handle":"qa-2222020bc970","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2599ca24-d498-4431-aefa-686c7b920886
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2599ca24-d498-4431-aefa-686c7b920886"}
```
