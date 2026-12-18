# Transcript: Requests are served by the home region, whichever edge they arrive at [IN, eu]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[0]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 404 | `qa-eda794f5-1b9f-40bf-b9b4-f5e9c74a6902` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-dca0c750-1c97-4a17-a64d-b16550aaa415` |
| 3 | `GET /v1/accounts/me` | 200 | 55 | `qa-c21ae372-d162-4b7a-a138-98dda611e2b0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-57b26786-0457-40b7-b489-16727c3a6400` |
| 5 | `POST /v1/auth/token` | 401 | 21 | `qa-ac770c3b-abc1-464a-a963-53ced0b43847` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-eda794f5-1b9f-40bf-b9b4-f5e9c74a6902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda794f5-1b9f-40bf-b9b4-f5e9c74a6902
Content-Type: application/json

--- request body ---
{"handle":"qa-5ed417d804cf","displayName":"QA 5ed417d804cf","password":"****","region":"in"}

--- response: 201 in 404 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-eda794f5-1b9f-40bf-b9b4-f5e9c74a6902
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-5ed417d804cf
X-Served-Region: in
Content-Length: 181

{"id":"acc_2d6246ab-e345-4246-ba05-484930f003b1","handle":"qa-5ed417d804cf","displayName":"QA 5ed417d804cf","region":"in","role":"user","createdAt":"2026-12-15T21:50:30.512419375Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dca0c750-1c97-4a17-a64d-b16550aaa415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dca0c750-1c97-4a17-a64d-b16550aaa415
Content-Type: application/json

--- request body ---
{"handle":"qa-5ed417d804cf","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-dca0c750-1c97-4a17-a64d-b16550aaa415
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2d6246ab-e345-4246-ba05-484930f003b1"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c21ae372-d162-4b7a-a138-98dda611e2b0

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-c21ae372-d162-4b7a-a138-98dda611e2b0
Content-Type: application/json

--- response: 200 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c21ae372-d162-4b7a-a138-98dda611e2b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: eu
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_2d6246ab-e345-4246-ba05-484930f003b1","handle":"qa-5ed417d804cf","displayName":"QA 5ed417d804cf","region":"in","role":"user","createdAt":"2026-12-15T21:50:30.512419375Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-57b26786-0457-40b7-b489-16727c3a6400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57b26786-0457-40b7-b489-16727c3a6400
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-57b26786-0457-40b7-b489-16727c3a6400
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
correlation: qa-ac770c3b-abc1-464a-a963-53ced0b43847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac770c3b-abc1-464a-a963-53ced0b43847
Content-Type: application/json

--- request body ---
{"handle":"qa-5ed417d804cf","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac770c3b-abc1-464a-a963-53ced0b43847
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac770c3b-abc1-464a-a963-53ced0b43847"}
```
