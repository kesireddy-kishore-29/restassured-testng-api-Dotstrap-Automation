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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-dc5dd9eb-e268-4914-9a04-c40b9d892641` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-c343f74f-6581-4ceb-86af-23aa9baea0b7` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-42173bd9-2949-4478-ba58-d14c9cf7cd09` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5bd4c428-2a23-457c-8670-fc24bd641ef4` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 26 | `qa-be4ea2d9-6e13-4d7e-8129-51c548005524` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-74ede6e0-8d0e-4d28-9d8a-4b04ea8787ad` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-4e2eca9e-ca59-45c8-a538-6b794d00aad4` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-9e422e94-f667-4540-8330-2d0c88565a01` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-eb986bdc-9932-42d8-a09f-a46520a06ca0` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-03f63af5-b570-4907-b40c-889a07b74dbe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc5dd9eb-e268-4914-9a04-c40b9d892641

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc5dd9eb-e268-4914-9a04-c40b9d892641
Content-Type: application/json

--- request body ---
{"handle":"qa-55e5a986baa9","displayName":"QA 55e5a986baa9","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc5dd9eb-e268-4914-9a04-c40b9d892641
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Location: /v1/accounts/qa-55e5a986baa9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1d84318-39b5-457d-9543-c81c25723540","handle":"qa-55e5a986baa9","displayName":"QA 55e5a986baa9","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.722475412Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c343f74f-6581-4ceb-86af-23aa9baea0b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c343f74f-6581-4ceb-86af-23aa9baea0b7
Content-Type: application/json

--- request body ---
{"handle":"qa-11c5d3584855","displayName":"QA 11c5d3584855","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c343f74f-6581-4ceb-86af-23aa9baea0b7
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
Location: /v1/accounts/qa-11c5d3584855
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9c5e0b8-a2b5-4975-8c00-08aa314cc661","handle":"qa-11c5d3584855","displayName":"QA 11c5d3584855","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.760343994Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-42173bd9-2949-4478-ba58-d14c9cf7cd09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42173bd9-2949-4478-ba58-d14c9cf7cd09
Content-Type: application/json

--- request body ---
{"handle":"qa-55e5a986baa9","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-42173bd9-2949-4478-ba58-d14c9cf7cd09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1d84318-39b5-457d-9543-c81c25723540"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5bd4c428-2a23-457c-8670-fc24bd641ef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bd4c428-2a23-457c-8670-fc24bd641ef4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-11c5d3584855","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bd4c428-2a23-457c-8670-fc24bd641ef4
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
Location: /v1/conversations/cnv_31108b59-c816-436d-8d60-cd5c1e8dfdb0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_31108b59-c816-436d-8d60-cd5c1e8dfdb0","subject":"Error contract","status":"open","region":"eu","participants":["qa-55e5a986baa9","qa-11c5d3584855"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.840068458Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_31108b59-c816-436d-8d60-cd5c1e8dfdb0/messages
correlation: qa-be4ea2d9-6e13-4d7e-8129-51c548005524

--- request headers ---
Accept: application/json
X-Fault-Key: 17eaf6c5-5f7d-4072-9a5f-7416344b9e68
X-Fault: unavailable-once
X-Correlation-Id: qa-be4ea2d9-6e13-4d7e-8129-51c548005524
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be4ea2d9-6e13-4d7e-8129-51c548005524
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_31108b59-c816-436d-8d60-cd5c1e8dfdb0/messages","correlationId":"qa-be4ea2d9-6e13-4d7e-8129-51c548005524"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-74ede6e0-8d0e-4d28-9d8a-4b04ea8787ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ede6e0-8d0e-4d28-9d8a-4b04ea8787ad
Content-Type: application/json

--- request body ---
{"handle":"qa-11c5d3584855","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-74ede6e0-8d0e-4d28-9d8a-4b04ea8787ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9c5e0b8-a2b5-4975-8c00-08aa314cc661"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4e2eca9e-ca59-45c8-a538-6b794d00aad4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e2eca9e-ca59-45c8-a538-6b794d00aad4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4e2eca9e-ca59-45c8-a538-6b794d00aad4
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
correlation: qa-9e422e94-f667-4540-8330-2d0c88565a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e422e94-f667-4540-8330-2d0c88565a01
Content-Type: application/json

--- request body ---
{"handle":"qa-11c5d3584855","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e422e94-f667-4540-8330-2d0c88565a01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e422e94-f667-4540-8330-2d0c88565a01"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb986bdc-9932-42d8-a09f-a46520a06ca0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb986bdc-9932-42d8-a09f-a46520a06ca0
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb986bdc-9932-42d8-a09f-a46520a06ca0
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
correlation: qa-03f63af5-b570-4907-b40c-889a07b74dbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03f63af5-b570-4907-b40c-889a07b74dbe
Content-Type: application/json

--- request body ---
{"handle":"qa-55e5a986baa9","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03f63af5-b570-4907-b40c-889a07b74dbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03f63af5-b570-4907-b40c-889a07b74dbe"}
```
