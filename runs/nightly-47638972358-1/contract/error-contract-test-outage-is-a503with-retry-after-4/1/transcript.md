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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-0c1020e1-8c79-471c-8f85-71fe29ba8c1d` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-bb1ad14d-a2ba-4e1f-8156-c27a1fd86613` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-ae56de60-ef55-4129-8cdb-dd7a33a3d40e` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-e3b867b8-c20b-421b-acec-0a63705d6ae7` |
| 5 | `DELETE /v1/accounts/me` | 503 | 11 | `qa-85cec358-2281-415b-939f-65dabadc9013` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-751b76ec-1914-43cf-b80f-500c70cf5104` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3fdbdbec-7947-4925-801d-8bbdbc376273` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-467bac8d-0b55-4824-af4f-3c1f98595b69` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-3e1c505f-5dd7-4cb7-8d39-b7967a64b683` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-8039bfc5-7e09-4460-b411-24cff4216b39` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c1020e1-8c79-471c-8f85-71fe29ba8c1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c1020e1-8c79-471c-8f85-71fe29ba8c1d
Content-Type: application/json

--- request body ---
{"handle":"qa-e1639c076c29","displayName":"QA e1639c076c29","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c1020e1-8c79-471c-8f85-71fe29ba8c1d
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
Location: /v1/accounts/qa-e1639c076c29
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da2556ac-9660-4cac-b481-a31c71efa0dd","handle":"qa-e1639c076c29","displayName":"QA e1639c076c29","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.317766358Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bb1ad14d-a2ba-4e1f-8156-c27a1fd86613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb1ad14d-a2ba-4e1f-8156-c27a1fd86613
Content-Type: application/json

--- request body ---
{"handle":"qa-fbbcbbc9120b","displayName":"QA fbbcbbc9120b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb1ad14d-a2ba-4e1f-8156-c27a1fd86613
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-fbbcbbc9120b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4ab82e5e-1f2d-4aa7-be57-969eb0dc3598","handle":"qa-fbbcbbc9120b","displayName":"QA fbbcbbc9120b","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.344520631Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ae56de60-ef55-4129-8cdb-dd7a33a3d40e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae56de60-ef55-4129-8cdb-dd7a33a3d40e
Content-Type: application/json

--- request body ---
{"handle":"qa-e1639c076c29","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae56de60-ef55-4129-8cdb-dd7a33a3d40e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da2556ac-9660-4cac-b481-a31c71efa0dd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e3b867b8-c20b-421b-acec-0a63705d6ae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b867b8-c20b-421b-acec-0a63705d6ae7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fbbcbbc9120b","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3b867b8-c20b-421b-acec-0a63705d6ae7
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
Location: /v1/conversations/cnv_de135490-c569-4671-9abe-46f0e6c74d6c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_de135490-c569-4671-9abe-46f0e6c74d6c","subject":"Error contract","status":"open","region":"eu","participants":["qa-e1639c076c29","qa-fbbcbbc9120b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.430774789Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85cec358-2281-415b-939f-65dabadc9013

--- request headers ---
Accept: application/json
X-Fault-Key: dc0f28cd-3236-403e-8cfd-89edefd31585
X-Fault: unavailable-once
X-Correlation-Id: qa-85cec358-2281-415b-939f-65dabadc9013
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85cec358-2281-415b-939f-65dabadc9013
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-85cec358-2281-415b-939f-65dabadc9013"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-751b76ec-1914-43cf-b80f-500c70cf5104

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-751b76ec-1914-43cf-b80f-500c70cf5104
Content-Type: application/json

--- request body ---
{"handle":"qa-fbbcbbc9120b","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-751b76ec-1914-43cf-b80f-500c70cf5104
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4ab82e5e-1f2d-4aa7-be57-969eb0dc3598"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3fdbdbec-7947-4925-801d-8bbdbc376273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fdbdbec-7947-4925-801d-8bbdbc376273
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3fdbdbec-7947-4925-801d-8bbdbc376273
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
correlation: qa-467bac8d-0b55-4824-af4f-3c1f98595b69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-467bac8d-0b55-4824-af4f-3c1f98595b69
Content-Type: application/json

--- request body ---
{"handle":"qa-fbbcbbc9120b","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-467bac8d-0b55-4824-af4f-3c1f98595b69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-467bac8d-0b55-4824-af4f-3c1f98595b69"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e1c505f-5dd7-4cb7-8d39-b7967a64b683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e1c505f-5dd7-4cb7-8d39-b7967a64b683
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e1c505f-5dd7-4cb7-8d39-b7967a64b683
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
correlation: qa-8039bfc5-7e09-4460-b411-24cff4216b39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8039bfc5-7e09-4460-b411-24cff4216b39
Content-Type: application/json

--- request body ---
{"handle":"qa-e1639c076c29","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8039bfc5-7e09-4460-b411-24cff4216b39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8039bfc5-7e09-4460-b411-24cff4216b39"}
```
