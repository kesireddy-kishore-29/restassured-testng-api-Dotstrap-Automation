# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-f9bf4e9f-82dc-4f04-a4b0-05a35a9c15e6` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-b0ef99f0-4ad2-46cc-8672-29957adc1e29` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-15e313de-0522-4b0a-82c7-f620e0deab5e` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-6f79e602-b35a-4728-95a7-af5b4094666a` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 20 | `qa-a54c7c75-4d78-4c4f-a13c-1215da0d6482` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-6a8215a1-b7f2-4efe-81be-c37844173bc2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-f8e911b5-0f22-4bf1-ab64-78a24fa8bed5` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-722e4b6c-a2eb-4ffd-b621-99dd958b2caf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-0ca5efdb-b7c0-4045-b44a-6f014b649369` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-7ac3652f-aa89-4f09-b9a7-56d3f3869f81` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f9bf4e9f-82dc-4f04-a4b0-05a35a9c15e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9bf4e9f-82dc-4f04-a4b0-05a35a9c15e6
Content-Type: application/json

--- request body ---
{"handle":"qa-14bd21f762fa","displayName":"QA 14bd21f762fa","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9bf4e9f-82dc-4f04-a4b0-05a35a9c15e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Location: /v1/accounts/qa-14bd21f762fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_279f2f93-5bb4-48e4-b7d8-03ecc1b4341b","handle":"qa-14bd21f762fa","displayName":"QA 14bd21f762fa","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.931826097Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b0ef99f0-4ad2-46cc-8672-29957adc1e29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0ef99f0-4ad2-46cc-8672-29957adc1e29
Content-Type: application/json

--- request body ---
{"handle":"qa-9853e4ce258e","displayName":"QA 9853e4ce258e","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0ef99f0-4ad2-46cc-8672-29957adc1e29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Location: /v1/accounts/qa-9853e4ce258e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8207497b-8b41-48d2-b33b-41129056d281","handle":"qa-9853e4ce258e","displayName":"QA 9853e4ce258e","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.981402907Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-15e313de-0522-4b0a-82c7-f620e0deab5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e313de-0522-4b0a-82c7-f620e0deab5e
Content-Type: application/json

--- request body ---
{"handle":"qa-14bd21f762fa","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-15e313de-0522-4b0a-82c7-f620e0deab5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_279f2f93-5bb4-48e4-b7d8-03ecc1b4341b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6f79e602-b35a-4728-95a7-af5b4094666a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f79e602-b35a-4728-95a7-af5b4094666a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9853e4ce258e","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f79e602-b35a-4728-95a7-af5b4094666a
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
Location: /v1/conversations/cnv_fa899070-be43-4977-907b-4807df6dc3b4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fa899070-be43-4977-907b-4807df6dc3b4","subject":"Error contract","status":"open","region":"eu","participants":["qa-14bd21f762fa","qa-9853e4ce258e"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.070968211Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_fa899070-be43-4977-907b-4807df6dc3b4/messages
correlation: qa-a54c7c75-4d78-4c4f-a13c-1215da0d6482

--- request headers ---
Accept: application/json
X-Fault-Key: 9d13383f-4467-4338-82db-80611d1b42f1
X-Fault: unavailable-once
X-Correlation-Id: qa-a54c7c75-4d78-4c4f-a13c-1215da0d6482
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a54c7c75-4d78-4c4f-a13c-1215da0d6482
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_fa899070-be43-4977-907b-4807df6dc3b4/messages","correlationId":"qa-a54c7c75-4d78-4c4f-a13c-1215da0d6482"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6a8215a1-b7f2-4efe-81be-c37844173bc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a8215a1-b7f2-4efe-81be-c37844173bc2
Content-Type: application/json

--- request body ---
{"handle":"qa-9853e4ce258e","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a8215a1-b7f2-4efe-81be-c37844173bc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8207497b-8b41-48d2-b33b-41129056d281"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8e911b5-0f22-4bf1-ab64-78a24fa8bed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8e911b5-0f22-4bf1-ab64-78a24fa8bed5
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8e911b5-0f22-4bf1-ab64-78a24fa8bed5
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
correlation: qa-722e4b6c-a2eb-4ffd-b621-99dd958b2caf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-722e4b6c-a2eb-4ffd-b621-99dd958b2caf
Content-Type: application/json

--- request body ---
{"handle":"qa-9853e4ce258e","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-722e4b6c-a2eb-4ffd-b621-99dd958b2caf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-722e4b6c-a2eb-4ffd-b621-99dd958b2caf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ca5efdb-b7c0-4045-b44a-6f014b649369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ca5efdb-b7c0-4045-b44a-6f014b649369
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ca5efdb-b7c0-4045-b44a-6f014b649369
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
correlation: qa-7ac3652f-aa89-4f09-b9a7-56d3f3869f81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ac3652f-aa89-4f09-b9a7-56d3f3869f81
Content-Type: application/json

--- request body ---
{"handle":"qa-14bd21f762fa","password":"****"}

--- response: 401 in 26 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ac3652f-aa89-4f09-b9a7-56d3f3869f81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ac3652f-aa89-4f09-b9a7-56d3f3869f81"}
```
