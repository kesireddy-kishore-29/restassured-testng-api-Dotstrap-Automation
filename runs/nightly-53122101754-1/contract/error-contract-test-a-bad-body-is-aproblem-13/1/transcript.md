# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-57aa12db-ee52-4e10-8453-2a6012a3e21e` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-83bc489a-5e64-4110-84d6-cbc78b006fb9` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-8f7ae3a6-3d62-41c9-9c63-bf9ab13c8bbd` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-ad63e87f-70d1-4bd9-bb22-a51fc0055ec4` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 19 | `qa-bfc3b894-81cc-4ad2-b04a-12f64cff185f` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-2e43f4e0-8cb0-47ac-9216-5038485fbbab` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-925e92b0-c536-4df0-b983-c4b9bdc88f82` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-970d7579-cc23-48fe-b87e-188bbc6eda60` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d76ee0dc-f2ab-413e-a87c-63615dca75d8` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-fa8d282c-7c92-48a3-9a90-1fa863b08fd1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57aa12db-ee52-4e10-8453-2a6012a3e21e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57aa12db-ee52-4e10-8453-2a6012a3e21e
Content-Type: application/json

--- request body ---
{"handle":"qa-412138e281ed","displayName":"QA 412138e281ed","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-57aa12db-ee52-4e10-8453-2a6012a3e21e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Location: /v1/accounts/qa-412138e281ed
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e528b6d-7b46-4828-9c3a-5ae09fc5bbcb","handle":"qa-412138e281ed","displayName":"QA 412138e281ed","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.214564352Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-83bc489a-5e64-4110-84d6-cbc78b006fb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83bc489a-5e64-4110-84d6-cbc78b006fb9
Content-Type: application/json

--- request body ---
{"handle":"qa-f531bd3cf13d","displayName":"QA f531bd3cf13d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-83bc489a-5e64-4110-84d6-cbc78b006fb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Location: /v1/accounts/qa-f531bd3cf13d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16ccfa7d-8a46-42b1-a343-85092191d589","handle":"qa-f531bd3cf13d","displayName":"QA f531bd3cf13d","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.258350163Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8f7ae3a6-3d62-41c9-9c63-bf9ab13c8bbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f7ae3a6-3d62-41c9-9c63-bf9ab13c8bbd
Content-Type: application/json

--- request body ---
{"handle":"qa-412138e281ed","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f7ae3a6-3d62-41c9-9c63-bf9ab13c8bbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e528b6d-7b46-4828-9c3a-5ae09fc5bbcb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ad63e87f-70d1-4bd9-bb22-a51fc0055ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad63e87f-70d1-4bd9-bb22-a51fc0055ec4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f531bd3cf13d","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad63e87f-70d1-4bd9-bb22-a51fc0055ec4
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
Location: /v1/conversations/cnv_4392830d-7498-47ac-a829-d154c3830ce7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4392830d-7498-47ac-a829-d154c3830ce7","subject":"Error contract","status":"open","region":"eu","participants":["qa-412138e281ed","qa-f531bd3cf13d"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.379970841Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_4392830d-7498-47ac-a829-d154c3830ce7/messages
correlation: qa-bfc3b894-81cc-4ad2-b04a-12f64cff185f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfc3b894-81cc-4ad2-b04a-12f64cff185f
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfc3b894-81cc-4ad2-b04a-12f64cff185f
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_4392830d-7498-47ac-a829-d154c3830ce7/messages","correlationId":"qa-bfc3b894-81cc-4ad2-b04a-12f64cff185f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2e43f4e0-8cb0-47ac-9216-5038485fbbab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e43f4e0-8cb0-47ac-9216-5038485fbbab
Content-Type: application/json

--- request body ---
{"handle":"qa-f531bd3cf13d","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e43f4e0-8cb0-47ac-9216-5038485fbbab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16ccfa7d-8a46-42b1-a343-85092191d589"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-925e92b0-c536-4df0-b983-c4b9bdc88f82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-925e92b0-c536-4df0-b983-c4b9bdc88f82
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-925e92b0-c536-4df0-b983-c4b9bdc88f82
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
correlation: qa-970d7579-cc23-48fe-b87e-188bbc6eda60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-970d7579-cc23-48fe-b87e-188bbc6eda60
Content-Type: application/json

--- request body ---
{"handle":"qa-f531bd3cf13d","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-970d7579-cc23-48fe-b87e-188bbc6eda60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-970d7579-cc23-48fe-b87e-188bbc6eda60"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d76ee0dc-f2ab-413e-a87c-63615dca75d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d76ee0dc-f2ab-413e-a87c-63615dca75d8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d76ee0dc-f2ab-413e-a87c-63615dca75d8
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
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fa8d282c-7c92-48a3-9a90-1fa863b08fd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa8d282c-7c92-48a3-9a90-1fa863b08fd1
Content-Type: application/json

--- request body ---
{"handle":"qa-412138e281ed","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa8d282c-7c92-48a3-9a90-1fa863b08fd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa8d282c-7c92-48a3-9a90-1fa863b08fd1"}
```
