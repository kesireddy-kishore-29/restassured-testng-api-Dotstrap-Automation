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
| 1 | `POST /v1/accounts` | 201 | 490 | `qa-25b04888-feea-4288-b5b3-d0f631ab6a37` |
| 2 | `POST /v1/auth/token` | 200 | 77 | `qa-03886c3f-0927-450f-b559-4a45de5160e8` |
| 3 | `GET /v1/accounts/me` | 200 | 76 | `qa-b8e82487-b0a2-4f37-aa99-0b066918bad0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-78ad509d-a6f3-4331-a7cf-aaf011692b95` |
| 5 | `POST /v1/auth/token` | 401 | 24 | `qa-944134ba-e609-47a0-a97f-3c84d7a9ee51` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-25b04888-feea-4288-b5b3-d0f631ab6a37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25b04888-feea-4288-b5b3-d0f631ab6a37
Content-Type: application/json

--- request body ---
{"handle":"qa-4506bed1bc74","displayName":"QA 4506bed1bc74","password":"****","region":"in"}

--- response: 201 in 490 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-25b04888-feea-4288-b5b3-d0f631ab6a37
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
Location: /v1/accounts/qa-4506bed1bc74
X-Served-Region: in
Content-Length: 181

{"id":"acc_aca1344b-1163-458b-a6e3-01d44a0906a3","handle":"qa-4506bed1bc74","displayName":"QA 4506bed1bc74","region":"in","role":"user","createdAt":"2026-12-08T13:25:21.013015389Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-03886c3f-0927-450f-b559-4a45de5160e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03886c3f-0927-450f-b559-4a45de5160e8
Content-Type: application/json

--- request body ---
{"handle":"qa-4506bed1bc74","password":"****"}

--- response: 200 in 77 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-03886c3f-0927-450f-b559-4a45de5160e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aca1344b-1163-458b-a6e3-01d44a0906a3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-b8e82487-b0a2-4f37-aa99-0b066918bad0

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-b8e82487-b0a2-4f37-aa99-0b066918bad0
Content-Type: application/json

--- response: 200 in 76 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8e82487-b0a2-4f37-aa99-0b066918bad0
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

{"id":"acc_aca1344b-1163-458b-a6e3-01d44a0906a3","handle":"qa-4506bed1bc74","displayName":"QA 4506bed1bc74","region":"in","role":"user","createdAt":"2026-12-08T13:25:21.013015389Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78ad509d-a6f3-4331-a7cf-aaf011692b95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78ad509d-a6f3-4331-a7cf-aaf011692b95
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78ad509d-a6f3-4331-a7cf-aaf011692b95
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
correlation: qa-944134ba-e609-47a0-a97f-3c84d7a9ee51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-944134ba-e609-47a0-a97f-3c84d7a9ee51
Content-Type: application/json

--- request body ---
{"handle":"qa-4506bed1bc74","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-944134ba-e609-47a0-a97f-3c84d7a9ee51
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-944134ba-e609-47a0-a97f-3c84d7a9ee51"}
```
