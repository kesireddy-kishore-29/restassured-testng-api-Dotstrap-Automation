# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-3630557f-dccd-4fc5-9cda-95e8077de6f5` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-0ee3fc42-21d9-4a67-9519-06f7da202846` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-464ea461-5fa9-4f23-aba2-ba1c2967d383` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-22b043ba-f622-4cde-92d0-3f1f638d9502` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 19 | `qa-4cdfc919-a37e-4f70-bed5-6c2ea0c81310` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-fd9f0ed1-73a3-4339-8900-0ca240ca29dd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-29bdf650-9dc4-434e-b003-15f2b3e32289` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-bb154e1c-2c68-4d0a-b443-0fbe1761f6d8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-eea43ff7-06a7-46db-add2-428ecba0b790` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-ed229dd4-0391-43a4-94e8-de039f4b7acd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3630557f-dccd-4fc5-9cda-95e8077de6f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3630557f-dccd-4fc5-9cda-95e8077de6f5
Content-Type: application/json

--- request body ---
{"handle":"qa-0cf08cdd9711","displayName":"QA 0cf08cdd9711","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3630557f-dccd-4fc5-9cda-95e8077de6f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Location: /v1/accounts/qa-0cf08cdd9711
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35614926-c220-4d2e-9016-895c7c9cd29b","handle":"qa-0cf08cdd9711","displayName":"QA 0cf08cdd9711","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.547164937Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0ee3fc42-21d9-4a67-9519-06f7da202846

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ee3fc42-21d9-4a67-9519-06f7da202846
Content-Type: application/json

--- request body ---
{"handle":"qa-7fed68293ba5","displayName":"QA 7fed68293ba5","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ee3fc42-21d9-4a67-9519-06f7da202846
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Location: /v1/accounts/qa-7fed68293ba5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c5e953c-9963-46bb-8ec7-0f8a47d43fc6","handle":"qa-7fed68293ba5","displayName":"QA 7fed68293ba5","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.575232889Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-464ea461-5fa9-4f23-aba2-ba1c2967d383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-464ea461-5fa9-4f23-aba2-ba1c2967d383
Content-Type: application/json

--- request body ---
{"handle":"qa-0cf08cdd9711","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-464ea461-5fa9-4f23-aba2-ba1c2967d383
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35614926-c220-4d2e-9016-895c7c9cd29b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-22b043ba-f622-4cde-92d0-3f1f638d9502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22b043ba-f622-4cde-92d0-3f1f638d9502
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7fed68293ba5","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-22b043ba-f622-4cde-92d0-3f1f638d9502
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
Location: /v1/conversations/cnv_f663c9ea-5181-4094-9ad0-5a93caa3204f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f663c9ea-5181-4094-9ad0-5a93caa3204f","subject":"Error contract","status":"open","region":"eu","participants":["qa-0cf08cdd9711","qa-7fed68293ba5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.658136078Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f663c9ea-5181-4094-9ad0-5a93caa3204f/messages
correlation: qa-4cdfc919-a37e-4f70-bed5-6c2ea0c81310

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cdfc919-a37e-4f70-bed5-6c2ea0c81310
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4cdfc919-a37e-4f70-bed5-6c2ea0c81310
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_f663c9ea-5181-4094-9ad0-5a93caa3204f/messages","correlationId":"qa-4cdfc919-a37e-4f70-bed5-6c2ea0c81310"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fd9f0ed1-73a3-4339-8900-0ca240ca29dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd9f0ed1-73a3-4339-8900-0ca240ca29dd
Content-Type: application/json

--- request body ---
{"handle":"qa-7fed68293ba5","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd9f0ed1-73a3-4339-8900-0ca240ca29dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c5e953c-9963-46bb-8ec7-0f8a47d43fc6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29bdf650-9dc4-434e-b003-15f2b3e32289

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29bdf650-9dc4-434e-b003-15f2b3e32289
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29bdf650-9dc4-434e-b003-15f2b3e32289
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
correlation: qa-bb154e1c-2c68-4d0a-b443-0fbe1761f6d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb154e1c-2c68-4d0a-b443-0fbe1761f6d8
Content-Type: application/json

--- request body ---
{"handle":"qa-7fed68293ba5","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb154e1c-2c68-4d0a-b443-0fbe1761f6d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bb154e1c-2c68-4d0a-b443-0fbe1761f6d8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eea43ff7-06a7-46db-add2-428ecba0b790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eea43ff7-06a7-46db-add2-428ecba0b790
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eea43ff7-06a7-46db-add2-428ecba0b790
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
correlation: qa-ed229dd4-0391-43a4-94e8-de039f4b7acd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed229dd4-0391-43a4-94e8-de039f4b7acd
Content-Type: application/json

--- request body ---
{"handle":"qa-0cf08cdd9711","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed229dd4-0391-43a4-94e8-de039f4b7acd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed229dd4-0391-43a4-94e8-de039f4b7acd"}
```
