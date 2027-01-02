# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 578 | `qa-863cec7b-d517-4271-811a-4d57aa89365c` |
| 2 | `POST /v1/accounts` | 201 | 93 | `qa-b2bd8a26-7e98-4449-b085-ac7b26e963bd` |
| 3 | `POST /v1/auth/token` | 200 | 90 | `qa-84157c2c-e424-4a28-94bd-b1f6f8615fb4` |
| 4 | `POST /v1/conversations` | 201 | 75 | `qa-67b65004-5f6b-4e8d-8e97-0931ea84891d` |
| 5 | `POST /v1/accounts` | 503 | 44 | `qa-8f06a936-dc55-49cf-831e-8c6a3678c4a7` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-9668f5b0-36a7-46bf-9b77-3f1419c7e291` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-2c83335c-f33a-48ac-99de-f98a30d346d5` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-a596a41e-63af-47c8-9fc5-d619b26f2521` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-fa976743-a608-4945-924d-2cee6b0ed43b` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-9bab6907-15cc-43c0-8c98-00273e8cf56b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-863cec7b-d517-4271-811a-4d57aa89365c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-863cec7b-d517-4271-811a-4d57aa89365c
Content-Type: application/json

--- request body ---
{"handle":"qa-7c9047101d90","displayName":"QA 7c9047101d90","password":"****","region":"eu"}

--- response: 201 in 578 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-863cec7b-d517-4271-811a-4d57aa89365c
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
Location: /v1/accounts/qa-7c9047101d90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_938ef959-7ef1-48e3-874c-589a18bcfb37","handle":"qa-7c9047101d90","displayName":"QA 7c9047101d90","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.573551702Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2bd8a26-7e98-4449-b085-ac7b26e963bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2bd8a26-7e98-4449-b085-ac7b26e963bd
Content-Type: application/json

--- request body ---
{"handle":"qa-a21c7d6f2c41","displayName":"QA a21c7d6f2c41","password":"****","region":"eu"}

--- response: 201 in 93 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2bd8a26-7e98-4449-b085-ac7b26e963bd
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
Location: /v1/accounts/qa-a21c7d6f2c41
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9713168-db04-47ec-a08b-3570e33adc17","handle":"qa-a21c7d6f2c41","displayName":"QA a21c7d6f2c41","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.026148041Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-84157c2c-e424-4a28-94bd-b1f6f8615fb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84157c2c-e424-4a28-94bd-b1f6f8615fb4
Content-Type: application/json

--- request body ---
{"handle":"qa-7c9047101d90","password":"****"}

--- response: 200 in 90 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-84157c2c-e424-4a28-94bd-b1f6f8615fb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_938ef959-7ef1-48e3-874c-589a18bcfb37"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-67b65004-5f6b-4e8d-8e97-0931ea84891d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67b65004-5f6b-4e8d-8e97-0931ea84891d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a21c7d6f2c41","subject":"Error contract","message":"Hi"}

--- response: 201 in 75 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-67b65004-5f6b-4e8d-8e97-0931ea84891d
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
Location: /v1/conversations/cnv_70ac6f59-da3a-4e18-ac56-f52e842263e8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_70ac6f59-da3a-4e18-ac56-f52e842263e8","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c9047101d90","qa-a21c7d6f2c41"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.302660576Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-8f06a936-dc55-49cf-831e-8c6a3678c4a7

--- request headers ---
Accept: application/json
X-Fault-Key: f1a41dab-e15a-4fb0-b091-81e245b466b1
X-Fault: unavailable-once
X-Correlation-Id: qa-8f06a936-dc55-49cf-831e-8c6a3678c4a7
Content-Type: application/json

--- request body ---
{"handle":"qa-ba0555968e46","displayName":"QA ba0555968e46","password":"****","region":"eu"}

--- response: 503 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f06a936-dc55-49cf-831e-8c6a3678c4a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-8f06a936-dc55-49cf-831e-8c6a3678c4a7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9668f5b0-36a7-46bf-9b77-3f1419c7e291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9668f5b0-36a7-46bf-9b77-3f1419c7e291
Content-Type: application/json

--- request body ---
{"handle":"qa-a21c7d6f2c41","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9668f5b0-36a7-46bf-9b77-3f1419c7e291
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9713168-db04-47ec-a08b-3570e33adc17"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c83335c-f33a-48ac-99de-f98a30d346d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c83335c-f33a-48ac-99de-f98a30d346d5
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c83335c-f33a-48ac-99de-f98a30d346d5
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
correlation: qa-a596a41e-63af-47c8-9fc5-d619b26f2521

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a596a41e-63af-47c8-9fc5-d619b26f2521
Content-Type: application/json

--- request body ---
{"handle":"qa-a21c7d6f2c41","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a596a41e-63af-47c8-9fc5-d619b26f2521
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a596a41e-63af-47c8-9fc5-d619b26f2521"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa976743-a608-4945-924d-2cee6b0ed43b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa976743-a608-4945-924d-2cee6b0ed43b
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa976743-a608-4945-924d-2cee6b0ed43b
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
correlation: qa-9bab6907-15cc-43c0-8c98-00273e8cf56b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bab6907-15cc-43c0-8c98-00273e8cf56b
Content-Type: application/json

--- request body ---
{"handle":"qa-7c9047101d90","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9bab6907-15cc-43c0-8c98-00273e8cf56b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9bab6907-15cc-43c0-8c98-00273e8cf56b"}
```
