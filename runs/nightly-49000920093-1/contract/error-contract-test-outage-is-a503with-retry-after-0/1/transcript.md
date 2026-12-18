# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-1838f0f2-ad5d-4388-a918-38a38aec0a31` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-5e6a15ce-c5df-47df-8ff4-bcd3fbd2ab0f` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-00317689-1eaf-48fd-92b8-f7f9f9a8a14e` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-cc8ed21d-2052-419a-bf52-636d7af582cd` |
| 5 | `POST /v1/auth/token` | 503 | 11 | `qa-36eb7bd8-b41a-44da-b7b5-49feffd2bcb0` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-a0f380e9-b42e-4682-a233-9ebde37fdfe0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-4c572e4d-d16a-4057-afff-b932be3d549c` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-4829017e-d63f-4402-a5b5-14d13f1bd0a4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-582f621c-17b1-4bd3-9c67-14a176aa72e7` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-ffb41baa-7377-4303-8cb1-2cb3f52f0069` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1838f0f2-ad5d-4388-a918-38a38aec0a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1838f0f2-ad5d-4388-a918-38a38aec0a31
Content-Type: application/json

--- request body ---
{"handle":"qa-e3528da84013","displayName":"QA e3528da84013","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1838f0f2-ad5d-4388-a918-38a38aec0a31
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
Location: /v1/accounts/qa-e3528da84013
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b90856e0-8c04-4865-ad16-68f486226bcf","handle":"qa-e3528da84013","displayName":"QA e3528da84013","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.595921289Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e6a15ce-c5df-47df-8ff4-bcd3fbd2ab0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6a15ce-c5df-47df-8ff4-bcd3fbd2ab0f
Content-Type: application/json

--- request body ---
{"handle":"qa-7dd863462b84","displayName":"QA 7dd863462b84","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e6a15ce-c5df-47df-8ff4-bcd3fbd2ab0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-7dd863462b84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_460a0fad-a474-4c91-bcf6-b3f71db41172","handle":"qa-7dd863462b84","displayName":"QA 7dd863462b84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.641309806Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-00317689-1eaf-48fd-92b8-f7f9f9a8a14e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00317689-1eaf-48fd-92b8-f7f9f9a8a14e
Content-Type: application/json

--- request body ---
{"handle":"qa-e3528da84013","password":"****"}

--- response: 200 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-00317689-1eaf-48fd-92b8-f7f9f9a8a14e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b90856e0-8c04-4865-ad16-68f486226bcf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cc8ed21d-2052-419a-bf52-636d7af582cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc8ed21d-2052-419a-bf52-636d7af582cd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7dd863462b84","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc8ed21d-2052-419a-bf52-636d7af582cd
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
Location: /v1/conversations/cnv_38f5a363-cecc-422b-b0ab-23d785fcab33
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_38f5a363-cecc-422b-b0ab-23d785fcab33","subject":"Error contract","status":"open","region":"eu","participants":["qa-e3528da84013","qa-7dd863462b84"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.754922524Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-36eb7bd8-b41a-44da-b7b5-49feffd2bcb0

--- request headers ---
Accept: application/json
X-Fault-Key: a64da77a-dde5-4fa3-86c8-3377b7e56d89
X-Fault: unavailable-once
X-Correlation-Id: qa-36eb7bd8-b41a-44da-b7b5-49feffd2bcb0
Content-Type: application/json

--- request body ---
{"handle":"qa-e3528da84013","password":"****"}

--- response: 503 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36eb7bd8-b41a-44da-b7b5-49feffd2bcb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-36eb7bd8-b41a-44da-b7b5-49feffd2bcb0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a0f380e9-b42e-4682-a233-9ebde37fdfe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0f380e9-b42e-4682-a233-9ebde37fdfe0
Content-Type: application/json

--- request body ---
{"handle":"qa-7dd863462b84","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0f380e9-b42e-4682-a233-9ebde37fdfe0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_460a0fad-a474-4c91-bcf6-b3f71db41172"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c572e4d-d16a-4057-afff-b932be3d549c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c572e4d-d16a-4057-afff-b932be3d549c
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c572e4d-d16a-4057-afff-b932be3d549c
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
correlation: qa-4829017e-d63f-4402-a5b5-14d13f1bd0a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4829017e-d63f-4402-a5b5-14d13f1bd0a4
Content-Type: application/json

--- request body ---
{"handle":"qa-7dd863462b84","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4829017e-d63f-4402-a5b5-14d13f1bd0a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4829017e-d63f-4402-a5b5-14d13f1bd0a4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-582f621c-17b1-4bd3-9c67-14a176aa72e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-582f621c-17b1-4bd3-9c67-14a176aa72e7
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-582f621c-17b1-4bd3-9c67-14a176aa72e7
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
correlation: qa-ffb41baa-7377-4303-8cb1-2cb3f52f0069

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffb41baa-7377-4303-8cb1-2cb3f52f0069
Content-Type: application/json

--- request body ---
{"handle":"qa-e3528da84013","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffb41baa-7377-4303-8cb1-2cb3f52f0069
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ffb41baa-7377-4303-8cb1-2cb3f52f0069"}
```
