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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-5f85b13e-7990-4e84-861d-dff70b564dcb` |
| 2 | `POST /v1/accounts` | 201 | 67 | `qa-902a2a44-b912-4191-bcea-44d1cbd12f85` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-a30b9122-ea30-4981-8f05-c7b6a8bf6164` |
| 4 | `POST /v1/conversations` | 201 | 104 | `qa-c3d80891-3689-419a-b293-7057abfca69f` |
| 5 | `GET /v1/conversations/{id}` | 200 | 43 | `qa-f98168c3-033a-4683-9bf6-2bc4246c5dd1` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-1b5ea619-f2f9-4eb3-81c2-b733fa35cdf2` |
| 7 | `GET /v1/conversations/{id}` | 200 | 32 | `qa-3bf60fab-8ccb-46e3-aaf2-a7c26693407a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-e6236b1d-c622-4d45-947a-18068d37a9d4` |
| 9 | `POST /v1/auth/token` | 401 | 17 | `qa-09fa0abf-5906-4aa0-843e-c4a70dd19739` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b421cf35-36dc-46c2-99c2-995ffeb98af6` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-e185a516-6a77-4bd5-8ff9-1c497d1c9feb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5f85b13e-7990-4e84-861d-dff70b564dcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f85b13e-7990-4e84-861d-dff70b564dcb
Content-Type: application/json

--- request body ---
{"handle":"qa-2d3c35aff43c","displayName":"QA 2d3c35aff43c","password":"****","region":"in"}

--- response: 201 in 484 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f85b13e-7990-4e84-861d-dff70b564dcb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-2d3c35aff43c
X-Served-Region: in
Content-Length: 181

{"id":"acc_32ed4dc1-cfb0-4fb8-941e-6f0633e55ed6","handle":"qa-2d3c35aff43c","displayName":"QA 2d3c35aff43c","region":"in","role":"user","createdAt":"2026-12-26T08:47:52.895156052Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-902a2a44-b912-4191-bcea-44d1cbd12f85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-902a2a44-b912-4191-bcea-44d1cbd12f85
Content-Type: application/json

--- request body ---
{"handle":"qa-6170a4e95545","displayName":"QA 6170a4e95545","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-902a2a44-b912-4191-bcea-44d1cbd12f85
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
Location: /v1/accounts/qa-6170a4e95545
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3b82f32-ca6f-499c-a2a7-1f550a7ed10f","handle":"qa-6170a4e95545","displayName":"QA 6170a4e95545","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.365592462Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a30b9122-ea30-4981-8f05-c7b6a8bf6164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a30b9122-ea30-4981-8f05-c7b6a8bf6164
Content-Type: application/json

--- request body ---
{"handle":"qa-2d3c35aff43c","password":"****"}

--- response: 200 in 43 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a30b9122-ea30-4981-8f05-c7b6a8bf6164
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32ed4dc1-cfb0-4fb8-941e-6f0633e55ed6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c3d80891-3689-419a-b293-7057abfca69f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3d80891-3689-419a-b293-7057abfca69f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6170a4e95545","subject":"Across regions","message":"Namaste"}

--- response: 201 in 104 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3d80891-3689-419a-b293-7057abfca69f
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
Location: /v1/conversations/cnv_94c630d0-22ae-4850-b92c-068de1a2a21b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_94c630d0-22ae-4850-b92c-068de1a2a21b","subject":"Across regions","status":"open","region":"eu","participants":["qa-2d3c35aff43c","qa-6170a4e95545"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.587761871Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_94c630d0-22ae-4850-b92c-068de1a2a21b
correlation: qa-f98168c3-033a-4683-9bf6-2bc4246c5dd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f98168c3-033a-4683-9bf6-2bc4246c5dd1
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f98168c3-033a-4683-9bf6-2bc4246c5dd1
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

{"id":"cnv_94c630d0-22ae-4850-b92c-068de1a2a21b","subject":"Across regions","status":"open","region":"eu","participants":["qa-2d3c35aff43c","qa-6170a4e95545"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.587761871Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1b5ea619-f2f9-4eb3-81c2-b733fa35cdf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b5ea619-f2f9-4eb3-81c2-b733fa35cdf2
Content-Type: application/json

--- request body ---
{"handle":"qa-6170a4e95545","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b5ea619-f2f9-4eb3-81c2-b733fa35cdf2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3b82f32-ca6f-499c-a2a7-1f550a7ed10f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_94c630d0-22ae-4850-b92c-068de1a2a21b
correlation: qa-3bf60fab-8ccb-46e3-aaf2-a7c26693407a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bf60fab-8ccb-46e3-aaf2-a7c26693407a
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bf60fab-8ccb-46e3-aaf2-a7c26693407a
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

{"id":"cnv_94c630d0-22ae-4850-b92c-068de1a2a21b","subject":"Across regions","status":"open","region":"eu","participants":["qa-2d3c35aff43c","qa-6170a4e95545"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-26T08:47:53.587761871Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e6236b1d-c622-4d45-947a-18068d37a9d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6236b1d-c622-4d45-947a-18068d37a9d4
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e6236b1d-c622-4d45-947a-18068d37a9d4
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
correlation: qa-09fa0abf-5906-4aa0-843e-c4a70dd19739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09fa0abf-5906-4aa0-843e-c4a70dd19739
Content-Type: application/json

--- request body ---
{"handle":"qa-6170a4e95545","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09fa0abf-5906-4aa0-843e-c4a70dd19739
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-09fa0abf-5906-4aa0-843e-c4a70dd19739"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b421cf35-36dc-46c2-99c2-995ffeb98af6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b421cf35-36dc-46c2-99c2-995ffeb98af6
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b421cf35-36dc-46c2-99c2-995ffeb98af6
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
correlation: qa-e185a516-6a77-4bd5-8ff9-1c497d1c9feb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e185a516-6a77-4bd5-8ff9-1c497d1c9feb
Content-Type: application/json

--- request body ---
{"handle":"qa-2d3c35aff43c","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e185a516-6a77-4bd5-8ff9-1c497d1c9feb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e185a516-6a77-4bd5-8ff9-1c497d1c9feb"}
```
