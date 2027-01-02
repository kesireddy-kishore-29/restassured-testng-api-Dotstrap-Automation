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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-7c169899-c3e4-4db9-98ee-1cef9ce93ef1` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-328a4d32-53cf-4eac-9bd8-14a9ff732744` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-7125aae7-1589-430e-85bd-d4c308401a21` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-f8be5304-15fe-44d6-b63a-d94baf1169b8` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 18 | `qa-5c976910-6892-4fdc-a6ca-fe1a39f3bba3` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-b66057b1-50cf-4a0b-b12f-5a030fed8e79` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-fc443202-0f4d-4614-84e5-7bafe7dd1c73` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-54dacd3b-8ffa-4ef3-b304-07de4d2a5e7d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-0660ce06-6ede-48ed-8d3f-616d4bd51491` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-a1197056-d20a-4649-928d-91fd085e487f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7c169899-c3e4-4db9-98ee-1cef9ce93ef1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c169899-c3e4-4db9-98ee-1cef9ce93ef1
Content-Type: application/json

--- request body ---
{"handle":"qa-74ca16c09581","displayName":"QA 74ca16c09581","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c169899-c3e4-4db9-98ee-1cef9ce93ef1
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
Location: /v1/accounts/qa-74ca16c09581
X-Served-Region: eu
Content-Length: 181

{"id":"acc_66136dba-6b9d-4827-b285-fbd9811b0537","handle":"qa-74ca16c09581","displayName":"QA 74ca16c09581","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.921700858Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-328a4d32-53cf-4eac-9bd8-14a9ff732744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-328a4d32-53cf-4eac-9bd8-14a9ff732744
Content-Type: application/json

--- request body ---
{"handle":"qa-2af84d827659","displayName":"QA 2af84d827659","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-328a4d32-53cf-4eac-9bd8-14a9ff732744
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
Location: /v1/accounts/qa-2af84d827659
X-Served-Region: eu
Content-Length: 181

{"id":"acc_32adfdd9-de3b-4012-bb4c-3bf55df082fa","handle":"qa-2af84d827659","displayName":"QA 2af84d827659","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.994190206Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7125aae7-1589-430e-85bd-d4c308401a21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7125aae7-1589-430e-85bd-d4c308401a21
Content-Type: application/json

--- request body ---
{"handle":"qa-74ca16c09581","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7125aae7-1589-430e-85bd-d4c308401a21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66136dba-6b9d-4827-b285-fbd9811b0537"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f8be5304-15fe-44d6-b63a-d94baf1169b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8be5304-15fe-44d6-b63a-d94baf1169b8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2af84d827659","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8be5304-15fe-44d6-b63a-d94baf1169b8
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
Location: /v1/conversations/cnv_8c847322-6d4e-4892-bc88-714a23d7b5ff
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8c847322-6d4e-4892-bc88-714a23d7b5ff","subject":"Error contract","status":"open","region":"eu","participants":["qa-74ca16c09581","qa-2af84d827659"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.101988372Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8c847322-6d4e-4892-bc88-714a23d7b5ff/messages
correlation: qa-5c976910-6892-4fdc-a6ca-fe1a39f3bba3

--- request headers ---
Accept: application/json
X-Fault-Key: 545fdbee-5631-49dc-8674-ceaa0a21306e
X-Fault: unavailable-once
X-Correlation-Id: qa-5c976910-6892-4fdc-a6ca-fe1a39f3bba3
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c976910-6892-4fdc-a6ca-fe1a39f3bba3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_8c847322-6d4e-4892-bc88-714a23d7b5ff/messages","correlationId":"qa-5c976910-6892-4fdc-a6ca-fe1a39f3bba3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b66057b1-50cf-4a0b-b12f-5a030fed8e79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66057b1-50cf-4a0b-b12f-5a030fed8e79
Content-Type: application/json

--- request body ---
{"handle":"qa-2af84d827659","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b66057b1-50cf-4a0b-b12f-5a030fed8e79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32adfdd9-de3b-4012-bb4c-3bf55df082fa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc443202-0f4d-4614-84e5-7bafe7dd1c73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc443202-0f4d-4614-84e5-7bafe7dd1c73
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc443202-0f4d-4614-84e5-7bafe7dd1c73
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
correlation: qa-54dacd3b-8ffa-4ef3-b304-07de4d2a5e7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54dacd3b-8ffa-4ef3-b304-07de4d2a5e7d
Content-Type: application/json

--- request body ---
{"handle":"qa-2af84d827659","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54dacd3b-8ffa-4ef3-b304-07de4d2a5e7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54dacd3b-8ffa-4ef3-b304-07de4d2a5e7d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0660ce06-6ede-48ed-8d3f-616d4bd51491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0660ce06-6ede-48ed-8d3f-616d4bd51491
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0660ce06-6ede-48ed-8d3f-616d4bd51491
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
correlation: qa-a1197056-d20a-4649-928d-91fd085e487f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1197056-d20a-4649-928d-91fd085e487f
Content-Type: application/json

--- request body ---
{"handle":"qa-74ca16c09581","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1197056-d20a-4649-928d-91fd085e487f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1197056-d20a-4649-928d-91fd085e487f"}
```
