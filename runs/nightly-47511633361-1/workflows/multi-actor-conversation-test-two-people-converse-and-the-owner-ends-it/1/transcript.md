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
| 1 | `POST /v1/accounts` | 201 | 384 | `qa-62163437-8cae-44ac-bda0-0ab2c4e4289f` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-b867ca6b-138e-4484-ad8f-790401368835` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-11ef6d7c-1079-4c24-ac60-b404d2f65725` |
| 4 | `POST /v1/auth/token` | 200 | 20 | `qa-470c1d23-1b10-4a64-8f3e-efabb84b03c5` |
| 5 | `POST /v1/conversations` | 201 | 39 | `qa-1de2fbfb-1056-4f07-9a12-44d624a0965a` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-17e4bfa2-766a-46fb-8b55-1edf1f5bce36` |
| 7 | `GET /v1/conversations` | 200 | 23 | `qa-78484aa1-9311-4579-b059-1795278f0ff0` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 26 | `qa-a7782399-bdb9-40b6-ac3f-2c4fa8c0749d` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 32 | `qa-cd3f7edc-ec37-403a-975f-e43fcd0bb0d5` |
| 10 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-85a933e9-9a6f-4312-8314-b0ba57f78bf0` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-14a8c5c5-b793-40ad-9d00-27f68fa96c81` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-c76e8715-06cb-4356-a1ef-f2dd1a1f8ded` |
| 13 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-a26b46eb-801d-4b9c-a7a0-8d54a276b881` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-599c7770-080f-43bb-823c-8833254b9422` |
| 15 | `GET /v1/credits/balance` | 200 | 17 | `qa-32e6d32d-b524-4f3b-9fa0-213ee15c9194` |
| 16 | `GET /v1/credits/balance` | 200 | 10 | `qa-b67d47d6-2005-4118-ba1c-e11e06fb32fb` |
| 17 | `POST /v1/auth/token` | 200 | 17 | `qa-ab3f708c-1a6e-4c8f-818e-d1f5a556d63c` |
| 18 | `GET /v1/conversations/{id}` | 403 | 4 | `qa-cd010822-32ce-40dd-9335-3bfc512b528f` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 8 | `qa-2603f543-aaa2-4ad6-a21c-b7cd6d4f8625` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-b4698eed-86e7-4fe2-a8a6-6dffc2ef2fe6` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-01969bc4-33b9-43a6-acfd-d5946bec906f` |
| 22 | `GET /v1/credits/balance` | 200 | 3 | `qa-202eea4f-e92a-4d1e-9206-e328c6765bd0` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-7e8a8b7b-802d-4754-93de-c26f7c5a555c` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-8f202bdf-a15c-47e5-a8aa-d0524df21100` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 4 | `qa-7fe4b4c9-6e96-4aea-aa9b-0cc21ee46a34` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-4af3335a-31b7-40a5-84d0-ad581fc18b2e` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-d84d7730-544a-473a-9ca0-dd717a04e6b6` |
| 28 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-472bcaef-a71d-4c94-9522-a27026df7ca9` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-21f9a814-3b10-48dc-83cc-08fef6cc7024` |
| 30 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-740deeeb-e4fd-4451-8683-d41452a2a5f3` |
| 31 | `POST /v1/auth/token` | 401 | 3 | `qa-4401c7df-67d0-4b14-9b98-cdccf2867a3c` |
| 32 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-e8e30df4-1b0a-44a4-95b9-85ad526eb359` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-e691bab2-8f99-42b2-bac9-d5fe02061d08` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-62163437-8cae-44ac-bda0-0ab2c4e4289f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62163437-8cae-44ac-bda0-0ab2c4e4289f
Content-Type: application/json

--- request body ---
{"handle":"qa-95c16848530f","displayName":"QA 95c16848530f","password":"****","region":"eu"}

--- response: 201 in 384 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-62163437-8cae-44ac-bda0-0ab2c4e4289f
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
Location: /v1/accounts/qa-95c16848530f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0a08682-9ca1-4f5c-a170-37e3be2d4376","handle":"qa-95c16848530f","displayName":"QA 95c16848530f","region":"eu","role":"user","createdAt":"2026-12-05T10:53:37.329695666Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b867ca6b-138e-4484-ad8f-790401368835

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b867ca6b-138e-4484-ad8f-790401368835
Content-Type: application/json

--- request body ---
{"handle":"qa-c5a025b7b122","displayName":"QA c5a025b7b122","password":"****","region":"us"}

--- response: 201 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b867ca6b-138e-4484-ad8f-790401368835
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
Location: /v1/accounts/qa-c5a025b7b122
X-Served-Region: us
Content-Length: 181

{"id":"acc_5fd35d54-79e7-481e-acbd-c3deda7e95fc","handle":"qa-c5a025b7b122","displayName":"QA c5a025b7b122","region":"us","role":"user","createdAt":"2026-12-05T10:53:37.634715711Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-11ef6d7c-1079-4c24-ac60-b404d2f65725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11ef6d7c-1079-4c24-ac60-b404d2f65725
Content-Type: application/json

--- request body ---
{"handle":"qa-fdf2330897d5","displayName":"QA fdf2330897d5","password":"****","region":"in"}

--- response: 201 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-11ef6d7c-1079-4c24-ac60-b404d2f65725
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-fdf2330897d5
X-Served-Region: in
Content-Length: 181

{"id":"acc_c1d233d1-07f5-415c-98eb-b8db1a028cc6","handle":"qa-fdf2330897d5","displayName":"QA fdf2330897d5","region":"in","role":"user","createdAt":"2026-12-05T10:53:37.679869736Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-470c1d23-1b10-4a64-8f3e-efabb84b03c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-470c1d23-1b10-4a64-8f3e-efabb84b03c5
Content-Type: application/json

--- request body ---
{"handle":"qa-95c16848530f","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-470c1d23-1b10-4a64-8f3e-efabb84b03c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0a08682-9ca1-4f5c-a170-37e3be2d4376"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1de2fbfb-1056-4f07-9a12-44d624a0965a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1de2fbfb-1056-4f07-9a12-44d624a0965a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c5a025b7b122","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-1de2fbfb-1056-4f07-9a12-44d624a0965a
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
Location: /v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f
X-Data-Region: us
Content-Length: 238

{"id":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","subject":"Project kickoff","status":"open","region":"us","participants":["qa-95c16848530f","qa-c5a025b7b122"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:37.764200806Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-17e4bfa2-766a-46fb-8b55-1edf1f5bce36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17e4bfa2-766a-46fb-8b55-1edf1f5bce36
Content-Type: application/json

--- request body ---
{"handle":"qa-c5a025b7b122","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-17e4bfa2-766a-46fb-8b55-1edf1f5bce36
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fd35d54-79e7-481e-acbd-c3deda7e95fc"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-78484aa1-9311-4579-b059-1795278f0ff0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78484aa1-9311-4579-b059-1795278f0ff0
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-78484aa1-9311-4579-b059-1795278f0ff0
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

{"items":[{"id":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","subject":"Project kickoff","status":"open","region":"us","participants":["qa-95c16848530f","qa-c5a025b7b122"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-05T10:53:37.764200806Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-a7782399-bdb9-40b6-ac3f-2c4fa8c0749d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7782399-bdb9-40b6-ac3f-2c4fa8c0749d
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7782399-bdb9-40b6-ac3f-2c4fa8c0749d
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

{"items":[{"id":"msg_d717504f-049a-4462-91d9-cd5b2ca59b7c","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-95c16848530f","body":"Hi Ben, got a minute?","createdAt":"2026-12-05T10:53:37.764429691Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/read
correlation: qa-cd3f7edc-ec37-403a-975f-e43fcd0bb0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3f7edc-ec37-403a-975f-e43fcd0bb0d5
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd3f7edc-ec37-403a-975f-e43fcd0bb0d5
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

{"conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f
correlation: qa-85a933e9-9a6f-4312-8314-b0ba57f78bf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85a933e9-9a6f-4312-8314-b0ba57f78bf0
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-85a933e9-9a6f-4312-8314-b0ba57f78bf0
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

{"id":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","subject":"Project kickoff","status":"open","region":"us","participants":["qa-95c16848530f","qa-c5a025b7b122"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:37.764200806Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-14a8c5c5-b793-40ad-9d00-27f68fa96c81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a8c5c5-b793-40ad-9d00-27f68fa96c81
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-14a8c5c5-b793-40ad-9d00-27f68fa96c81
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

{"id":"msg_2691e207-f59f-4ca5-9a2e-4e9498ed7e7e","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-c5a025b7b122","body":"Sure, now works","createdAt":"2026-12-05T10:53:38.288427304Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-c76e8715-06cb-4356-a1ef-f2dd1a1f8ded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76e8715-06cb-4356-a1ef-f2dd1a1f8ded
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c76e8715-06cb-4356-a1ef-f2dd1a1f8ded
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

{"id":"msg_b4df52c3-2eaf-4921-abca-8738c832dd6c","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-c5a025b7b122","body":"Calling you","createdAt":"2026-12-05T10:53:38.330982975Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f
correlation: qa-a26b46eb-801d-4b9c-a7a0-8d54a276b881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a26b46eb-801d-4b9c-a7a0-8d54a276b881
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-a26b46eb-801d-4b9c-a7a0-8d54a276b881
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

{"id":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","subject":"Project kickoff","status":"open","region":"us","participants":["qa-95c16848530f","qa-c5a025b7b122"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-05T10:53:37.764200806Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-599c7770-080f-43bb-823c-8833254b9422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-599c7770-080f-43bb-823c-8833254b9422
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-599c7770-080f-43bb-823c-8833254b9422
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

{"items":[{"id":"msg_d717504f-049a-4462-91d9-cd5b2ca59b7c","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-95c16848530f","body":"Hi Ben, got a minute?","createdAt":"2026-12-05T10:53:37.764429691Z"},{"id":"msg_2691e207-f59f-4ca5-9a2e-4e9498ed7e7e","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-c5a025b7b122","body":"Sure, now works","createdAt":"2026-12-05T10:53:38.288427304Z"},{"id":"msg_b4df52c3-2eaf-4921-abca-8738c832dd6c","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-c5a025b7b122","body":"Calling you","createdAt":"2026-12-05T10:53:38.330982975Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-32e6d32d-b524-4f3b-9fa0-213ee15c9194

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32e6d32d-b524-4f3b-9fa0-213ee15c9194
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-32e6d32d-b524-4f3b-9fa0-213ee15c9194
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

{"balance":4,"currency":"credits","accountId":"acc_a0a08682-9ca1-4f5c-a170-37e3be2d4376"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-b67d47d6-2005-4118-ba1c-e11e06fb32fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67d47d6-2005-4118-ba1c-e11e06fb32fb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b67d47d6-2005-4118-ba1c-e11e06fb32fb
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

{"balance":3,"currency":"credits","accountId":"acc_5fd35d54-79e7-481e-acbd-c3deda7e95fc"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-ab3f708c-1a6e-4c8f-818e-d1f5a556d63c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab3f708c-1a6e-4c8f-818e-d1f5a556d63c
Content-Type: application/json

--- request body ---
{"handle":"qa-fdf2330897d5","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab3f708c-1a6e-4c8f-818e-d1f5a556d63c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1d233d1-07f5-415c-98eb-b8db1a028cc6"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f
correlation: qa-cd010822-32ce-40dd-9335-3bfc512b528f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd010822-32ce-40dd-9335-3bfc512b528f
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd010822-32ce-40dd-9335-3bfc512b528f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","correlationId":"qa-cd010822-32ce-40dd-9335-3bfc512b528f"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-2603f543-aaa2-4ad6-a21c-b7cd6d4f8625

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2603f543-aaa2-4ad6-a21c-b7cd6d4f8625
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2603f543-aaa2-4ad6-a21c-b7cd6d4f8625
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages","correlationId":"qa-2603f543-aaa2-4ad6-a21c-b7cd6d4f8625"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-b4698eed-86e7-4fe2-a8a6-6dffc2ef2fe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4698eed-86e7-4fe2-a8a6-6dffc2ef2fe6
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4698eed-86e7-4fe2-a8a6-6dffc2ef2fe6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages","correlationId":"qa-b4698eed-86e7-4fe2-a8a6-6dffc2ef2fe6"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-01969bc4-33b9-43a6-acfd-d5946bec906f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01969bc4-33b9-43a6-acfd-d5946bec906f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-01969bc4-33b9-43a6-acfd-d5946bec906f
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
correlation: qa-202eea4f-e92a-4d1e-9206-e328c6765bd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-202eea4f-e92a-4d1e-9206-e328c6765bd0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-202eea4f-e92a-4d1e-9206-e328c6765bd0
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

{"balance":5,"currency":"credits","accountId":"acc_c1d233d1-07f5-415c-98eb-b8db1a028cc6"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/close
correlation: qa-7e8a8b7b-802d-4754-93de-c26f7c5a555c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e8a8b7b-802d-4754-93de-c26f7c5a555c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e8a8b7b-802d-4754-93de-c26f7c5a555c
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

{"id":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-95c16848530f","qa-c5a025b7b122"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-05T10:53:37.764200806Z","closedAt":"2026-12-05T10:53:38.725819712Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/close
correlation: qa-8f202bdf-a15c-47e5-a8aa-d0524df21100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f202bdf-a15c-47e5-a8aa-d0524df21100
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f202bdf-a15c-47e5-a8aa-d0524df21100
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

{"id":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-95c16848530f","qa-c5a025b7b122"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-05T10:53:37.764200806Z","closedAt":"2026-12-05T10:53:38.725819712Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-7fe4b4c9-6e96-4aea-aa9b-0cc21ee46a34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fe4b4c9-6e96-4aea-aa9b-0cc21ee46a34
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fe4b4c9-6e96-4aea-aa9b-0cc21ee46a34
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

{"items":[{"id":"msg_d717504f-049a-4462-91d9-cd5b2ca59b7c","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-95c16848530f","body":"Hi Ben, got a minute?","createdAt":"2026-12-05T10:53:37.764429691Z"},{"id":"msg_2691e207-f59f-4ca5-9a2e-4e9498ed7e7e","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-c5a025b7b122","body":"Sure, now works","createdAt":"2026-12-05T10:53:38.288427304Z"},{"id":"msg_b4df52c3-2eaf-4921-abca-8738c832dd6c","conversationId":"cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f","sender":"qa-c5a025b7b122","body":"Calling you","createdAt":"2026-12-05T10:53:38.330982975Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages
correlation: qa-4af3335a-31b7-40a5-84d0-ad581fc18b2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4af3335a-31b7-40a5-84d0-ad581fc18b2e
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4af3335a-31b7-40a5-84d0-ad581fc18b2e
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_2c6ecc87-b3c9-44f7-9cd4-f5d18d53b89f/messages","correlationId":"qa-4af3335a-31b7-40a5-84d0-ad581fc18b2e"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-d84d7730-544a-473a-9ca0-dd717a04e6b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d84d7730-544a-473a-9ca0-dd717a04e6b6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-d84d7730-544a-473a-9ca0-dd717a04e6b6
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

{"balance":3,"currency":"credits","accountId":"acc_5fd35d54-79e7-481e-acbd-c3deda7e95fc"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-472bcaef-a71d-4c94-9522-a27026df7ca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-472bcaef-a71d-4c94-9522-a27026df7ca9
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-472bcaef-a71d-4c94-9522-a27026df7ca9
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
correlation: qa-21f9a814-3b10-48dc-83cc-08fef6cc7024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21f9a814-3b10-48dc-83cc-08fef6cc7024
Content-Type: application/json

--- request body ---
{"handle":"qa-fdf2330897d5","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21f9a814-3b10-48dc-83cc-08fef6cc7024
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21f9a814-3b10-48dc-83cc-08fef6cc7024"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-740deeeb-e4fd-4451-8683-d41452a2a5f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-740deeeb-e4fd-4451-8683-d41452a2a5f3
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-740deeeb-e4fd-4451-8683-d41452a2a5f3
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
correlation: qa-4401c7df-67d0-4b14-9b98-cdccf2867a3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4401c7df-67d0-4b14-9b98-cdccf2867a3c
Content-Type: application/json

--- request body ---
{"handle":"qa-c5a025b7b122","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4401c7df-67d0-4b14-9b98-cdccf2867a3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4401c7df-67d0-4b14-9b98-cdccf2867a3c"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8e30df4-1b0a-44a4-95b9-85ad526eb359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e30df4-1b0a-44a4-95b9-85ad526eb359
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8e30df4-1b0a-44a4-95b9-85ad526eb359
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-e691bab2-8f99-42b2-bac9-d5fe02061d08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e691bab2-8f99-42b2-bac9-d5fe02061d08
Content-Type: application/json

--- request body ---
{"handle":"qa-95c16848530f","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e691bab2-8f99-42b2-bac9-d5fe02061d08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e691bab2-8f99-42b2-bac9-d5fe02061d08"}
```
