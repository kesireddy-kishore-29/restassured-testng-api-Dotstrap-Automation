# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-01da8afe-9485-45fb-85fd-6a02d7376520` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-53777849-f8f7-4902-8dc2-b2395628cf50` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-1414fef4-c41b-4ce0-8558-37ad1c356902` |
| 4 | `POST /v1/auth/token` | 200 | 13 | `qa-765e882c-1da6-42cb-9a6e-da000c0236b9` |
| 5 | `POST /v1/conversations` | 201 | 6 | `qa-d38ef73d-cbad-4b66-aafa-aad2ac179005` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-c744bf8f-519b-4ce2-9561-ab5b3e0821d2` |
| 7 | `GET /v1/conversations` | 200 | 18 | `qa-f03a4899-0331-4bcd-a586-af8f73378269` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 33 | `qa-f93e32d4-8af2-4536-b686-1e6b896e4c60` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 18 | `qa-78e3aa4f-7c0a-4448-b202-7938b20f1532` |
| 10 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-cc420547-b44e-4834-bb24-7399c61bd647` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-413e4967-c34d-4171-9b16-af4fccb4a12d` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-99d0d6f2-963c-448a-9c49-23fd3c785e2d` |
| 13 | `GET /v1/conversations/{id}` | 200 | 5 | `qa-5595ed98-38e8-4120-a84f-82b0c1ff5b55` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-1c5cf9a7-f46d-4992-9e98-1e4bd7f9beb2` |
| 15 | `GET /v1/credits/balance` | 200 | 5 | `qa-452fb357-bff8-4daa-ab55-0142c19e043b` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-efcf663b-78d3-4b1b-b086-c1f0f529de75` |
| 17 | `POST /v1/auth/token` | 200 | 15 | `qa-d8954a91-3ff6-46bb-b2bc-6d9933c05a44` |
| 18 | `GET /v1/conversations/{id}` | 403 | 5 | `qa-bcf33298-630a-4918-85df-3c0a4db71ac5` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 13 | `qa-ad3a7951-ced6-4d55-9445-764ab9ebe89e` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-a6faad2f-db56-4c7e-a5e6-bce36fa8a362` |
| 21 | `GET /v1/conversations` | 200 | 7 | `qa-db984a0b-d67a-40a4-a969-d9ec89c06f31` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-5a18a195-1bda-418e-9656-60baa0c47934` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-ffef0f39-3a57-4207-8451-8b0fb96ff48b` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 10 | `qa-8c1cad19-4dce-4e44-ba9d-6825900947ff` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-51548ce3-a16a-48a7-a006-10ce6f71d9ed` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-455a9d85-0569-430a-9c8b-040aa42b8849` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-878224cb-dd00-4f26-a1ec-87a4506d71bc` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e54afba0-17e3-4c6d-8768-c40c4bbcea25` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-000d1493-dc4d-4a3a-9fe8-869dcb234953` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6d25b032-0cde-44ff-aff1-374e549edae2` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-5bdc7134-7c73-4946-a6ad-f0fbc647b842` |
| 32 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-97a2ef99-b03c-4748-a282-23a4bf4541f8` |
| 33 | `POST /v1/auth/token` | 401 | 4 | `qa-35fa7596-cdec-434a-88a4-6ed9f49fbc92` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-01da8afe-9485-45fb-85fd-6a02d7376520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01da8afe-9485-45fb-85fd-6a02d7376520
Content-Type: application/json

--- request body ---
{"handle":"qa-f7652de87449","displayName":"QA f7652de87449","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-01da8afe-9485-45fb-85fd-6a02d7376520
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-f7652de87449
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f2319c1-c042-4b2f-9a30-fb5ea9454c90","handle":"qa-f7652de87449","displayName":"QA f7652de87449","region":"eu","role":"user","createdAt":"2026-12-10T16:58:17.648625021Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53777849-f8f7-4902-8dc2-b2395628cf50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53777849-f8f7-4902-8dc2-b2395628cf50
Content-Type: application/json

--- request body ---
{"handle":"qa-a034ef90c476","displayName":"QA a034ef90c476","password":"****","region":"us"}

--- response: 201 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-53777849-f8f7-4902-8dc2-b2395628cf50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-a034ef90c476
X-Served-Region: us
Content-Length: 181

{"id":"acc_275957db-e467-4d64-b051-fb7474038ed8","handle":"qa-a034ef90c476","displayName":"QA a034ef90c476","region":"us","role":"user","createdAt":"2026-12-10T16:58:17.686546354Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-1414fef4-c41b-4ce0-8558-37ad1c356902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1414fef4-c41b-4ce0-8558-37ad1c356902
Content-Type: application/json

--- request body ---
{"handle":"qa-c8dcdd5b4fdb","displayName":"QA c8dcdd5b4fdb","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1414fef4-c41b-4ce0-8558-37ad1c356902
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-c8dcdd5b4fdb
X-Served-Region: in
Content-Length: 181

{"id":"acc_22e8b970-d324-4e42-8c5c-a254d1c18e84","handle":"qa-c8dcdd5b4fdb","displayName":"QA c8dcdd5b4fdb","region":"in","role":"user","createdAt":"2026-12-10T16:58:17.715502044Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-765e882c-1da6-42cb-9a6e-da000c0236b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-765e882c-1da6-42cb-9a6e-da000c0236b9
Content-Type: application/json

--- request body ---
{"handle":"qa-f7652de87449","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-765e882c-1da6-42cb-9a6e-da000c0236b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f2319c1-c042-4b2f-9a30-fb5ea9454c90"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d38ef73d-cbad-4b66-aafa-aad2ac179005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d38ef73d-cbad-4b66-aafa-aad2ac179005
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a034ef90c476","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d38ef73d-cbad-4b66-aafa-aad2ac179005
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
Location: /v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d
X-Data-Region: us
Content-Length: 238

{"id":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","subject":"Project kickoff","status":"open","region":"us","participants":["qa-f7652de87449","qa-a034ef90c476"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:17.756332881Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c744bf8f-519b-4ce2-9561-ab5b3e0821d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c744bf8f-519b-4ce2-9561-ab5b3e0821d2
Content-Type: application/json

--- request body ---
{"handle":"qa-a034ef90c476","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c744bf8f-519b-4ce2-9561-ab5b3e0821d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_275957db-e467-4d64-b051-fb7474038ed8"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-f03a4899-0331-4bcd-a586-af8f73378269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f03a4899-0331-4bcd-a586-af8f73378269
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f03a4899-0331-4bcd-a586-af8f73378269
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
X-Served-Region: us
Content-Length: 260

{"items":[{"id":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","subject":"Project kickoff","status":"open","region":"us","participants":["qa-f7652de87449","qa-a034ef90c476"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-10T16:58:17.756332881Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-f93e32d4-8af2-4536-b686-1e6b896e4c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93e32d4-8af2-4536-b686-1e6b896e4c60
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f93e32d4-8af2-4536-b686-1e6b896e4c60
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
X-Served-Region: us
Content-Length: 234

{"items":[{"id":"msg_af549388-4590-40e8-9998-6a49fb89ab1f","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-f7652de87449","body":"Hi Ben, got a minute?","createdAt":"2026-12-10T16:58:17.756365141Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/read
correlation: qa-78e3aa4f-7c0a-4448-b202-7938b20f1532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78e3aa4f-7c0a-4448-b202-7938b20f1532
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-78e3aa4f-7c0a-4448-b202-7938b20f1532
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
X-Served-Region: us
Content-Length: 77

{"conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d
correlation: qa-cc420547-b44e-4834-bb24-7399c61bd647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc420547-b44e-4834-bb24-7399c61bd647
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc420547-b44e-4834-bb24-7399c61bd647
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","subject":"Project kickoff","status":"open","region":"us","participants":["qa-f7652de87449","qa-a034ef90c476"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:17.756332881Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-413e4967-c34d-4171-9b16-af4fccb4a12d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-413e4967-c34d-4171-9b16-af4fccb4a12d
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-413e4967-c34d-4171-9b16-af4fccb4a12d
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
X-Served-Region: us
Content-Length: 206

{"id":"msg_de727172-a5ce-471f-ab7f-8747d76e672c","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-a034ef90c476","body":"Sure, now works","createdAt":"2026-12-10T16:58:17.993196471Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-99d0d6f2-963c-448a-9c49-23fd3c785e2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99d0d6f2-963c-448a-9c49-23fd3c785e2d
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-99d0d6f2-963c-448a-9c49-23fd3c785e2d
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
X-Served-Region: us
Content-Length: 202

{"id":"msg_fd2157de-9826-4e9d-a212-41e0bf1b9973","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-a034ef90c476","body":"Calling you","createdAt":"2026-12-10T16:58:18.022441670Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d
correlation: qa-5595ed98-38e8-4120-a84f-82b0c1ff5b55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5595ed98-38e8-4120-a84f-82b0c1ff5b55
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5595ed98-38e8-4120-a84f-82b0c1ff5b55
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","subject":"Project kickoff","status":"open","region":"us","participants":["qa-f7652de87449","qa-a034ef90c476"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-10T16:58:17.756332881Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-1c5cf9a7-f46d-4992-9e98-1e4bd7f9beb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c5cf9a7-f46d-4992-9e98-1e4bd7f9beb2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c5cf9a7-f46d-4992-9e98-1e4bd7f9beb2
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
Content-Length: 644

{"items":[{"id":"msg_af549388-4590-40e8-9998-6a49fb89ab1f","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-f7652de87449","body":"Hi Ben, got a minute?","createdAt":"2026-12-10T16:58:17.756365141Z"},{"id":"msg_de727172-a5ce-471f-ab7f-8747d76e672c","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-a034ef90c476","body":"Sure, now works","createdAt":"2026-12-10T16:58:17.993196471Z"},{"id":"msg_fd2157de-9826-4e9d-a212-41e0bf1b9973","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-a034ef90c476","body":"Calling you","createdAt":"2026-12-10T16:58:18.022441670Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-452fb357-bff8-4daa-ab55-0142c19e043b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-452fb357-bff8-4daa-ab55-0142c19e043b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-452fb357-bff8-4daa-ab55-0142c19e043b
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_0f2319c1-c042-4b2f-9a30-fb5ea9454c90"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-efcf663b-78d3-4b1b-b086-c1f0f529de75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efcf663b-78d3-4b1b-b086-c1f0f529de75
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-efcf663b-78d3-4b1b-b086-c1f0f529de75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_275957db-e467-4d64-b051-fb7474038ed8"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-d8954a91-3ff6-46bb-b2bc-6d9933c05a44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8954a91-3ff6-46bb-b2bc-6d9933c05a44
Content-Type: application/json

--- request body ---
{"handle":"qa-c8dcdd5b4fdb","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8954a91-3ff6-46bb-b2bc-6d9933c05a44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22e8b970-d324-4e42-8c5c-a254d1c18e84"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d
correlation: qa-bcf33298-630a-4918-85df-3c0a4db71ac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf33298-630a-4918-85df-3c0a4db71ac5
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcf33298-630a-4918-85df-3c0a4db71ac5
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
X-Served-Region: in
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","correlationId":"qa-bcf33298-630a-4918-85df-3c0a4db71ac5"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-ad3a7951-ced6-4d55-9445-764ab9ebe89e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad3a7951-ced6-4d55-9445-764ab9ebe89e
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad3a7951-ced6-4d55-9445-764ab9ebe89e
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages","correlationId":"qa-ad3a7951-ced6-4d55-9445-764ab9ebe89e"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-a6faad2f-db56-4c7e-a5e6-bce36fa8a362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6faad2f-db56-4c7e-a5e6-bce36fa8a362
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6faad2f-db56-4c7e-a5e6-bce36fa8a362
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages","correlationId":"qa-a6faad2f-db56-4c7e-a5e6-bce36fa8a362"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-db984a0b-d67a-40a4-a969-d9ec89c06f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db984a0b-d67a-40a4-a969-d9ec89c06f31
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-db984a0b-d67a-40a4-a969-d9ec89c06f31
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
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-5a18a195-1bda-418e-9656-60baa0c47934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a18a195-1bda-418e-9656-60baa0c47934
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a18a195-1bda-418e-9656-60baa0c47934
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_22e8b970-d324-4e42-8c5c-a254d1c18e84"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/close
correlation: qa-ffef0f39-3a57-4207-8451-8b0fb96ff48b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffef0f39-3a57-4207-8451-8b0fb96ff48b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffef0f39-3a57-4207-8451-8b0fb96ff48b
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
Content-Length: 284

{"id":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-f7652de87449","qa-a034ef90c476"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-10T16:58:17.756332881Z","closedAt":"2026-12-10T16:58:18.614934054Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/close
correlation: qa-8c1cad19-4dce-4e44-ba9d-6825900947ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c1cad19-4dce-4e44-ba9d-6825900947ff
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c1cad19-4dce-4e44-ba9d-6825900947ff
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
Content-Length: 284

{"id":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-f7652de87449","qa-a034ef90c476"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-10T16:58:17.756332881Z","closedAt":"2026-12-10T16:58:18.614934054Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-51548ce3-a16a-48a7-a006-10ce6f71d9ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51548ce3-a16a-48a7-a006-10ce6f71d9ed
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-51548ce3-a16a-48a7-a006-10ce6f71d9ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_af549388-4590-40e8-9998-6a49fb89ab1f","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-f7652de87449","body":"Hi Ben, got a minute?","createdAt":"2026-12-10T16:58:17.756365141Z"},{"id":"msg_de727172-a5ce-471f-ab7f-8747d76e672c","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-a034ef90c476","body":"Sure, now works","createdAt":"2026-12-10T16:58:17.993196471Z"},{"id":"msg_fd2157de-9826-4e9d-a212-41e0bf1b9973","conversationId":"cnv_999954ad-f9d2-4c57-a594-fdff2baab11d","sender":"qa-a034ef90c476","body":"Calling you","createdAt":"2026-12-10T16:58:18.022441670Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages
correlation: qa-455a9d85-0569-430a-9c8b-040aa42b8849

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-455a9d85-0569-430a-9c8b-040aa42b8849
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-455a9d85-0569-430a-9c8b-040aa42b8849
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_999954ad-f9d2-4c57-a594-fdff2baab11d/messages","correlationId":"qa-455a9d85-0569-430a-9c8b-040aa42b8849"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-878224cb-dd00-4f26-a1ec-87a4506d71bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-878224cb-dd00-4f26-a1ec-87a4506d71bc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-878224cb-dd00-4f26-a1ec-87a4506d71bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_275957db-e467-4d64-b051-fb7474038ed8"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e54afba0-17e3-4c6d-8768-c40c4bbcea25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e54afba0-17e3-4c6d-8768-c40c4bbcea25
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e54afba0-17e3-4c6d-8768-c40c4bbcea25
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
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-000d1493-dc4d-4a3a-9fe8-869dcb234953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-000d1493-dc4d-4a3a-9fe8-869dcb234953
Content-Type: application/json

--- request body ---
{"handle":"qa-c8dcdd5b4fdb","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-000d1493-dc4d-4a3a-9fe8-869dcb234953
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-000d1493-dc4d-4a3a-9fe8-869dcb234953"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d25b032-0cde-44ff-aff1-374e549edae2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d25b032-0cde-44ff-aff1-374e549edae2
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d25b032-0cde-44ff-aff1-374e549edae2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-5bdc7134-7c73-4946-a6ad-f0fbc647b842

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bdc7134-7c73-4946-a6ad-f0fbc647b842
Content-Type: application/json

--- request body ---
{"handle":"qa-a034ef90c476","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bdc7134-7c73-4946-a6ad-f0fbc647b842
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bdc7134-7c73-4946-a6ad-f0fbc647b842"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97a2ef99-b03c-4748-a282-23a4bf4541f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97a2ef99-b03c-4748-a282-23a4bf4541f8
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97a2ef99-b03c-4748-a282-23a4bf4541f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-35fa7596-cdec-434a-88a4-6ed9f49fbc92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35fa7596-cdec-434a-88a4-6ed9f49fbc92
Content-Type: application/json

--- request body ---
{"handle":"qa-f7652de87449","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35fa7596-cdec-434a-88a4-6ed9f49fbc92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-35fa7596-cdec-434a-88a4-6ed9f49fbc92"}
```
