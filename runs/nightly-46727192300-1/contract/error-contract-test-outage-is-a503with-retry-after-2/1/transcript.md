# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-63efe424-69e7-4ef1-bfe7-970449ad08a8` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-64363574-b75d-429a-98c8-31acc47c1f51` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-2240d1f0-b606-45e1-9215-f198448ecc92` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-801d7d65-8425-4d62-bb6a-635723c5b6ae` |
| 5 | `GET /v1/accounts/me` | 503 | 24 | `qa-d30f2595-e486-45e4-86b8-c422c555eda3` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-d31cbce5-743f-4eda-88cc-587dbe414397` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-0f5f3660-cdbb-47ab-ba19-bbd45f1ba881` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-7002a767-1705-46d9-82f2-86448456968c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-52f8828d-24a1-4a7a-810b-e91caf1a5006` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-d138769a-7578-4e9c-a36a-d63e496f71c2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63efe424-69e7-4ef1-bfe7-970449ad08a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63efe424-69e7-4ef1-bfe7-970449ad08a8
Content-Type: application/json

--- request body ---
{"handle":"qa-077a090cedec","displayName":"QA 077a090cedec","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-63efe424-69e7-4ef1-bfe7-970449ad08a8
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
Location: /v1/accounts/qa-077a090cedec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9e49f6c-c430-4376-bf49-05a540e94ac5","handle":"qa-077a090cedec","displayName":"QA 077a090cedec","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.980694404Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-64363574-b75d-429a-98c8-31acc47c1f51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64363574-b75d-429a-98c8-31acc47c1f51
Content-Type: application/json

--- request body ---
{"handle":"qa-e2fd0319f81f","displayName":"QA e2fd0319f81f","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-64363574-b75d-429a-98c8-31acc47c1f51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-e2fd0319f81f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ee43d8d-7cc8-4a63-9b60-8827bd309769","handle":"qa-e2fd0319f81f","displayName":"QA e2fd0319f81f","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.075637069Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2240d1f0-b606-45e1-9215-f198448ecc92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2240d1f0-b606-45e1-9215-f198448ecc92
Content-Type: application/json

--- request body ---
{"handle":"qa-077a090cedec","password":"****"}

--- response: 200 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2240d1f0-b606-45e1-9215-f198448ecc92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9e49f6c-c430-4376-bf49-05a540e94ac5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-801d7d65-8425-4d62-bb6a-635723c5b6ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-801d7d65-8425-4d62-bb6a-635723c5b6ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e2fd0319f81f","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-801d7d65-8425-4d62-bb6a-635723c5b6ae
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
Location: /v1/conversations/cnv_c09b91e6-00f0-4c8c-9fe9-25dc191eb33e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c09b91e6-00f0-4c8c-9fe9-25dc191eb33e","subject":"Error contract","status":"open","region":"eu","participants":["qa-077a090cedec","qa-e2fd0319f81f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.235612816Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-d30f2595-e486-45e4-86b8-c422c555eda3

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e8df37a0-a38f-437e-8a82-6a6537704b29
X-Correlation-Id: qa-d30f2595-e486-45e4-86b8-c422c555eda3
Content-Type: application/json

--- response: 503 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d30f2595-e486-45e4-86b8-c422c555eda3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d30f2595-e486-45e4-86b8-c422c555eda3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d31cbce5-743f-4eda-88cc-587dbe414397

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d31cbce5-743f-4eda-88cc-587dbe414397
Content-Type: application/json

--- request body ---
{"handle":"qa-e2fd0319f81f","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d31cbce5-743f-4eda-88cc-587dbe414397
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ee43d8d-7cc8-4a63-9b60-8827bd309769"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f5f3660-cdbb-47ab-ba19-bbd45f1ba881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f5f3660-cdbb-47ab-ba19-bbd45f1ba881
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f5f3660-cdbb-47ab-ba19-bbd45f1ba881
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-7002a767-1705-46d9-82f2-86448456968c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7002a767-1705-46d9-82f2-86448456968c
Content-Type: application/json

--- request body ---
{"handle":"qa-e2fd0319f81f","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7002a767-1705-46d9-82f2-86448456968c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7002a767-1705-46d9-82f2-86448456968c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52f8828d-24a1-4a7a-810b-e91caf1a5006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52f8828d-24a1-4a7a-810b-e91caf1a5006
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52f8828d-24a1-4a7a-810b-e91caf1a5006
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d138769a-7578-4e9c-a36a-d63e496f71c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d138769a-7578-4e9c-a36a-d63e496f71c2
Content-Type: application/json

--- request body ---
{"handle":"qa-077a090cedec","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d138769a-7578-4e9c-a36a-d63e496f71c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d138769a-7578-4e9c-a36a-d63e496f71c2"}
```
