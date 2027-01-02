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
| 1 | `POST /v1/accounts` | 201 | 467 | `qa-0628ca2a-3d28-4be9-b4b1-f47952803dcd` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-42000ad8-e1f0-4fc9-b327-da361adf6a11` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-17b12394-a24c-4e9f-a96c-6b16d6f4314e` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-0b94a371-3302-481d-8da9-fb8cf49c9fc8` |
| 5 | `GET /v1/accounts/me` | 503 | 37 | `qa-6c715a44-3175-4dbe-a364-5c5f533e5143` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-7808cfd0-4fd5-473f-af68-5041b3804a7c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c2cbce8e-eb0a-4134-986b-92d796c62ca9` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-34f357ee-d030-4565-a24b-5f9b8feca7a2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-8fffdb9e-8505-4fff-9d0c-e2f3cd5d2d9c` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-f28249b9-193f-4f58-90fa-935757da04a8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0628ca2a-3d28-4be9-b4b1-f47952803dcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0628ca2a-3d28-4be9-b4b1-f47952803dcd
Content-Type: application/json

--- request body ---
{"handle":"qa-910beef6234c","displayName":"QA 910beef6234c","password":"****","region":"eu"}

--- response: 201 in 467 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0628ca2a-3d28-4be9-b4b1-f47952803dcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-910beef6234c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6337314e-a22f-4ddd-a21a-a34d3830a0de","handle":"qa-910beef6234c","displayName":"QA 910beef6234c","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.966528885Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-42000ad8-e1f0-4fc9-b327-da361adf6a11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42000ad8-e1f0-4fc9-b327-da361adf6a11
Content-Type: application/json

--- request body ---
{"handle":"qa-6eefcd5e82ae","displayName":"QA 6eefcd5e82ae","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-42000ad8-e1f0-4fc9-b327-da361adf6a11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-6eefcd5e82ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe724790-ea5b-49a8-8469-7e9ea93af3a6","handle":"qa-6eefcd5e82ae","displayName":"QA 6eefcd5e82ae","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.363010759Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-17b12394-a24c-4e9f-a96c-6b16d6f4314e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17b12394-a24c-4e9f-a96c-6b16d6f4314e
Content-Type: application/json

--- request body ---
{"handle":"qa-910beef6234c","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-17b12394-a24c-4e9f-a96c-6b16d6f4314e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6337314e-a22f-4ddd-a21a-a34d3830a0de"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0b94a371-3302-481d-8da9-fb8cf49c9fc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b94a371-3302-481d-8da9-fb8cf49c9fc8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6eefcd5e82ae","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b94a371-3302-481d-8da9-fb8cf49c9fc8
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
Location: /v1/conversations/cnv_f2db05a0-8963-4362-82f0-5a5e9939a046
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f2db05a0-8963-4362-82f0-5a5e9939a046","subject":"Error contract","status":"open","region":"eu","participants":["qa-910beef6234c","qa-6eefcd5e82ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.550042653Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-6c715a44-3175-4dbe-a364-5c5f533e5143

--- request headers ---
Accept: application/json
X-Fault-Key: 16c5d20a-bd5a-4328-93c9-53e6135b0bd2
X-Fault: unavailable-once
X-Correlation-Id: qa-6c715a44-3175-4dbe-a364-5c5f533e5143
Content-Type: application/json

--- response: 503 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c715a44-3175-4dbe-a364-5c5f533e5143
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-6c715a44-3175-4dbe-a364-5c5f533e5143"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7808cfd0-4fd5-473f-af68-5041b3804a7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7808cfd0-4fd5-473f-af68-5041b3804a7c
Content-Type: application/json

--- request body ---
{"handle":"qa-6eefcd5e82ae","password":"****"}

--- response: 200 in 40 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7808cfd0-4fd5-473f-af68-5041b3804a7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe724790-ea5b-49a8-8469-7e9ea93af3a6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2cbce8e-eb0a-4134-986b-92d796c62ca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2cbce8e-eb0a-4134-986b-92d796c62ca9
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2cbce8e-eb0a-4134-986b-92d796c62ca9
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
correlation: qa-34f357ee-d030-4565-a24b-5f9b8feca7a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34f357ee-d030-4565-a24b-5f9b8feca7a2
Content-Type: application/json

--- request body ---
{"handle":"qa-6eefcd5e82ae","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34f357ee-d030-4565-a24b-5f9b8feca7a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34f357ee-d030-4565-a24b-5f9b8feca7a2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fffdb9e-8505-4fff-9d0c-e2f3cd5d2d9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fffdb9e-8505-4fff-9d0c-e2f3cd5d2d9c
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fffdb9e-8505-4fff-9d0c-e2f3cd5d2d9c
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
correlation: qa-f28249b9-193f-4f58-90fa-935757da04a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f28249b9-193f-4f58-90fa-935757da04a8
Content-Type: application/json

--- request body ---
{"handle":"qa-910beef6234c","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f28249b9-193f-4f58-90fa-935757da04a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f28249b9-193f-4f58-90fa-935757da04a8"}
```
