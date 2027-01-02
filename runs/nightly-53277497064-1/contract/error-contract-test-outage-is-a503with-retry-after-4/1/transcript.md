# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-114e9d1b-7346-429b-9f34-290061d3be28` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-d29eb345-1b69-488d-9a45-b1097a6c3e7f` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-f70a47c1-ae79-4e8a-a16a-2861484f8525` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-1927e28f-0c23-43ee-a73b-63b2f44f9303` |
| 5 | `DELETE /v1/accounts/me` | 503 | 17 | `qa-1de4406c-c5cb-436c-9339-6a05bfea699b` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-22f6f50b-6540-430a-8b81-1d6f073665f6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0c2022d9-e645-434c-8f3c-d9b4aca25ede` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-988010a5-4541-4c82-994d-98fc100d6bd6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-667dc187-e563-4fea-ab99-520bbc1e1b8b` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-0ac98533-50ae-472a-99bd-cd3ac54e9792` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-114e9d1b-7346-429b-9f34-290061d3be28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-114e9d1b-7346-429b-9f34-290061d3be28
Content-Type: application/json

--- request body ---
{"handle":"qa-23b60ea0bae5","displayName":"QA 23b60ea0bae5","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-114e9d1b-7346-429b-9f34-290061d3be28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Location: /v1/accounts/qa-23b60ea0bae5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5c0953be-bf5f-4890-b6e4-18f5107e01d2","handle":"qa-23b60ea0bae5","displayName":"QA 23b60ea0bae5","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.463026702Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d29eb345-1b69-488d-9a45-b1097a6c3e7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d29eb345-1b69-488d-9a45-b1097a6c3e7f
Content-Type: application/json

--- request body ---
{"handle":"qa-dd37fa356551","displayName":"QA dd37fa356551","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d29eb345-1b69-488d-9a45-b1097a6c3e7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 9
Location: /v1/accounts/qa-dd37fa356551
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75ee9157-d528-4c2d-9cb7-a98218b507dd","handle":"qa-dd37fa356551","displayName":"QA dd37fa356551","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.518571304Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f70a47c1-ae79-4e8a-a16a-2861484f8525

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f70a47c1-ae79-4e8a-a16a-2861484f8525
Content-Type: application/json

--- request body ---
{"handle":"qa-23b60ea0bae5","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f70a47c1-ae79-4e8a-a16a-2861484f8525
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c0953be-bf5f-4890-b6e4-18f5107e01d2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1927e28f-0c23-43ee-a73b-63b2f44f9303

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1927e28f-0c23-43ee-a73b-63b2f44f9303
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dd37fa356551","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1927e28f-0c23-43ee-a73b-63b2f44f9303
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
Location: /v1/conversations/cnv_fb5b508c-18db-4a9e-9b59-cf1f2a4401dc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fb5b508c-18db-4a9e-9b59-cf1f2a4401dc","subject":"Error contract","status":"open","region":"eu","participants":["qa-23b60ea0bae5","qa-dd37fa356551"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:00.618711128Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1de4406c-c5cb-436c-9339-6a05bfea699b

--- request headers ---
Accept: application/json
X-Fault-Key: d6091b9d-db5c-4a57-901c-eb11a1f7a696
X-Fault: unavailable-once
X-Correlation-Id: qa-1de4406c-c5cb-436c-9339-6a05bfea699b
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1de4406c-c5cb-436c-9339-6a05bfea699b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-1de4406c-c5cb-436c-9339-6a05bfea699b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-22f6f50b-6540-430a-8b81-1d6f073665f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f6f50b-6540-430a-8b81-1d6f073665f6
Content-Type: application/json

--- request body ---
{"handle":"qa-dd37fa356551","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-22f6f50b-6540-430a-8b81-1d6f073665f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75ee9157-d528-4c2d-9cb7-a98218b507dd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c2022d9-e645-434c-8f3c-d9b4aca25ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2022d9-e645-434c-8f3c-d9b4aca25ede
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c2022d9-e645-434c-8f3c-d9b4aca25ede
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
correlation: qa-988010a5-4541-4c82-994d-98fc100d6bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-988010a5-4541-4c82-994d-98fc100d6bd6
Content-Type: application/json

--- request body ---
{"handle":"qa-dd37fa356551","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-988010a5-4541-4c82-994d-98fc100d6bd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-988010a5-4541-4c82-994d-98fc100d6bd6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-667dc187-e563-4fea-ab99-520bbc1e1b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-667dc187-e563-4fea-ab99-520bbc1e1b8b
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-667dc187-e563-4fea-ab99-520bbc1e1b8b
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
correlation: qa-0ac98533-50ae-472a-99bd-cd3ac54e9792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ac98533-50ae-472a-99bd-cd3ac54e9792
Content-Type: application/json

--- request body ---
{"handle":"qa-23b60ea0bae5","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ac98533-50ae-472a-99bd-cd3ac54e9792
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ac98533-50ae-472a-99bd-cd3ac54e9792"}
```
