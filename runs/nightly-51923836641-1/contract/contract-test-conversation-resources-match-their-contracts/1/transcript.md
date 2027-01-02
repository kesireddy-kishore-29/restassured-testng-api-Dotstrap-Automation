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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-fe682008-4d87-42e2-850a-799f989ae834` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-33e831f6-4715-4ab7-a4ea-970e27314e4d` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-53ba227e-cbb3-4c23-bbac-26027b32ff40` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-e023035d-d73e-4d41-8dda-e692f150ab2b` |
| 5 | `GET /v1/conversations` | 200 | 13 | `qa-037b41ab-a217-407f-93e2-82a4cf7a8fc2` |
| 6 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-fe13da4b-5fef-42ad-9f21-7d2dffcee516` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 4 | `qa-e5687e14-65a9-4847-85ff-ea1d2217b0f0` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-7b4640f7-8058-46eb-868a-3b2d2624f784` |
| 9 | `POST /v1/auth/token` | 200 | 8 | `qa-6e84813d-f010-4a1a-915c-c3a05b7070ee` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 20 | `qa-f20a44b4-9421-4b20-981e-67b49e379cfc` |
| 11 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-2756d619-6315-4680-9612-2b76e0cabf81` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-18b43151-2c9f-4ba6-8ee7-6676b31c34ca` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-35cae988-929d-4c8c-ad83-871671bbe5ee` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-c458a0c5-a024-43bd-8c96-84dc8d0a0f1a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe682008-4d87-42e2-850a-799f989ae834

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe682008-4d87-42e2-850a-799f989ae834
Content-Type: application/json

--- request body ---
{"handle":"qa-237adba6ae95","displayName":"QA 237adba6ae95","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe682008-4d87-42e2-850a-799f989ae834
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Location: /v1/accounts/qa-237adba6ae95
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69864700-abf5-4a1d-bf5f-d48315074628","handle":"qa-237adba6ae95","displayName":"QA 237adba6ae95","region":"eu","role":"user","createdAt":"2026-12-26T08:47:57.059911880Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-33e831f6-4715-4ab7-a4ea-970e27314e4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33e831f6-4715-4ab7-a4ea-970e27314e4d
Content-Type: application/json

--- request body ---
{"handle":"qa-d58244f465ad","displayName":"QA d58244f465ad","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-33e831f6-4715-4ab7-a4ea-970e27314e4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Location: /v1/accounts/qa-d58244f465ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_781d41a0-c88a-43c8-a482-5994182303bd","handle":"qa-d58244f465ad","displayName":"QA d58244f465ad","region":"eu","role":"user","createdAt":"2026-12-26T08:47:57.077867133Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-53ba227e-cbb3-4c23-bbac-26027b32ff40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53ba227e-cbb3-4c23-bbac-26027b32ff40
Content-Type: application/json

--- request body ---
{"handle":"qa-237adba6ae95","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-53ba227e-cbb3-4c23-bbac-26027b32ff40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69864700-abf5-4a1d-bf5f-d48315074628"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e023035d-d73e-4d41-8dda-e692f150ab2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e023035d-d73e-4d41-8dda-e692f150ab2b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d58244f465ad","subject":"Contract check","message":"Hello"}

--- response: 201 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-e023035d-d73e-4d41-8dda-e692f150ab2b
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
Location: /v1/conversations/cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","subject":"Contract check","status":"open","region":"eu","participants":["qa-237adba6ae95","qa-d58244f465ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:57.118244783Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-037b41ab-a217-407f-93e2-82a4cf7a8fc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037b41ab-a217-407f-93e2-82a4cf7a8fc2
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-037b41ab-a217-407f-93e2-82a4cf7a8fc2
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

{"items":[{"id":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","subject":"Contract check","status":"open","region":"eu","participants":["qa-237adba6ae95","qa-d58244f465ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:57.118244783Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854
correlation: qa-fe13da4b-5fef-42ad-9f21-7d2dffcee516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe13da4b-5fef-42ad-9f21-7d2dffcee516
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe13da4b-5fef-42ad-9f21-7d2dffcee516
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

{"id":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","subject":"Contract check","status":"open","region":"eu","participants":["qa-237adba6ae95","qa-d58244f465ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:57.118244783Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854/messages
correlation: qa-e5687e14-65a9-4847-85ff-ea1d2217b0f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5687e14-65a9-4847-85ff-ea1d2217b0f0
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5687e14-65a9-4847-85ff-ea1d2217b0f0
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

{"id":"msg_e4e2c650-d2eb-4a77-9cda-20e555db76f4","conversationId":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","sender":"qa-237adba6ae95","body":"Second","createdAt":"2026-12-26T08:47:57.164475397Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854/messages
correlation: qa-7b4640f7-8058-46eb-868a-3b2d2624f784

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b4640f7-8058-46eb-868a-3b2d2624f784
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b4640f7-8058-46eb-868a-3b2d2624f784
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

{"items":[{"id":"msg_d92faabb-9cd5-4be2-891b-5985d00ed49b","conversationId":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","sender":"qa-237adba6ae95","body":"Hello","createdAt":"2026-12-26T08:47:57.118250833Z"},{"id":"msg_e4e2c650-d2eb-4a77-9cda-20e555db76f4","conversationId":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","sender":"qa-237adba6ae95","body":"Second","createdAt":"2026-12-26T08:47:57.164475397Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-6e84813d-f010-4a1a-915c-c3a05b7070ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e84813d-f010-4a1a-915c-c3a05b7070ee
Content-Type: application/json

--- request body ---
{"handle":"qa-d58244f465ad","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e84813d-f010-4a1a-915c-c3a05b7070ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_781d41a0-c88a-43c8-a482-5994182303bd"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854/read
correlation: qa-f20a44b4-9421-4b20-981e-67b49e379cfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f20a44b4-9421-4b20-981e-67b49e379cfc
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-f20a44b4-9421-4b20-981e-67b49e379cfc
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

{"conversationId":"cnv_36ead850-b6c7-40ae-9bf5-aedefe55d854","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2756d619-6315-4680-9612-2b76e0cabf81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2756d619-6315-4680-9612-2b76e0cabf81
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2756d619-6315-4680-9612-2b76e0cabf81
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
correlation: qa-18b43151-2c9f-4ba6-8ee7-6676b31c34ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18b43151-2c9f-4ba6-8ee7-6676b31c34ca
Content-Type: application/json

--- request body ---
{"handle":"qa-d58244f465ad","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18b43151-2c9f-4ba6-8ee7-6676b31c34ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18b43151-2c9f-4ba6-8ee7-6676b31c34ca"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35cae988-929d-4c8c-ad83-871671bbe5ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35cae988-929d-4c8c-ad83-871671bbe5ee
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35cae988-929d-4c8c-ad83-871671bbe5ee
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
correlation: qa-c458a0c5-a024-43bd-8c96-84dc8d0a0f1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c458a0c5-a024-43bd-8c96-84dc8d0a0f1a
Content-Type: application/json

--- request body ---
{"handle":"qa-237adba6ae95","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c458a0c5-a024-43bd-8c96-84dc8d0a0f1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c458a0c5-a024-43bd-8c96-84dc8d0a0f1a"}
```
