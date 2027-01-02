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
| 1 | `POST /v1/accounts` | 201 | 430 | `qa-e6c2e6ec-27f3-407e-a4c7-9ae8bd5a7cc7` |
| 2 | `POST /v1/accounts` | 201 | 82 | `qa-001fbb84-dd9b-4938-9d4b-0437890d0ca1` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-61e7e7c0-0181-4265-b353-3531a6682fe6` |
| 4 | `POST /v1/conversations` | 201 | 132 | `qa-1b24891b-a281-4277-85d5-47ac8467011e` |
| 5 | `GET /v1/conversations/{id}` | 200 | 26 | `qa-0db8591e-a3b1-49e1-845e-c2db6de616a9` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-1510ca30-83bf-4705-834e-761d875f2759` |
| 7 | `GET /v1/conversations/{id}` | 200 | 20 | `qa-d6ba074f-69a5-4646-8716-9211215363fd` |
| 8 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-16e2daa5-8e91-429d-901d-bd54e9981998` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-bd08ebe6-1ee6-41e1-9f47-09eab516971c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-4d036707-6574-4718-a603-79875b96a8a2` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-e70c7f6d-c327-4ee6-b7ea-37d483635ab5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6c2e6ec-27f3-407e-a4c7-9ae8bd5a7cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6c2e6ec-27f3-407e-a4c7-9ae8bd5a7cc7
Content-Type: application/json

--- request body ---
{"handle":"qa-74ed7faca182","displayName":"QA 74ed7faca182","password":"****","region":"in"}

--- response: 201 in 430 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6c2e6ec-27f3-407e-a4c7-9ae8bd5a7cc7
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
Location: /v1/accounts/qa-74ed7faca182
X-Served-Region: in
Content-Length: 181

{"id":"acc_ebc0f09d-b452-4486-8828-5ef077426c36","handle":"qa-74ed7faca182","displayName":"QA 74ed7faca182","region":"in","role":"user","createdAt":"2026-12-31T09:35:30.881154857Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-001fbb84-dd9b-4938-9d4b-0437890d0ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-001fbb84-dd9b-4938-9d4b-0437890d0ca1
Content-Type: application/json

--- request body ---
{"handle":"qa-c22d0bfff8d7","displayName":"QA c22d0bfff8d7","password":"****","region":"eu"}

--- response: 201 in 82 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-001fbb84-dd9b-4938-9d4b-0437890d0ca1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-c22d0bfff8d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f2cf2aa-01d7-40b7-a78b-d4855d75bb8c","handle":"qa-c22d0bfff8d7","displayName":"QA c22d0bfff8d7","region":"eu","role":"user","createdAt":"2026-12-31T09:35:31.390456474Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-61e7e7c0-0181-4265-b353-3531a6682fe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61e7e7c0-0181-4265-b353-3531a6682fe6
Content-Type: application/json

--- request body ---
{"handle":"qa-74ed7faca182","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-61e7e7c0-0181-4265-b353-3531a6682fe6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebc0f09d-b452-4486-8828-5ef077426c36"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1b24891b-a281-4277-85d5-47ac8467011e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b24891b-a281-4277-85d5-47ac8467011e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c22d0bfff8d7","subject":"Across regions","message":"Namaste"}

--- response: 201 in 132 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b24891b-a281-4277-85d5-47ac8467011e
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
Location: /v1/conversations/cnv_3641a975-3336-4442-9148-2576a6298db0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3641a975-3336-4442-9148-2576a6298db0","subject":"Across regions","status":"open","region":"eu","participants":["qa-74ed7faca182","qa-c22d0bfff8d7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:31.582309806Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_3641a975-3336-4442-9148-2576a6298db0
correlation: qa-0db8591e-a3b1-49e1-845e-c2db6de616a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0db8591e-a3b1-49e1-845e-c2db6de616a9
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0db8591e-a3b1-49e1-845e-c2db6de616a9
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

{"id":"cnv_3641a975-3336-4442-9148-2576a6298db0","subject":"Across regions","status":"open","region":"eu","participants":["qa-74ed7faca182","qa-c22d0bfff8d7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:31.582309806Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1510ca30-83bf-4705-834e-761d875f2759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1510ca30-83bf-4705-834e-761d875f2759
Content-Type: application/json

--- request body ---
{"handle":"qa-c22d0bfff8d7","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1510ca30-83bf-4705-834e-761d875f2759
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f2cf2aa-01d7-40b7-a78b-d4855d75bb8c"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_3641a975-3336-4442-9148-2576a6298db0
correlation: qa-d6ba074f-69a5-4646-8716-9211215363fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6ba074f-69a5-4646-8716-9211215363fd
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6ba074f-69a5-4646-8716-9211215363fd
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

{"id":"cnv_3641a975-3336-4442-9148-2576a6298db0","subject":"Across regions","status":"open","region":"eu","participants":["qa-74ed7faca182","qa-c22d0bfff8d7"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-31T09:35:31.582309806Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16e2daa5-8e91-429d-901d-bd54e9981998

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16e2daa5-8e91-429d-901d-bd54e9981998
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16e2daa5-8e91-429d-901d-bd54e9981998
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
correlation: qa-bd08ebe6-1ee6-41e1-9f47-09eab516971c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd08ebe6-1ee6-41e1-9f47-09eab516971c
Content-Type: application/json

--- request body ---
{"handle":"qa-c22d0bfff8d7","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd08ebe6-1ee6-41e1-9f47-09eab516971c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd08ebe6-1ee6-41e1-9f47-09eab516971c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d036707-6574-4718-a603-79875b96a8a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d036707-6574-4718-a603-79875b96a8a2
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d036707-6574-4718-a603-79875b96a8a2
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
correlation: qa-e70c7f6d-c327-4ee6-b7ea-37d483635ab5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e70c7f6d-c327-4ee6-b7ea-37d483635ab5
Content-Type: application/json

--- request body ---
{"handle":"qa-74ed7faca182","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e70c7f6d-c327-4ee6-b7ea-37d483635ab5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e70c7f6d-c327-4ee6-b7ea-37d483635ab5"}
```
