# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 363 | `qa-98c35011-4085-441a-bbe6-951d8dc804f6` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-305de648-e750-406b-8823-17421ed95b9b` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-aff5bc51-90a0-474e-bec1-6f6887782f28` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-b4c0574d-5d71-4d02-8a30-f675d6d8169f` |
| 5 | `GET /v1/conversations` | 200 | 26 | `qa-dc02c069-4e91-4da2-8728-ac8ecaf5467b` |
| 6 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-89afa195-1b72-46c0-86e4-0b8b204d6924` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 25 | `qa-a51c5be0-9262-4f18-9431-c5f0473dbf9b` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-813465b9-57ad-4e63-a248-5135d0cf4c57` |
| 9 | `POST /v1/auth/token` | 200 | 14 | `qa-aca2ee59-716c-4517-baaa-550ce0082a7d` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-50265f53-4b8a-420e-8fd1-2b9de7cead44` |
| 11 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-92bb3db4-0ecc-4af1-a262-dc4bc63922fe` |
| 12 | `POST /v1/auth/token` | 401 | 10 | `qa-b8c8986a-79e1-4c1c-9ddc-7066c08c71c2` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-091b2629-8855-4107-9dc0-a9fb4e23c24f` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-5b2302fb-4a10-4bcb-b4b8-ea326bba428d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98c35011-4085-441a-bbe6-951d8dc804f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98c35011-4085-441a-bbe6-951d8dc804f6
Content-Type: application/json

--- request body ---
{"handle":"qa-71b7f7cb2222","displayName":"QA 71b7f7cb2222","password":"****","region":"eu"}

--- response: 201 in 363 ms ---
Date: Sat, 12 Dec 2026 17:00:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-98c35011-4085-441a-bbe6-951d8dc804f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-71b7f7cb2222
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e8bca38f-2acb-48f6-8370-80f2e652ee89","handle":"qa-71b7f7cb2222","displayName":"QA 71b7f7cb2222","region":"eu","role":"user","createdAt":"2026-12-12T17:00:07.687713335Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-305de648-e750-406b-8823-17421ed95b9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-305de648-e750-406b-8823-17421ed95b9b
Content-Type: application/json

--- request body ---
{"handle":"qa-f402f66bb4ee","displayName":"QA f402f66bb4ee","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-305de648-e750-406b-8823-17421ed95b9b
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
Location: /v1/accounts/qa-f402f66bb4ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c40a73f-4df4-47ac-bcfd-a2a40d54bc14","handle":"qa-f402f66bb4ee","displayName":"QA f402f66bb4ee","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.066637327Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-aff5bc51-90a0-474e-bec1-6f6887782f28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aff5bc51-90a0-474e-bec1-6f6887782f28
Content-Type: application/json

--- request body ---
{"handle":"qa-71b7f7cb2222","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-aff5bc51-90a0-474e-bec1-6f6887782f28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e8bca38f-2acb-48f6-8370-80f2e652ee89"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b4c0574d-5d71-4d02-8a30-f675d6d8169f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c0574d-5d71-4d02-8a30-f675d6d8169f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f402f66bb4ee","subject":"Contract check","message":"Hello"}

--- response: 201 in 59 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4c0574d-5d71-4d02-8a30-f675d6d8169f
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
Location: /v1/conversations/cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","subject":"Contract check","status":"open","region":"eu","participants":["qa-71b7f7cb2222","qa-f402f66bb4ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.189214838Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-dc02c069-4e91-4da2-8728-ac8ecaf5467b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc02c069-4e91-4da2-8728-ac8ecaf5467b
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc02c069-4e91-4da2-8728-ac8ecaf5467b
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
Content-Length: 259

{"items":[{"id":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","subject":"Contract check","status":"open","region":"eu","participants":["qa-71b7f7cb2222","qa-f402f66bb4ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.189214838Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf
correlation: qa-89afa195-1b72-46c0-86e4-0b8b204d6924

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89afa195-1b72-46c0-86e4-0b8b204d6924
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-89afa195-1b72-46c0-86e4-0b8b204d6924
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","subject":"Contract check","status":"open","region":"eu","participants":["qa-71b7f7cb2222","qa-f402f66bb4ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.189214838Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf/messages
correlation: qa-a51c5be0-9262-4f18-9431-c5f0473dbf9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a51c5be0-9262-4f18-9431-c5f0473dbf9b
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a51c5be0-9262-4f18-9431-c5f0473dbf9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_335bacbe-52e5-49a2-b6d8-2e1928ac10c1","conversationId":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","sender":"qa-71b7f7cb2222","body":"Second","createdAt":"2026-12-12T17:00:08.344252251Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf/messages
correlation: qa-813465b9-57ad-4e63-a248-5135d0cf4c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-813465b9-57ad-4e63-a248-5135d0cf4c57
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-813465b9-57ad-4e63-a248-5135d0cf4c57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_b5656c2d-58c0-4154-8c8c-82ad73454c51","conversationId":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","sender":"qa-71b7f7cb2222","body":"Hello","createdAt":"2026-12-12T17:00:08.189412192Z"},{"id":"msg_335bacbe-52e5-49a2-b6d8-2e1928ac10c1","conversationId":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","sender":"qa-71b7f7cb2222","body":"Second","createdAt":"2026-12-12T17:00:08.344252251Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-aca2ee59-716c-4517-baaa-550ce0082a7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aca2ee59-716c-4517-baaa-550ce0082a7d
Content-Type: application/json

--- request body ---
{"handle":"qa-f402f66bb4ee","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-aca2ee59-716c-4517-baaa-550ce0082a7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c40a73f-4df4-47ac-bcfd-a2a40d54bc14"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf/read
correlation: qa-50265f53-4b8a-420e-8fd1-2b9de7cead44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50265f53-4b8a-420e-8fd1-2b9de7cead44
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-50265f53-4b8a-420e-8fd1-2b9de7cead44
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
Content-Length: 77

{"conversationId":"cnv_2e6cf7a7-0a5b-4ffd-869d-94e7e21c7edf","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-92bb3db4-0ecc-4af1-a262-dc4bc63922fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92bb3db4-0ecc-4af1-a262-dc4bc63922fe
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-92bb3db4-0ecc-4af1-a262-dc4bc63922fe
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-b8c8986a-79e1-4c1c-9ddc-7066c08c71c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8c8986a-79e1-4c1c-9ddc-7066c08c71c2
Content-Type: application/json

--- request body ---
{"handle":"qa-f402f66bb4ee","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8c8986a-79e1-4c1c-9ddc-7066c08c71c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8c8986a-79e1-4c1c-9ddc-7066c08c71c2"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-091b2629-8855-4107-9dc0-a9fb4e23c24f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-091b2629-8855-4107-9dc0-a9fb4e23c24f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-091b2629-8855-4107-9dc0-a9fb4e23c24f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-5b2302fb-4a10-4bcb-b4b8-ea326bba428d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b2302fb-4a10-4bcb-b4b8-ea326bba428d
Content-Type: application/json

--- request body ---
{"handle":"qa-71b7f7cb2222","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b2302fb-4a10-4bcb-b4b8-ea326bba428d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b2302fb-4a10-4bcb-b4b8-ea326bba428d"}
```
