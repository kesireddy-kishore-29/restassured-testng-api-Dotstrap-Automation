# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-ddc0b711-7ffd-426b-8e54-ad9407ef77bb` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-a83512f2-88c5-427a-86f0-45ced636bdfc` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-584ec8c5-ce43-418a-950d-c4e2590407d4` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-bb470817-0e76-429b-a3ea-61ac351555b7` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 13 | `qa-0fc62cdc-87ed-453c-93f8-1cc6f05354aa` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-c9cfe82c-924b-4c90-9d00-77ae5e2a473c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-f6e353e1-1d58-4569-a2fa-4009043a7da2` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-02a64381-ad93-49e9-8734-d416ff9a0aa8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-97ba5d91-6126-4110-8d27-ef3156588ef6` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-15cbca3b-ed71-4522-acb6-c2526d40214c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ddc0b711-7ffd-426b-8e54-ad9407ef77bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddc0b711-7ffd-426b-8e54-ad9407ef77bb
Content-Type: application/json

--- request body ---
{"handle":"qa-55c69f9d309b","displayName":"QA 55c69f9d309b","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddc0b711-7ffd-426b-8e54-ad9407ef77bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Location: /v1/accounts/qa-55c69f9d309b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee06b842-8e59-4685-bf3c-b9b36d29ae63","handle":"qa-55c69f9d309b","displayName":"QA 55c69f9d309b","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.800646950Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a83512f2-88c5-427a-86f0-45ced636bdfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a83512f2-88c5-427a-86f0-45ced636bdfc
Content-Type: application/json

--- request body ---
{"handle":"qa-4f5ab784f09a","displayName":"QA 4f5ab784f09a","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a83512f2-88c5-427a-86f0-45ced636bdfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Location: /v1/accounts/qa-4f5ab784f09a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b24a9cb-a609-4dc1-ac15-b4ca6afd6efb","handle":"qa-4f5ab784f09a","displayName":"QA 4f5ab784f09a","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.833603618Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-584ec8c5-ce43-418a-950d-c4e2590407d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584ec8c5-ce43-418a-950d-c4e2590407d4
Content-Type: application/json

--- request body ---
{"handle":"qa-55c69f9d309b","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-584ec8c5-ce43-418a-950d-c4e2590407d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee06b842-8e59-4685-bf3c-b9b36d29ae63"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bb470817-0e76-429b-a3ea-61ac351555b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb470817-0e76-429b-a3ea-61ac351555b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4f5ab784f09a","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb470817-0e76-429b-a3ea-61ac351555b7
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
Location: /v1/conversations/cnv_f6009714-8742-425f-a6e5-de9487ad24cb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f6009714-8742-425f-a6e5-de9487ad24cb","subject":"Error contract","status":"open","region":"eu","participants":["qa-55c69f9d309b","qa-4f5ab784f09a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.883509437Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f6009714-8742-425f-a6e5-de9487ad24cb/messages
correlation: qa-0fc62cdc-87ed-453c-93f8-1cc6f05354aa

--- request headers ---
Accept: application/json
X-Fault-Key: dbbfe616-993e-475f-b7b2-29acf8def51e
X-Fault: unavailable-once
X-Correlation-Id: qa-0fc62cdc-87ed-453c-93f8-1cc6f05354aa
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fc62cdc-87ed-453c-93f8-1cc6f05354aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_f6009714-8742-425f-a6e5-de9487ad24cb/messages","correlationId":"qa-0fc62cdc-87ed-453c-93f8-1cc6f05354aa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c9cfe82c-924b-4c90-9d00-77ae5e2a473c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9cfe82c-924b-4c90-9d00-77ae5e2a473c
Content-Type: application/json

--- request body ---
{"handle":"qa-4f5ab784f09a","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9cfe82c-924b-4c90-9d00-77ae5e2a473c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b24a9cb-a609-4dc1-ac15-b4ca6afd6efb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6e353e1-1d58-4569-a2fa-4009043a7da2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6e353e1-1d58-4569-a2fa-4009043a7da2
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6e353e1-1d58-4569-a2fa-4009043a7da2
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
correlation: qa-02a64381-ad93-49e9-8734-d416ff9a0aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02a64381-ad93-49e9-8734-d416ff9a0aa8
Content-Type: application/json

--- request body ---
{"handle":"qa-4f5ab784f09a","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02a64381-ad93-49e9-8734-d416ff9a0aa8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02a64381-ad93-49e9-8734-d416ff9a0aa8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97ba5d91-6126-4110-8d27-ef3156588ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97ba5d91-6126-4110-8d27-ef3156588ef6
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97ba5d91-6126-4110-8d27-ef3156588ef6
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
correlation: qa-15cbca3b-ed71-4522-acb6-c2526d40214c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15cbca3b-ed71-4522-acb6-c2526d40214c
Content-Type: application/json

--- request body ---
{"handle":"qa-55c69f9d309b","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15cbca3b-ed71-4522-acb6-c2526d40214c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15cbca3b-ed71-4522-acb6-c2526d40214c"}
```
