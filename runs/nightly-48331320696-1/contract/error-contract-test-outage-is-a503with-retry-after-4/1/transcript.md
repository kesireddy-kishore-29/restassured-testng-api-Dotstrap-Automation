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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-9416cbe0-032f-4741-ac9d-d0241de65d06` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-7177d188-63e0-4215-923d-4e2c4efe1042` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-2d983bbc-1a90-4e68-9be0-e3833e15ee11` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-a455e745-1521-4618-900f-fb28cfdff180` |
| 5 | `DELETE /v1/accounts/me` | 503 | 18 | `qa-ca4b900f-bd0a-4b80-b584-5c00ba4e5c72` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-3c4144ec-8cba-4b42-9dee-41a651695391` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-69378591-c9e2-4edf-be16-ead4c881d91e` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-dee4fda5-9048-462c-b9e7-b6159861552f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-19eefa29-f542-4935-9869-81db8b29dbc0` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-4c7e2ac2-eb27-468c-b0a7-1e703f4200ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9416cbe0-032f-4741-ac9d-d0241de65d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9416cbe0-032f-4741-ac9d-d0241de65d06
Content-Type: application/json

--- request body ---
{"handle":"qa-2b71e560afc9","displayName":"QA 2b71e560afc9","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9416cbe0-032f-4741-ac9d-d0241de65d06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Location: /v1/accounts/qa-2b71e560afc9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f78f0f2b-0137-43c4-abb5-1fd714240fcb","handle":"qa-2b71e560afc9","displayName":"QA 2b71e560afc9","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.191712379Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7177d188-63e0-4215-923d-4e2c4efe1042

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7177d188-63e0-4215-923d-4e2c4efe1042
Content-Type: application/json

--- request body ---
{"handle":"qa-b42e102ea1f8","displayName":"QA b42e102ea1f8","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7177d188-63e0-4215-923d-4e2c4efe1042
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Location: /v1/accounts/qa-b42e102ea1f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_057c8d65-f33c-49c9-9342-61bfc3950587","handle":"qa-b42e102ea1f8","displayName":"QA b42e102ea1f8","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.269117120Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2d983bbc-1a90-4e68-9be0-e3833e15ee11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d983bbc-1a90-4e68-9be0-e3833e15ee11
Content-Type: application/json

--- request body ---
{"handle":"qa-2b71e560afc9","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d983bbc-1a90-4e68-9be0-e3833e15ee11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f78f0f2b-0137-43c4-abb5-1fd714240fcb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a455e745-1521-4618-900f-fb28cfdff180

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a455e745-1521-4618-900f-fb28cfdff180
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b42e102ea1f8","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a455e745-1521-4618-900f-fb28cfdff180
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
Location: /v1/conversations/cnv_e7a4ce60-81af-49a2-bff0-c8b7534ff340
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e7a4ce60-81af-49a2-bff0-c8b7534ff340","subject":"Error contract","status":"open","region":"eu","participants":["qa-2b71e560afc9","qa-b42e102ea1f8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.337401298Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca4b900f-bd0a-4b80-b584-5c00ba4e5c72

--- request headers ---
Accept: application/json
X-Fault-Key: 67135774-70ce-412f-8534-a51da0fa64f5
X-Fault: unavailable-once
X-Correlation-Id: qa-ca4b900f-bd0a-4b80-b584-5c00ba4e5c72
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca4b900f-bd0a-4b80-b584-5c00ba4e5c72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-ca4b900f-bd0a-4b80-b584-5c00ba4e5c72"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3c4144ec-8cba-4b42-9dee-41a651695391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c4144ec-8cba-4b42-9dee-41a651695391
Content-Type: application/json

--- request body ---
{"handle":"qa-b42e102ea1f8","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c4144ec-8cba-4b42-9dee-41a651695391
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_057c8d65-f33c-49c9-9342-61bfc3950587"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69378591-c9e2-4edf-be16-ead4c881d91e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69378591-c9e2-4edf-be16-ead4c881d91e
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69378591-c9e2-4edf-be16-ead4c881d91e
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
correlation: qa-dee4fda5-9048-462c-b9e7-b6159861552f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee4fda5-9048-462c-b9e7-b6159861552f
Content-Type: application/json

--- request body ---
{"handle":"qa-b42e102ea1f8","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dee4fda5-9048-462c-b9e7-b6159861552f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dee4fda5-9048-462c-b9e7-b6159861552f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-19eefa29-f542-4935-9869-81db8b29dbc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19eefa29-f542-4935-9869-81db8b29dbc0
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-19eefa29-f542-4935-9869-81db8b29dbc0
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
correlation: qa-4c7e2ac2-eb27-468c-b0a7-1e703f4200ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c7e2ac2-eb27-468c-b0a7-1e703f4200ed
Content-Type: application/json

--- request body ---
{"handle":"qa-2b71e560afc9","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c7e2ac2-eb27-468c-b0a7-1e703f4200ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c7e2ac2-eb27-468c-b0a7-1e703f4200ed"}
```
