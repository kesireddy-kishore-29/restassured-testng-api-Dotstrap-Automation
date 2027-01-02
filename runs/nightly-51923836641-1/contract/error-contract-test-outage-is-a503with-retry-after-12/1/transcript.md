# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-5da1c640-1728-4c1a-b756-4b01f7c12fee` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-47739c83-05d6-4825-ad9c-8eb3e83c7138` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-8d88bee5-8d46-4e52-a4b9-0dd87635d2cb` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-2af2050e-1610-49fe-80e9-de3a1c7a36ce` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 19 | `qa-b98c7098-4870-4c3d-b156-cbcba89daf2d` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-cfd0507d-ca7e-40b9-a6d9-3198aa02c8fc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-b1457f07-6f03-4d64-b01b-b44cd4d4ba27` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-6a5c22c8-de7b-42f4-b28c-b470d5a43c8b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-8bbb6f0d-6606-4b6d-89af-713cf57d08c3` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-ff7991a7-5086-41a6-bc4b-4448ea050b97` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5da1c640-1728-4c1a-b756-4b01f7c12fee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5da1c640-1728-4c1a-b756-4b01f7c12fee
Content-Type: application/json

--- request body ---
{"handle":"qa-f1bf3f96350b","displayName":"QA f1bf3f96350b","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5da1c640-1728-4c1a-b756-4b01f7c12fee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Location: /v1/accounts/qa-f1bf3f96350b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_796f6c36-6ff7-41aa-9a5a-a312153c1c82","handle":"qa-f1bf3f96350b","displayName":"QA f1bf3f96350b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.850799202Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-47739c83-05d6-4825-ad9c-8eb3e83c7138

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47739c83-05d6-4825-ad9c-8eb3e83c7138
Content-Type: application/json

--- request body ---
{"handle":"qa-19f713407661","displayName":"QA 19f713407661","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-47739c83-05d6-4825-ad9c-8eb3e83c7138
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Location: /v1/accounts/qa-19f713407661
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f65ba38-e7ce-4809-a958-b42d080121ac","handle":"qa-19f713407661","displayName":"QA 19f713407661","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.893198271Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d88bee5-8d46-4e52-a4b9-0dd87635d2cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d88bee5-8d46-4e52-a4b9-0dd87635d2cb
Content-Type: application/json

--- request body ---
{"handle":"qa-f1bf3f96350b","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d88bee5-8d46-4e52-a4b9-0dd87635d2cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_796f6c36-6ff7-41aa-9a5a-a312153c1c82"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2af2050e-1610-49fe-80e9-de3a1c7a36ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2af2050e-1610-49fe-80e9-de3a1c7a36ce
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-19f713407661","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2af2050e-1610-49fe-80e9-de3a1c7a36ce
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
Location: /v1/conversations/cnv_d69d4cb2-2b88-482b-84f6-5b0f3220edc1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d69d4cb2-2b88-482b-84f6-5b0f3220edc1","subject":"Error contract","status":"open","region":"eu","participants":["qa-f1bf3f96350b","qa-19f713407661"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.968838752Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d69d4cb2-2b88-482b-84f6-5b0f3220edc1/close
correlation: qa-b98c7098-4870-4c3d-b156-cbcba89daf2d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 58a28436-7a41-4867-b13e-b542bb441d48
X-Correlation-Id: qa-b98c7098-4870-4c3d-b156-cbcba89daf2d
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b98c7098-4870-4c3d-b156-cbcba89daf2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d69d4cb2-2b88-482b-84f6-5b0f3220edc1/close","correlationId":"qa-b98c7098-4870-4c3d-b156-cbcba89daf2d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cfd0507d-ca7e-40b9-a6d9-3198aa02c8fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfd0507d-ca7e-40b9-a6d9-3198aa02c8fc
Content-Type: application/json

--- request body ---
{"handle":"qa-19f713407661","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfd0507d-ca7e-40b9-a6d9-3198aa02c8fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f65ba38-e7ce-4809-a958-b42d080121ac"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1457f07-6f03-4d64-b01b-b44cd4d4ba27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1457f07-6f03-4d64-b01b-b44cd4d4ba27
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1457f07-6f03-4d64-b01b-b44cd4d4ba27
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
correlation: qa-6a5c22c8-de7b-42f4-b28c-b470d5a43c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a5c22c8-de7b-42f4-b28c-b470d5a43c8b
Content-Type: application/json

--- request body ---
{"handle":"qa-19f713407661","password":"****"}

--- response: 401 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a5c22c8-de7b-42f4-b28c-b470d5a43c8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a5c22c8-de7b-42f4-b28c-b470d5a43c8b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8bbb6f0d-6606-4b6d-89af-713cf57d08c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bbb6f0d-6606-4b6d-89af-713cf57d08c3
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8bbb6f0d-6606-4b6d-89af-713cf57d08c3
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
correlation: qa-ff7991a7-5086-41a6-bc4b-4448ea050b97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff7991a7-5086-41a6-bc4b-4448ea050b97
Content-Type: application/json

--- request body ---
{"handle":"qa-f1bf3f96350b","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff7991a7-5086-41a6-bc4b-4448ea050b97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff7991a7-5086-41a6-bc4b-4448ea050b97"}
```
