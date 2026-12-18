# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 368 | `qa-df4bc3d4-2467-40f9-a842-79d23effb3fe` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-117b19df-ca5e-4ef4-9cb1-6054ef7fd00e` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-3aa4c56c-dd16-4ddd-994a-8c4e662c6635` |
| 4 | `POST /v1/conversations` | 201 | 62 | `qa-4a17beec-4031-482b-b1e7-a1b960a8900c` |
| 5 | `GET /v1/conversations/{id}` | 200 | 24 | `qa-607de4e3-b89e-4598-9296-218c9b511ced` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-49606ab2-0105-479c-bb54-fa7a890fa5df` |
| 7 | `GET /v1/conversations/{id}` | 200 | 20 | `qa-d6006e8e-34c8-4197-ad7a-fe9c2ed5502d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3134fda9-d59b-4f3f-a8eb-d6e5709921f5` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-9f1b97f9-cef4-4f10-85b8-d60c5b1f8efb` |
| 10 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-dc3b41cf-b211-4aa0-8607-2b01551fc8a3` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-c424e300-99d5-459e-8d19-6a46da087eed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df4bc3d4-2467-40f9-a842-79d23effb3fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df4bc3d4-2467-40f9-a842-79d23effb3fe
Content-Type: application/json

--- request body ---
{"handle":"qa-4ec97c4577ab","displayName":"QA 4ec97c4577ab","password":"****","region":"in"}

--- response: 201 in 368 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-df4bc3d4-2467-40f9-a842-79d23effb3fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-4ec97c4577ab
X-Served-Region: in
Content-Length: 181

{"id":"acc_204008bc-7a2a-401c-8a77-a23e36ee9adc","handle":"qa-4ec97c4577ab","displayName":"QA 4ec97c4577ab","region":"in","role":"user","createdAt":"2026-12-15T21:50:30.434081177Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-117b19df-ca5e-4ef4-9cb1-6054ef7fd00e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-117b19df-ca5e-4ef4-9cb1-6054ef7fd00e
Content-Type: application/json

--- request body ---
{"handle":"qa-3ca41acfb180","displayName":"QA 3ca41acfb180","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-117b19df-ca5e-4ef4-9cb1-6054ef7fd00e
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
Location: /v1/accounts/qa-3ca41acfb180
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2d6a263-15c3-4dbd-9fed-8c63b3c3ae81","handle":"qa-3ca41acfb180","displayName":"QA 3ca41acfb180","region":"eu","role":"user","createdAt":"2026-12-15T21:50:30.828880613Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3aa4c56c-dd16-4ddd-994a-8c4e662c6635

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aa4c56c-dd16-4ddd-994a-8c4e662c6635
Content-Type: application/json

--- request body ---
{"handle":"qa-4ec97c4577ab","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-3aa4c56c-dd16-4ddd-994a-8c4e662c6635
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_204008bc-7a2a-401c-8a77-a23e36ee9adc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4a17beec-4031-482b-b1e7-a1b960a8900c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a17beec-4031-482b-b1e7-a1b960a8900c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3ca41acfb180","subject":"Across regions","message":"Namaste"}

--- response: 201 in 62 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a17beec-4031-482b-b1e7-a1b960a8900c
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
X-Served-Region: in
Location: /v1/conversations/cnv_8aca32ad-a933-42b4-b716-d3da7680bc5e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8aca32ad-a933-42b4-b716-d3da7680bc5e","subject":"Across regions","status":"open","region":"eu","participants":["qa-4ec97c4577ab","qa-3ca41acfb180"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.983467010Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_8aca32ad-a933-42b4-b716-d3da7680bc5e
correlation: qa-607de4e3-b89e-4598-9296-218c9b511ced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-607de4e3-b89e-4598-9296-218c9b511ced
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-607de4e3-b89e-4598-9296-218c9b511ced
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8aca32ad-a933-42b4-b716-d3da7680bc5e","subject":"Across regions","status":"open","region":"eu","participants":["qa-4ec97c4577ab","qa-3ca41acfb180"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.983467010Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-49606ab2-0105-479c-bb54-fa7a890fa5df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49606ab2-0105-479c-bb54-fa7a890fa5df
Content-Type: application/json

--- request body ---
{"handle":"qa-3ca41acfb180","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-49606ab2-0105-479c-bb54-fa7a890fa5df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2d6a263-15c3-4dbd-9fed-8c63b3c3ae81"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_8aca32ad-a933-42b4-b716-d3da7680bc5e
correlation: qa-d6006e8e-34c8-4197-ad7a-fe9c2ed5502d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6006e8e-34c8-4197-ad7a-fe9c2ed5502d
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6006e8e-34c8-4197-ad7a-fe9c2ed5502d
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8aca32ad-a933-42b4-b716-d3da7680bc5e","subject":"Across regions","status":"open","region":"eu","participants":["qa-4ec97c4577ab","qa-3ca41acfb180"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-15T21:50:30.983467010Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3134fda9-d59b-4f3f-a8eb-d6e5709921f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3134fda9-d59b-4f3f-a8eb-d6e5709921f5
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3134fda9-d59b-4f3f-a8eb-d6e5709921f5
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-9f1b97f9-cef4-4f10-85b8-d60c5b1f8efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f1b97f9-cef4-4f10-85b8-d60c5b1f8efb
Content-Type: application/json

--- request body ---
{"handle":"qa-3ca41acfb180","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f1b97f9-cef4-4f10-85b8-d60c5b1f8efb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f1b97f9-cef4-4f10-85b8-d60c5b1f8efb"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc3b41cf-b211-4aa0-8607-2b01551fc8a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc3b41cf-b211-4aa0-8607-2b01551fc8a3
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc3b41cf-b211-4aa0-8607-2b01551fc8a3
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-c424e300-99d5-459e-8d19-6a46da087eed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c424e300-99d5-459e-8d19-6a46da087eed
Content-Type: application/json

--- request body ---
{"handle":"qa-4ec97c4577ab","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c424e300-99d5-459e-8d19-6a46da087eed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c424e300-99d5-459e-8d19-6a46da087eed"}
```
