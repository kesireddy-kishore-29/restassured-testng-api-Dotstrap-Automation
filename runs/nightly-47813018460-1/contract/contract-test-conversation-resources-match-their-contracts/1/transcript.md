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
| 1 | `POST /v1/accounts` | 201 | 514 | `qa-6662e9e5-90ea-459a-ba88-4dc776d49e34` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-79d8ea25-5e6a-4bd0-83e3-ed56f5e67a1d` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-9a0b9a4b-5aa0-491b-bd1b-4bf8a6ba08df` |
| 4 | `POST /v1/conversations` | 201 | 100 | `qa-fefe7574-9492-4f8e-9d23-ab5f0b081ea8` |
| 5 | `GET /v1/conversations` | 200 | 31 | `qa-fbc7626e-e20d-42a8-9d87-febedeacceb9` |
| 6 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-511f6901-beaa-4585-a1f3-4709a2bf3c0d` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-0fb65986-bee4-46e6-906b-da9b6452e00f` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-50d6a7f4-0f09-400c-99dc-bbbf794541f1` |
| 9 | `POST /v1/auth/token` | 200 | 26 | `qa-354c0f79-8d35-4c5a-91c1-145bdee1f9cb` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 16 | `qa-5e966dbb-e149-4f3c-ba77-db8ec8024c06` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-6cffe691-5512-4766-b8f0-686a00954aef` |
| 12 | `POST /v1/auth/token` | 401 | 7 | `qa-2e0c8909-643f-4061-8c11-564c7ff08f36` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-bc9b8446-4d5e-41fd-90b3-8f96b17b7a02` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-c0ceccf1-a4b1-441a-b602-ad02a63c854e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6662e9e5-90ea-459a-ba88-4dc776d49e34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6662e9e5-90ea-459a-ba88-4dc776d49e34
Content-Type: application/json

--- request body ---
{"handle":"qa-8745469db13d","displayName":"QA 8745469db13d","password":"****","region":"eu"}

--- response: 201 in 514 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6662e9e5-90ea-459a-ba88-4dc776d49e34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-8745469db13d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54128820-991d-41e2-8506-ed2f7e6961ad","handle":"qa-8745469db13d","displayName":"QA 8745469db13d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:48.123747959Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-79d8ea25-5e6a-4bd0-83e3-ed56f5e67a1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d8ea25-5e6a-4bd0-83e3-ed56f5e67a1d
Content-Type: application/json

--- request body ---
{"handle":"qa-5b5ec8ad92ad","displayName":"QA 5b5ec8ad92ad","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-79d8ea25-5e6a-4bd0-83e3-ed56f5e67a1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-5b5ec8ad92ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f8940cba-50ab-4652-9914-5b1dfcc1bcf9","handle":"qa-5b5ec8ad92ad","displayName":"QA 5b5ec8ad92ad","region":"eu","role":"user","createdAt":"2026-12-07T11:44:48.568001495Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9a0b9a4b-5aa0-491b-bd1b-4bf8a6ba08df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a0b9a4b-5aa0-491b-bd1b-4bf8a6ba08df
Content-Type: application/json

--- request body ---
{"handle":"qa-8745469db13d","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a0b9a4b-5aa0-491b-bd1b-4bf8a6ba08df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54128820-991d-41e2-8506-ed2f7e6961ad"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fefe7574-9492-4f8e-9d23-ab5f0b081ea8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fefe7574-9492-4f8e-9d23-ab5f0b081ea8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5b5ec8ad92ad","subject":"Contract check","message":"Hello"}

--- response: 201 in 100 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-fefe7574-9492-4f8e-9d23-ab5f0b081ea8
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
Location: /v1/conversations/cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","subject":"Contract check","status":"open","region":"eu","participants":["qa-8745469db13d","qa-5b5ec8ad92ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:48.769489707Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-fbc7626e-e20d-42a8-9d87-febedeacceb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbc7626e-e20d-42a8-9d87-febedeacceb9
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbc7626e-e20d-42a8-9d87-febedeacceb9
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

{"items":[{"id":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","subject":"Contract check","status":"open","region":"eu","participants":["qa-8745469db13d","qa-5b5ec8ad92ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:48.769489707Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3
correlation: qa-511f6901-beaa-4585-a1f3-4709a2bf3c0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-511f6901-beaa-4585-a1f3-4709a2bf3c0d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-511f6901-beaa-4585-a1f3-4709a2bf3c0d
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

{"id":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","subject":"Contract check","status":"open","region":"eu","participants":["qa-8745469db13d","qa-5b5ec8ad92ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:48.769489707Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3/messages
correlation: qa-0fb65986-bee4-46e6-906b-da9b6452e00f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fb65986-bee4-46e6-906b-da9b6452e00f
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fb65986-bee4-46e6-906b-da9b6452e00f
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

{"id":"msg_678034df-1f34-4922-9168-2878bce67b37","conversationId":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","sender":"qa-8745469db13d","body":"Second","createdAt":"2026-12-07T11:44:48.974938052Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3/messages
correlation: qa-50d6a7f4-0f09-400c-99dc-bbbf794541f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50d6a7f4-0f09-400c-99dc-bbbf794541f1
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-50d6a7f4-0f09-400c-99dc-bbbf794541f1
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

{"items":[{"id":"msg_11d21612-a206-4b18-9295-89ec643e1aee","conversationId":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","sender":"qa-8745469db13d","body":"Hello","createdAt":"2026-12-07T11:44:48.769762579Z"},{"id":"msg_678034df-1f34-4922-9168-2878bce67b37","conversationId":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","sender":"qa-8745469db13d","body":"Second","createdAt":"2026-12-07T11:44:48.974938052Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-354c0f79-8d35-4c5a-91c1-145bdee1f9cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-354c0f79-8d35-4c5a-91c1-145bdee1f9cb
Content-Type: application/json

--- request body ---
{"handle":"qa-5b5ec8ad92ad","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-354c0f79-8d35-4c5a-91c1-145bdee1f9cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8940cba-50ab-4652-9914-5b1dfcc1bcf9"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3/read
correlation: qa-5e966dbb-e149-4f3c-ba77-db8ec8024c06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e966dbb-e149-4f3c-ba77-db8ec8024c06
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e966dbb-e149-4f3c-ba77-db8ec8024c06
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

{"conversationId":"cnv_c3ac8395-d4da-4c63-8237-98be929fd9c3","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6cffe691-5512-4766-b8f0-686a00954aef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cffe691-5512-4766-b8f0-686a00954aef
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6cffe691-5512-4766-b8f0-686a00954aef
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
correlation: qa-2e0c8909-643f-4061-8c11-564c7ff08f36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0c8909-643f-4061-8c11-564c7ff08f36
Content-Type: application/json

--- request body ---
{"handle":"qa-5b5ec8ad92ad","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e0c8909-643f-4061-8c11-564c7ff08f36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e0c8909-643f-4061-8c11-564c7ff08f36"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc9b8446-4d5e-41fd-90b3-8f96b17b7a02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc9b8446-4d5e-41fd-90b3-8f96b17b7a02
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc9b8446-4d5e-41fd-90b3-8f96b17b7a02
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
correlation: qa-c0ceccf1-a4b1-441a-b602-ad02a63c854e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0ceccf1-a4b1-441a-b602-ad02a63c854e
Content-Type: application/json

--- request body ---
{"handle":"qa-8745469db13d","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0ceccf1-a4b1-441a-b602-ad02a63c854e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0ceccf1-a4b1-441a-b602-ad02a63c854e"}
```
