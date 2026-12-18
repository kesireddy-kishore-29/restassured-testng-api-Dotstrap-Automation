# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-c99f86ef-20c1-44ae-b9fc-08c41080e940` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-d5fd37e3-95d5-42cc-8929-ed0c0fbb6b3e` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-4a09cfb6-32f9-4899-a856-1b6fb4f511cd` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-06e5f4a5-1fad-4da2-b56c-05ce6154fae1` |
| 5 | `GET /v1/conversations/{id}` | 503 | 30 | `qa-0c4856e5-b661-44c3-b9dd-2e6ba869b28c` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-dea8dc64-03b3-45b2-b96b-24e8b6422819` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f2bfdb49-6946-48ee-bbb7-fe3d840c0309` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-3f964249-405a-4b25-91a8-339b87b28247` |
| 9 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-95b6b42c-7aa6-48fe-8854-eb784a6e5f94` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-fd31e10d-54d4-4316-8f4f-19f99b0dda5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c99f86ef-20c1-44ae-b9fc-08c41080e940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c99f86ef-20c1-44ae-b9fc-08c41080e940
Content-Type: application/json

--- request body ---
{"handle":"qa-78040fbca415","displayName":"QA 78040fbca415","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c99f86ef-20c1-44ae-b9fc-08c41080e940
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Location: /v1/accounts/qa-78040fbca415
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6471b2b4-3fdf-4f0c-837a-4e86732f6a69","handle":"qa-78040fbca415","displayName":"QA 78040fbca415","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.279926064Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d5fd37e3-95d5-42cc-8929-ed0c0fbb6b3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5fd37e3-95d5-42cc-8929-ed0c0fbb6b3e
Content-Type: application/json

--- request body ---
{"handle":"qa-847adc373145","displayName":"QA 847adc373145","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5fd37e3-95d5-42cc-8929-ed0c0fbb6b3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Location: /v1/accounts/qa-847adc373145
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19492fc7-4c84-4809-a08a-44c9945e9067","handle":"qa-847adc373145","displayName":"QA 847adc373145","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.339063883Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4a09cfb6-32f9-4899-a856-1b6fb4f511cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a09cfb6-32f9-4899-a856-1b6fb4f511cd
Content-Type: application/json

--- request body ---
{"handle":"qa-78040fbca415","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a09cfb6-32f9-4899-a856-1b6fb4f511cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6471b2b4-3fdf-4f0c-837a-4e86732f6a69"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-06e5f4a5-1fad-4da2-b56c-05ce6154fae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06e5f4a5-1fad-4da2-b56c-05ce6154fae1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-847adc373145","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-06e5f4a5-1fad-4da2-b56c-05ce6154fae1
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
Location: /v1/conversations/cnv_e49cc0d2-b456-4547-83fb-9405abdd19f2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e49cc0d2-b456-4547-83fb-9405abdd19f2","subject":"Error contract","status":"open","region":"eu","participants":["qa-78040fbca415","qa-847adc373145"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.452356212Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_e49cc0d2-b456-4547-83fb-9405abdd19f2
correlation: qa-0c4856e5-b661-44c3-b9dd-2e6ba869b28c

--- request headers ---
Accept: application/json
X-Fault-Key: 5b0e264b-165d-4e7d-97d4-e79d82c60f30
X-Fault: unavailable-once
X-Correlation-Id: qa-0c4856e5-b661-44c3-b9dd-2e6ba869b28c
Content-Type: application/json

--- response: 503 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c4856e5-b661-44c3-b9dd-2e6ba869b28c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_e49cc0d2-b456-4547-83fb-9405abdd19f2","correlationId":"qa-0c4856e5-b661-44c3-b9dd-2e6ba869b28c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dea8dc64-03b3-45b2-b96b-24e8b6422819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dea8dc64-03b3-45b2-b96b-24e8b6422819
Content-Type: application/json

--- request body ---
{"handle":"qa-847adc373145","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-dea8dc64-03b3-45b2-b96b-24e8b6422819
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19492fc7-4c84-4809-a08a-44c9945e9067"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2bfdb49-6946-48ee-bbb7-fe3d840c0309

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2bfdb49-6946-48ee-bbb7-fe3d840c0309
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2bfdb49-6946-48ee-bbb7-fe3d840c0309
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
correlation: qa-3f964249-405a-4b25-91a8-339b87b28247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f964249-405a-4b25-91a8-339b87b28247
Content-Type: application/json

--- request body ---
{"handle":"qa-847adc373145","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f964249-405a-4b25-91a8-339b87b28247
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f964249-405a-4b25-91a8-339b87b28247"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95b6b42c-7aa6-48fe-8854-eb784a6e5f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b6b42c-7aa6-48fe-8854-eb784a6e5f94
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95b6b42c-7aa6-48fe-8854-eb784a6e5f94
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fd31e10d-54d4-4316-8f4f-19f99b0dda5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd31e10d-54d4-4316-8f4f-19f99b0dda5e
Content-Type: application/json

--- request body ---
{"handle":"qa-78040fbca415","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd31e10d-54d4-4316-8f4f-19f99b0dda5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fd31e10d-54d4-4316-8f4f-19f99b0dda5e"}
```
