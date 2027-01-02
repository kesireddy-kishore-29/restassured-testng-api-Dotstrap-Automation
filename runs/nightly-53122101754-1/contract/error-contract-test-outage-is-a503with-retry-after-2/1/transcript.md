# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-002d005a-623a-4975-bd01-4b7bf2ada6b1` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-2b463d9b-4749-40f3-9aa5-d9034c064267` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-18808b74-2240-4d7e-81a3-0e7162122d33` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-7053be6f-5e2c-42c9-aed7-9c5626759c51` |
| 5 | `GET /v1/accounts/me` | 503 | 28 | `qa-4a38ed7a-6598-4c6d-abf4-663b20d3adff` |
| 6 | `POST /v1/auth/token` | 200 | 75 | `qa-655d8f7a-cdbc-4795-b6e9-990df3968155` |
| 7 | `DELETE /v1/accounts/me` | 204 | 60 | `qa-c7149169-7641-4b05-bdc0-b0c36aa0ebb0` |
| 8 | `POST /v1/auth/token` | 401 | 41 | `qa-cfea9962-587e-4e6a-8f6e-134aa8ff47be` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-e8d950fb-6413-4eaa-bdfd-978b1775e4c6` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-f9518458-90f7-47e5-82b0-f09e6b9b21b9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-002d005a-623a-4975-bd01-4b7bf2ada6b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-002d005a-623a-4975-bd01-4b7bf2ada6b1
Content-Type: application/json

--- request body ---
{"handle":"qa-34c7df4fd384","displayName":"QA 34c7df4fd384","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-002d005a-623a-4975-bd01-4b7bf2ada6b1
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
Location: /v1/accounts/qa-34c7df4fd384
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8afe826-5e3b-4510-9a3b-bbd66dc39833","handle":"qa-34c7df4fd384","displayName":"QA 34c7df4fd384","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.356541462Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b463d9b-4749-40f3-9aa5-d9034c064267

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b463d9b-4749-40f3-9aa5-d9034c064267
Content-Type: application/json

--- request body ---
{"handle":"qa-92ff06b1c652","displayName":"QA 92ff06b1c652","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b463d9b-4749-40f3-9aa5-d9034c064267
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-92ff06b1c652
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2dee8c62-c38f-42c7-a6d8-b9dc7085348f","handle":"qa-92ff06b1c652","displayName":"QA 92ff06b1c652","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.418188825Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-18808b74-2240-4d7e-81a3-0e7162122d33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18808b74-2240-4d7e-81a3-0e7162122d33
Content-Type: application/json

--- request body ---
{"handle":"qa-34c7df4fd384","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-18808b74-2240-4d7e-81a3-0e7162122d33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8afe826-5e3b-4510-9a3b-bbd66dc39833"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7053be6f-5e2c-42c9-aed7-9c5626759c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7053be6f-5e2c-42c9-aed7-9c5626759c51
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-92ff06b1c652","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-7053be6f-5e2c-42c9-aed7-9c5626759c51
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
Location: /v1/conversations/cnv_311c63f5-5015-4c06-b79d-5ed6126bdc2d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_311c63f5-5015-4c06-b79d-5ed6126bdc2d","subject":"Error contract","status":"open","region":"eu","participants":["qa-34c7df4fd384","qa-92ff06b1c652"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.518515073Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a38ed7a-6598-4c6d-abf4-663b20d3adff

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e0302f4b-5783-47ab-ac65-8e14938b321b
X-Correlation-Id: qa-4a38ed7a-6598-4c6d-abf4-663b20d3adff
Content-Type: application/json

--- response: 503 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a38ed7a-6598-4c6d-abf4-663b20d3adff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-4a38ed7a-6598-4c6d-abf4-663b20d3adff"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-655d8f7a-cdbc-4795-b6e9-990df3968155

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655d8f7a-cdbc-4795-b6e9-990df3968155
Content-Type: application/json

--- request body ---
{"handle":"qa-92ff06b1c652","password":"****"}

--- response: 200 in 75 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-655d8f7a-cdbc-4795-b6e9-990df3968155
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dee8c62-c38f-42c7-a6d8-b9dc7085348f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7149169-7641-4b05-bdc0-b0c36aa0ebb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7149169-7641-4b05-bdc0-b0c36aa0ebb0
Content-Type: application/json

--- response: 204 in 60 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7149169-7641-4b05-bdc0-b0c36aa0ebb0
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
correlation: qa-cfea9962-587e-4e6a-8f6e-134aa8ff47be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfea9962-587e-4e6a-8f6e-134aa8ff47be
Content-Type: application/json

--- request body ---
{"handle":"qa-92ff06b1c652","password":"****"}

--- response: 401 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfea9962-587e-4e6a-8f6e-134aa8ff47be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cfea9962-587e-4e6a-8f6e-134aa8ff47be"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8d950fb-6413-4eaa-bdfd-978b1775e4c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8d950fb-6413-4eaa-bdfd-978b1775e4c6
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8d950fb-6413-4eaa-bdfd-978b1775e4c6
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
correlation: qa-f9518458-90f7-47e5-82b0-f09e6b9b21b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9518458-90f7-47e5-82b0-f09e6b9b21b9
Content-Type: application/json

--- request body ---
{"handle":"qa-34c7df4fd384","password":"****"}

--- response: 401 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9518458-90f7-47e5-82b0-f09e6b9b21b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f9518458-90f7-47e5-82b0-f09e6b9b21b9"}
```
