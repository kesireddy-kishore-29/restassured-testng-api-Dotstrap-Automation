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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-9a081090-2fe3-4e31-b1c0-e762bb7b8c89` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-2b20df6f-de7a-4076-96a5-1855e630eb05` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-719af4ed-411e-4b29-bcc6-eba80301ce25` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-9f1454b2-bca8-4108-9e11-837fbcb378f4` |
| 5 | `DELETE /v1/accounts/me` | 503 | 25 | `qa-e10c2f0b-b301-482b-819f-f9996609ebcc` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-153e99fa-ed84-4c8d-ada0-56710e6cb10f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-7b9e4027-3606-470c-8f9b-682969874f3d` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-a1c7903d-4c05-42e0-a7c9-06c20d92287d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-f7e8b5b9-0c6f-4986-ba6e-e515157f9020` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-62158533-2947-4747-be73-f6615ac78842` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a081090-2fe3-4e31-b1c0-e762bb7b8c89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a081090-2fe3-4e31-b1c0-e762bb7b8c89
Content-Type: application/json

--- request body ---
{"handle":"qa-ba8188d2cff8","displayName":"QA ba8188d2cff8","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a081090-2fe3-4e31-b1c0-e762bb7b8c89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Location: /v1/accounts/qa-ba8188d2cff8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c13de68-6e75-4166-82b6-c6664896414a","handle":"qa-ba8188d2cff8","displayName":"QA ba8188d2cff8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.951399651Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b20df6f-de7a-4076-96a5-1855e630eb05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b20df6f-de7a-4076-96a5-1855e630eb05
Content-Type: application/json

--- request body ---
{"handle":"qa-0574549c9158","displayName":"QA 0574549c9158","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b20df6f-de7a-4076-96a5-1855e630eb05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-0574549c9158
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b7f7b713-e683-473e-85f3-1f22fc3bb589","handle":"qa-0574549c9158","displayName":"QA 0574549c9158","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.979149590Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-719af4ed-411e-4b29-bcc6-eba80301ce25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719af4ed-411e-4b29-bcc6-eba80301ce25
Content-Type: application/json

--- request body ---
{"handle":"qa-ba8188d2cff8","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-719af4ed-411e-4b29-bcc6-eba80301ce25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c13de68-6e75-4166-82b6-c6664896414a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9f1454b2-bca8-4108-9e11-837fbcb378f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f1454b2-bca8-4108-9e11-837fbcb378f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0574549c9158","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f1454b2-bca8-4108-9e11-837fbcb378f4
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
Location: /v1/conversations/cnv_09d38e6c-bc50-4732-b934-8ebba238c252
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_09d38e6c-bc50-4732-b934-8ebba238c252","subject":"Error contract","status":"open","region":"eu","participants":["qa-ba8188d2cff8","qa-0574549c9158"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.050606736Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e10c2f0b-b301-482b-819f-f9996609ebcc

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: bcf15339-aec9-4930-b5c2-e5ca64113006
X-Correlation-Id: qa-e10c2f0b-b301-482b-819f-f9996609ebcc
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e10c2f0b-b301-482b-819f-f9996609ebcc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-e10c2f0b-b301-482b-819f-f9996609ebcc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-153e99fa-ed84-4c8d-ada0-56710e6cb10f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-153e99fa-ed84-4c8d-ada0-56710e6cb10f
Content-Type: application/json

--- request body ---
{"handle":"qa-0574549c9158","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-153e99fa-ed84-4c8d-ada0-56710e6cb10f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7f7b713-e683-473e-85f3-1f22fc3bb589"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b9e4027-3606-470c-8f9b-682969874f3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b9e4027-3606-470c-8f9b-682969874f3d
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b9e4027-3606-470c-8f9b-682969874f3d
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
correlation: qa-a1c7903d-4c05-42e0-a7c9-06c20d92287d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1c7903d-4c05-42e0-a7c9-06c20d92287d
Content-Type: application/json

--- request body ---
{"handle":"qa-0574549c9158","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1c7903d-4c05-42e0-a7c9-06c20d92287d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1c7903d-4c05-42e0-a7c9-06c20d92287d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7e8b5b9-0c6f-4986-ba6e-e515157f9020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7e8b5b9-0c6f-4986-ba6e-e515157f9020
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7e8b5b9-0c6f-4986-ba6e-e515157f9020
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
correlation: qa-62158533-2947-4747-be73-f6615ac78842

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62158533-2947-4747-be73-f6615ac78842
Content-Type: application/json

--- request body ---
{"handle":"qa-ba8188d2cff8","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62158533-2947-4747-be73-f6615ac78842
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62158533-2947-4747-be73-f6615ac78842"}
```
