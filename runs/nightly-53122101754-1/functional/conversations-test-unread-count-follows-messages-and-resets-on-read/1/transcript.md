# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-be3d9cb0-57b0-4290-a4bd-31ddb3fa6141` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-686d0892-88e0-4207-89c8-844e5d1a415c` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-9dc0abf2-4e15-4926-a4ea-111abd75d4ce` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-80609764-02ed-42bb-9b2b-988ca92d7b52` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-04385a9b-a3b8-4b9d-870a-b19af1ad0f8e` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-ba2337da-83e7-4716-b81c-9f3b91574596` |
| 7 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-b5eae37a-7ba7-425e-a3b4-0c190a719525` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 10 | `qa-761014df-0957-4243-8392-a8a044311410` |
| 9 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-246f695d-13bc-4540-991c-f7c31d8cd2ce` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ce97d1cf-a714-4e38-91ea-94f65398e2fe` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-6ac96948-d6b9-49cf-b40f-9c13f9265ebe` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-27772060-3186-4278-af88-163381defd54` |
| 13 | `POST /v1/auth/token` | 401 | 8 | `qa-80c8f773-57f0-4d22-bc1d-c75268538f34` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-be3d9cb0-57b0-4290-a4bd-31ddb3fa6141

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be3d9cb0-57b0-4290-a4bd-31ddb3fa6141
Content-Type: application/json

--- request body ---
{"handle":"qa-109110eacee7","displayName":"QA 109110eacee7","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-be3d9cb0-57b0-4290-a4bd-31ddb3fa6141
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-109110eacee7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_213a3265-9f85-4eaa-a9c7-e7728becdc98","handle":"qa-109110eacee7","displayName":"QA 109110eacee7","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.963223396Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-686d0892-88e0-4207-89c8-844e5d1a415c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-686d0892-88e0-4207-89c8-844e5d1a415c
Content-Type: application/json

--- request body ---
{"handle":"qa-a27c9e3fe40c","displayName":"QA a27c9e3fe40c","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-686d0892-88e0-4207-89c8-844e5d1a415c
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
Location: /v1/accounts/qa-a27c9e3fe40c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0492028d-b6b7-41f3-afcd-06bd2b6f80d3","handle":"qa-a27c9e3fe40c","displayName":"QA a27c9e3fe40c","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.990489936Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9dc0abf2-4e15-4926-a4ea-111abd75d4ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dc0abf2-4e15-4926-a4ea-111abd75d4ce
Content-Type: application/json

--- request body ---
{"handle":"qa-109110eacee7","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dc0abf2-4e15-4926-a4ea-111abd75d4ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_213a3265-9f85-4eaa-a9c7-e7728becdc98"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-80609764-02ed-42bb-9b2b-988ca92d7b52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80609764-02ed-42bb-9b2b-988ca92d7b52
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a27c9e3fe40c","subject":"Updates","message":"First"}

--- response: 201 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-80609764-02ed-42bb-9b2b-988ca92d7b52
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
Location: /v1/conversations/cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16","subject":"Updates","status":"open","region":"eu","participants":["qa-109110eacee7","qa-a27c9e3fe40c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:14.046581692Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16/messages
correlation: qa-04385a9b-a3b8-4b9d-870a-b19af1ad0f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04385a9b-a3b8-4b9d-870a-b19af1ad0f8e
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-04385a9b-a3b8-4b9d-870a-b19af1ad0f8e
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
Content-Length: 197

{"id":"msg_c67a05b4-6635-4ad2-8517-d8e9c81cdc36","conversationId":"cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16","sender":"qa-109110eacee7","body":"Second","createdAt":"2027-01-01T09:55:14.072441379Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ba2337da-83e7-4716-b81c-9f3b91574596

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba2337da-83e7-4716-b81c-9f3b91574596
Content-Type: application/json

--- request body ---
{"handle":"qa-a27c9e3fe40c","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba2337da-83e7-4716-b81c-9f3b91574596
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0492028d-b6b7-41f3-afcd-06bd2b6f80d3"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16
correlation: qa-b5eae37a-7ba7-425e-a3b4-0c190a719525

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5eae37a-7ba7-425e-a3b4-0c190a719525
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5eae37a-7ba7-425e-a3b4-0c190a719525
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16","subject":"Updates","status":"open","region":"eu","participants":["qa-109110eacee7","qa-a27c9e3fe40c"],"messageCount":2,"unreadCount":2,"createdAt":"2027-01-01T09:55:14.046581692Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16/read
correlation: qa-761014df-0957-4243-8392-a8a044311410

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-761014df-0957-4243-8392-a8a044311410
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-761014df-0957-4243-8392-a8a044311410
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
Content-Length: 77

{"conversationId":"cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16
correlation: qa-246f695d-13bc-4540-991c-f7c31d8cd2ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-246f695d-13bc-4540-991c-f7c31d8cd2ce
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-246f695d-13bc-4540-991c-f7c31d8cd2ce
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
Content-Length: 230

{"id":"cnv_b1bea25f-401e-4306-ad8c-dc9e62540f16","subject":"Updates","status":"open","region":"eu","participants":["qa-109110eacee7","qa-a27c9e3fe40c"],"messageCount":2,"unreadCount":0,"createdAt":"2027-01-01T09:55:14.046581692Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce97d1cf-a714-4e38-91ea-94f65398e2fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce97d1cf-a714-4e38-91ea-94f65398e2fe
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce97d1cf-a714-4e38-91ea-94f65398e2fe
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-6ac96948-d6b9-49cf-b40f-9c13f9265ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ac96948-d6b9-49cf-b40f-9c13f9265ebe
Content-Type: application/json

--- request body ---
{"handle":"qa-a27c9e3fe40c","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ac96948-d6b9-49cf-b40f-9c13f9265ebe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ac96948-d6b9-49cf-b40f-9c13f9265ebe"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27772060-3186-4278-af88-163381defd54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27772060-3186-4278-af88-163381defd54
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27772060-3186-4278-af88-163381defd54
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-80c8f773-57f0-4d22-bc1d-c75268538f34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80c8f773-57f0-4d22-bc1d-c75268538f34
Content-Type: application/json

--- request body ---
{"handle":"qa-109110eacee7","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80c8f773-57f0-4d22-bc1d-c75268538f34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80c8f773-57f0-4d22-bc1d-c75268538f34"}
```
