# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-4a6b165f-6806-472d-b5a4-927699a95637` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-6cfe1e2f-df7d-4c3d-a57e-28c61c8037ed` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-bad6fae7-d5b2-4769-bd90-db49ca831e8d` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-73b3e468-afa6-4202-a8ca-c3c2578d125f` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 18 | `qa-821e1e12-70d8-4983-ab07-51b65fb32e46` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-0b199c66-79af-403b-a405-b48680538c54` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-90452bb7-5aa5-44e8-80a1-3bd31c906df4` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-5e26027c-22d8-40f8-a1ba-f46b8781e7f6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-21631dba-26b1-4e53-a35c-ee0889b4790c` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-69cac4c2-422a-4fa8-84a3-13635ebe9777` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4a6b165f-6806-472d-b5a4-927699a95637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a6b165f-6806-472d-b5a4-927699a95637
Content-Type: application/json

--- request body ---
{"handle":"qa-0b20ae304dae","displayName":"QA 0b20ae304dae","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a6b165f-6806-472d-b5a4-927699a95637
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 6
Location: /v1/accounts/qa-0b20ae304dae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1999f9f6-61d2-4137-a9aa-81058b6f395e","handle":"qa-0b20ae304dae","displayName":"QA 0b20ae304dae","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.977081911Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6cfe1e2f-df7d-4c3d-a57e-28c61c8037ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cfe1e2f-df7d-4c3d-a57e-28c61c8037ed
Content-Type: application/json

--- request body ---
{"handle":"qa-504fd976fd28","displayName":"QA 504fd976fd28","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cfe1e2f-df7d-4c3d-a57e-28c61c8037ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 6
Location: /v1/accounts/qa-504fd976fd28
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55b8427d-068e-4a2e-b1b6-3dd1c504da89","handle":"qa-504fd976fd28","displayName":"QA 504fd976fd28","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.024389416Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bad6fae7-d5b2-4769-bd90-db49ca831e8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bad6fae7-d5b2-4769-bd90-db49ca831e8d
Content-Type: application/json

--- request body ---
{"handle":"qa-0b20ae304dae","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bad6fae7-d5b2-4769-bd90-db49ca831e8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1999f9f6-61d2-4137-a9aa-81058b6f395e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-73b3e468-afa6-4202-a8ca-c3c2578d125f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73b3e468-afa6-4202-a8ca-c3c2578d125f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-504fd976fd28","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-73b3e468-afa6-4202-a8ca-c3c2578d125f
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
Location: /v1/conversations/cnv_0d8747fc-68c4-4d8f-9dc1-ad5c5a208648
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0d8747fc-68c4-4d8f-9dc1-ad5c5a208648","subject":"Error contract","status":"open","region":"eu","participants":["qa-0b20ae304dae","qa-504fd976fd28"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.136549166Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0d8747fc-68c4-4d8f-9dc1-ad5c5a208648/messages
correlation: qa-821e1e12-70d8-4983-ab07-51b65fb32e46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-821e1e12-70d8-4983-ab07-51b65fb32e46
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-821e1e12-70d8-4983-ab07-51b65fb32e46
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_0d8747fc-68c4-4d8f-9dc1-ad5c5a208648/messages","correlationId":"qa-821e1e12-70d8-4983-ab07-51b65fb32e46","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0b199c66-79af-403b-a405-b48680538c54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b199c66-79af-403b-a405-b48680538c54
Content-Type: application/json

--- request body ---
{"handle":"qa-504fd976fd28","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b199c66-79af-403b-a405-b48680538c54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55b8427d-068e-4a2e-b1b6-3dd1c504da89"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90452bb7-5aa5-44e8-80a1-3bd31c906df4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90452bb7-5aa5-44e8-80a1-3bd31c906df4
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90452bb7-5aa5-44e8-80a1-3bd31c906df4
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
correlation: qa-5e26027c-22d8-40f8-a1ba-f46b8781e7f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e26027c-22d8-40f8-a1ba-f46b8781e7f6
Content-Type: application/json

--- request body ---
{"handle":"qa-504fd976fd28","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e26027c-22d8-40f8-a1ba-f46b8781e7f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e26027c-22d8-40f8-a1ba-f46b8781e7f6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21631dba-26b1-4e53-a35c-ee0889b4790c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21631dba-26b1-4e53-a35c-ee0889b4790c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21631dba-26b1-4e53-a35c-ee0889b4790c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-69cac4c2-422a-4fa8-84a3-13635ebe9777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69cac4c2-422a-4fa8-84a3-13635ebe9777
Content-Type: application/json

--- request body ---
{"handle":"qa-0b20ae304dae","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69cac4c2-422a-4fa8-84a3-13635ebe9777
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69cac4c2-422a-4fa8-84a3-13635ebe9777"}
```
