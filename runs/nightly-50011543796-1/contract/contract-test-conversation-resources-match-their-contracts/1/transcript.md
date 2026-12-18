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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-2381e0d8-0f78-4afa-a0f2-6507c368c853` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-20a8c4e6-7b8d-47b8-b4e8-6ae1bb5269c0` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-7e045d10-e209-4fdf-8dc4-9aa3b202bdb2` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-df722521-0d98-48d5-a79b-0918d6749982` |
| 5 | `GET /v1/conversations` | 200 | 27 | `qa-e7fb749d-eaeb-437b-bdd0-d27aa310f8cf` |
| 6 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-9055a50c-b9f2-495c-89ec-e3caa27811e6` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 45 | `qa-8e035c5f-e833-4f34-b386-a8a1fb58dcb9` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 24 | `qa-21b7d131-3c9c-47b3-a7c5-fc63cdd7364e` |
| 9 | `POST /v1/auth/token` | 200 | 30 | `qa-8a5a4537-2e33-4485-9463-11524ebd758e` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 19 | `qa-a6916045-e4d6-4a7d-9042-786023dacdc8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-c7750c8f-508e-43b8-8795-f357c2051289` |
| 12 | `POST /v1/auth/token` | 401 | 13 | `qa-88175bd0-121c-489a-b011-cc7bf343f9c8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-49add24b-8eba-41e3-9d8f-157a6ff299ad` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-bb228e60-c660-4856-a629-4e34f4146e9b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2381e0d8-0f78-4afa-a0f2-6507c368c853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2381e0d8-0f78-4afa-a0f2-6507c368c853
Content-Type: application/json

--- request body ---
{"handle":"qa-239ab21751fe","displayName":"QA 239ab21751fe","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-2381e0d8-0f78-4afa-a0f2-6507c368c853
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 5
Location: /v1/accounts/qa-239ab21751fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a854767a-9c8c-4e1f-879e-7bdc1fa9db38","handle":"qa-239ab21751fe","displayName":"QA 239ab21751fe","region":"eu","role":"user","createdAt":"2026-12-17T08:36:01.151637889Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-20a8c4e6-7b8d-47b8-b4e8-6ae1bb5269c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20a8c4e6-7b8d-47b8-b4e8-6ae1bb5269c0
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5475603fce","displayName":"QA 6c5475603fce","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-20a8c4e6-7b8d-47b8-b4e8-6ae1bb5269c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 5
Location: /v1/accounts/qa-6c5475603fce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3872bfe5-3f63-403b-b89a-a99c71f22a31","handle":"qa-6c5475603fce","displayName":"QA 6c5475603fce","region":"eu","role":"user","createdAt":"2026-12-17T08:36:01.192625973Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7e045d10-e209-4fdf-8dc4-9aa3b202bdb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e045d10-e209-4fdf-8dc4-9aa3b202bdb2
Content-Type: application/json

--- request body ---
{"handle":"qa-239ab21751fe","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e045d10-e209-4fdf-8dc4-9aa3b202bdb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a854767a-9c8c-4e1f-879e-7bdc1fa9db38"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-df722521-0d98-48d5-a79b-0918d6749982

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df722521-0d98-48d5-a79b-0918d6749982
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6c5475603fce","subject":"Contract check","message":"Hello"}

--- response: 201 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-df722521-0d98-48d5-a79b-0918d6749982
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
Location: /v1/conversations/cnv_beebce00-5af5-49eb-8177-400f363e667a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_beebce00-5af5-49eb-8177-400f363e667a","subject":"Contract check","status":"open","region":"eu","participants":["qa-239ab21751fe","qa-6c5475603fce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:01.257015913Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-e7fb749d-eaeb-437b-bdd0-d27aa310f8cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7fb749d-eaeb-437b-bdd0-d27aa310f8cf
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7fb749d-eaeb-437b-bdd0-d27aa310f8cf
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

{"items":[{"id":"cnv_beebce00-5af5-49eb-8177-400f363e667a","subject":"Contract check","status":"open","region":"eu","participants":["qa-239ab21751fe","qa-6c5475603fce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:01.257015913Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_beebce00-5af5-49eb-8177-400f363e667a
correlation: qa-9055a50c-b9f2-495c-89ec-e3caa27811e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9055a50c-b9f2-495c-89ec-e3caa27811e6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9055a50c-b9f2-495c-89ec-e3caa27811e6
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

{"id":"cnv_beebce00-5af5-49eb-8177-400f363e667a","subject":"Contract check","status":"open","region":"eu","participants":["qa-239ab21751fe","qa-6c5475603fce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:01.257015913Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_beebce00-5af5-49eb-8177-400f363e667a/messages
correlation: qa-8e035c5f-e833-4f34-b386-a8a1fb58dcb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e035c5f-e833-4f34-b386-a8a1fb58dcb9
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 45 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e035c5f-e833-4f34-b386-a8a1fb58dcb9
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

{"id":"msg_3c58439c-e2b6-40ec-9427-58af95bcd34b","conversationId":"cnv_beebce00-5af5-49eb-8177-400f363e667a","sender":"qa-239ab21751fe","body":"Second","createdAt":"2026-12-17T08:36:01.407412585Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_beebce00-5af5-49eb-8177-400f363e667a/messages
correlation: qa-21b7d131-3c9c-47b3-a7c5-fc63cdd7364e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21b7d131-3c9c-47b3-a7c5-fc63cdd7364e
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-21b7d131-3c9c-47b3-a7c5-fc63cdd7364e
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

{"items":[{"id":"msg_b3d22165-88ed-4277-b0a5-57d0b3e748f1","conversationId":"cnv_beebce00-5af5-49eb-8177-400f363e667a","sender":"qa-239ab21751fe","body":"Hello","createdAt":"2026-12-17T08:36:01.257021814Z"},{"id":"msg_3c58439c-e2b6-40ec-9427-58af95bcd34b","conversationId":"cnv_beebce00-5af5-49eb-8177-400f363e667a","sender":"qa-239ab21751fe","body":"Second","createdAt":"2026-12-17T08:36:01.407412585Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8a5a4537-2e33-4485-9463-11524ebd758e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5a4537-2e33-4485-9463-11524ebd758e
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5475603fce","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a5a4537-2e33-4485-9463-11524ebd758e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3872bfe5-3f63-403b-b89a-a99c71f22a31"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_beebce00-5af5-49eb-8177-400f363e667a/read
correlation: qa-a6916045-e4d6-4a7d-9042-786023dacdc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6916045-e4d6-4a7d-9042-786023dacdc8
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6916045-e4d6-4a7d-9042-786023dacdc8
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

{"conversationId":"cnv_beebce00-5af5-49eb-8177-400f363e667a","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7750c8f-508e-43b8-8795-f357c2051289

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7750c8f-508e-43b8-8795-f357c2051289
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7750c8f-508e-43b8-8795-f357c2051289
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
correlation: qa-88175bd0-121c-489a-b011-cc7bf343f9c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88175bd0-121c-489a-b011-cc7bf343f9c8
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5475603fce","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88175bd0-121c-489a-b011-cc7bf343f9c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88175bd0-121c-489a-b011-cc7bf343f9c8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49add24b-8eba-41e3-9d8f-157a6ff299ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49add24b-8eba-41e3-9d8f-157a6ff299ad
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49add24b-8eba-41e3-9d8f-157a6ff299ad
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
correlation: qa-bb228e60-c660-4856-a629-4e34f4146e9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb228e60-c660-4856-a629-4e34f4146e9b
Content-Type: application/json

--- request body ---
{"handle":"qa-239ab21751fe","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb228e60-c660-4856-a629-4e34f4146e9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bb228e60-c660-4856-a629-4e34f4146e9b"}
```
