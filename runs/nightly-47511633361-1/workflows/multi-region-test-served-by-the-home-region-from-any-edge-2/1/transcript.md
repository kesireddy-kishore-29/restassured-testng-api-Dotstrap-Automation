# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 389 | `qa-0b035b0f-2869-459f-a5bb-1dee446a73e3` |
| 2 | `POST /v1/auth/token` | 200 | 45 | `qa-46238b22-28bc-44ea-a09a-19be151760d5` |
| 3 | `GET /v1/accounts/me` | 200 | 42 | `qa-ad1c9c59-a388-4010-b15c-44c0ee85b836` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f60300d2-9679-4fc5-9348-1cb76ef2c798` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-21bbce3a-9ab2-455f-b39a-7e9262bc41c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b035b0f-2869-459f-a5bb-1dee446a73e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b035b0f-2869-459f-a5bb-1dee446a73e3
Content-Type: application/json

--- request body ---
{"handle":"qa-b09a3d7150cd","displayName":"QA b09a3d7150cd","password":"****","region":"us"}

--- response: 201 in 389 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b035b0f-2869-459f-a5bb-1dee446a73e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 11
Location: /v1/accounts/qa-b09a3d7150cd
X-Served-Region: us
Content-Length: 181

{"id":"acc_393c3e17-b2bf-47ed-9e7e-915799e6d395","handle":"qa-b09a3d7150cd","displayName":"QA b09a3d7150cd","region":"us","role":"user","createdAt":"2026-12-05T10:53:37.326109110Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-46238b22-28bc-44ea-a09a-19be151760d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46238b22-28bc-44ea-a09a-19be151760d5
Content-Type: application/json

--- request body ---
{"handle":"qa-b09a3d7150cd","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-46238b22-28bc-44ea-a09a-19be151760d5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_393c3e17-b2bf-47ed-9e7e-915799e6d395"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad1c9c59-a388-4010-b15c-44c0ee85b836

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-ad1c9c59-a388-4010-b15c-44c0ee85b836
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad1c9c59-a388-4010-b15c-44c0ee85b836
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_393c3e17-b2bf-47ed-9e7e-915799e6d395","handle":"qa-b09a3d7150cd","displayName":"QA b09a3d7150cd","region":"us","role":"user","createdAt":"2026-12-05T10:53:37.326109110Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f60300d2-9679-4fc5-9348-1cb76ef2c798

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f60300d2-9679-4fc5-9348-1cb76ef2c798
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f60300d2-9679-4fc5-9348-1cb76ef2c798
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-21bbce3a-9ab2-455f-b39a-7e9262bc41c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21bbce3a-9ab2-455f-b39a-7e9262bc41c0
Content-Type: application/json

--- request body ---
{"handle":"qa-b09a3d7150cd","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21bbce3a-9ab2-455f-b39a-7e9262bc41c0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21bbce3a-9ab2-455f-b39a-7e9262bc41c0"}
```
