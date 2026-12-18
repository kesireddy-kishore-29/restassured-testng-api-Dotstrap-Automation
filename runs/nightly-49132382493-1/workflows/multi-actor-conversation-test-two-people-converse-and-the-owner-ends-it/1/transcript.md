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
| 1 | `POST /v1/accounts` | 201 | 412 | `qa-9fe91a28-02ef-4ef7-84a1-6ba9bac99499` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-04d72086-38e6-43da-8a87-3b303bd57cd5` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-58f4b758-ec22-4bbc-8dde-4cb695308f5e` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-57a55b03-ea12-4a70-a346-cc6479cbce28` |
| 5 | `POST /v1/conversations` | 201 | 36 | `qa-f5ebc3bd-797f-4e83-8304-4e115ea2cd25` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-f674989b-0ee1-4625-9b06-1609d6820cb5` |
| 7 | `GET /v1/conversations` | 200 | 15 | `qa-fe07e7b8-6b98-4475-b7f5-738966f6a643` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 21 | `qa-5494aaf3-e042-438e-9231-5020e3666b8a` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 25 | `qa-7b720ee9-bd27-4de0-8083-c29d860d6c21` |
| 10 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-237b0808-9cdb-4e6e-b67c-40b9fa69e339` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-9f7db72e-4393-4eda-992a-d51bd99cf1fb` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-ea8cd282-012f-459d-8790-803a95576d54` |
| 13 | `GET /v1/conversations/{id}` | 200 | 24 | `qa-ebf01348-3c99-4efa-8d82-6921a94b2da7` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-4bf629cb-140b-4f2b-9a54-0d2b61646e03` |
| 15 | `GET /v1/credits/balance` | 200 | 11 | `qa-7ddda327-3906-4d8f-81c5-ed8d9c7f962b` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-170ad009-6891-4d05-a9bd-9da196252025` |
| 17 | `POST /v1/auth/token` | 200 | 10 | `qa-bda7886e-c455-42b9-b3ca-62d8bfdf1868` |
| 18 | `GET /v1/conversations/{id}` | 403 | 5 | `qa-18cc8610-76c7-462e-8c8b-89e85a910b07` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 6 | `qa-3aa6974f-9081-4c66-b859-0d6aacdaac92` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 5 | `qa-70240d54-b9b9-4219-8f0b-4ece47302165` |
| 21 | `GET /v1/conversations` | 200 | 4 | `qa-f2a278e8-dfd4-4375-a64e-b07c78dcc5fb` |
| 22 | `GET /v1/credits/balance` | 200 | 3 | `qa-e3a40f69-1b5d-4c1d-8202-f24e9ab826c8` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-fa497b26-c4d7-4b9a-8fde-8dcaedfb97a3` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-d39a8429-af13-4613-8fbd-b829793d06c7` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-a76fd7cc-b8fd-4f29-9cc7-33bf894eff2d` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-ab37fea5-79dd-458a-b96e-3a2c51b0d896` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-1e5cc060-b850-43eb-a431-5344c6ff44b5` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5976b230-9518-4af9-bbe6-9aae5605c633` |
| 29 | `POST /v1/auth/token` | 401 | 4 | `qa-b250d9e5-0517-4dd4-8c77-a408c8f427a9` |
| 30 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-595f882e-8404-4180-a9ba-34ba31967342` |
| 31 | `POST /v1/auth/token` | 401 | 3 | `qa-247cfa02-0f4f-4557-ace2-85df73649ca3` |
| 32 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-6e236f41-8def-4287-839e-9f9a86b3d67b` |
| 33 | `POST /v1/auth/token` | 401 | 3 | `qa-e16df47e-040d-4633-ba5f-654cc34ef3b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9fe91a28-02ef-4ef7-84a1-6ba9bac99499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fe91a28-02ef-4ef7-84a1-6ba9bac99499
Content-Type: application/json

--- request body ---
{"handle":"qa-4119c3044fb7","displayName":"QA 4119c3044fb7","password":"****","region":"eu"}

--- response: 201 in 412 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fe91a28-02ef-4ef7-84a1-6ba9bac99499
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-4119c3044fb7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f6289d2-af0b-43e6-8c68-f8d385f8d1b7","handle":"qa-4119c3044fb7","displayName":"QA 4119c3044fb7","region":"eu","role":"user","createdAt":"2026-12-13T16:11:29.964145845Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-04d72086-38e6-43da-8a87-3b303bd57cd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04d72086-38e6-43da-8a87-3b303bd57cd5
Content-Type: application/json

--- request body ---
{"handle":"qa-37434adeefc0","displayName":"QA 37434adeefc0","password":"****","region":"us"}

--- response: 201 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-04d72086-38e6-43da-8a87-3b303bd57cd5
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
Location: /v1/accounts/qa-37434adeefc0
X-Served-Region: us
Content-Length: 181

{"id":"acc_09b3ac8c-c189-45db-90fa-83068fc06d27","handle":"qa-37434adeefc0","displayName":"QA 37434adeefc0","region":"us","role":"user","createdAt":"2026-12-13T16:11:30.319564293Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-58f4b758-ec22-4bbc-8dde-4cb695308f5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58f4b758-ec22-4bbc-8dde-4cb695308f5e
Content-Type: application/json

--- request body ---
{"handle":"qa-5a22606f50b2","displayName":"QA 5a22606f50b2","password":"****","region":"in"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-58f4b758-ec22-4bbc-8dde-4cb695308f5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-5a22606f50b2
X-Served-Region: in
Content-Length: 181

{"id":"acc_9fed64fb-f6d0-40b1-b3e1-507396a9a4c2","handle":"qa-5a22606f50b2","displayName":"QA 5a22606f50b2","region":"in","role":"user","createdAt":"2026-12-13T16:11:30.380860500Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-57a55b03-ea12-4a70-a346-cc6479cbce28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57a55b03-ea12-4a70-a346-cc6479cbce28
Content-Type: application/json

--- request body ---
{"handle":"qa-4119c3044fb7","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-57a55b03-ea12-4a70-a346-cc6479cbce28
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f6289d2-af0b-43e6-8c68-f8d385f8d1b7"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f5ebc3bd-797f-4e83-8304-4e115ea2cd25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5ebc3bd-797f-4e83-8304-4e115ea2cd25
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-37434adeefc0","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5ebc3bd-797f-4e83-8304-4e115ea2cd25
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
Location: /v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861
X-Data-Region: us
Content-Length: 238

{"id":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4119c3044fb7","qa-37434adeefc0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:30.458580598Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f674989b-0ee1-4625-9b06-1609d6820cb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f674989b-0ee1-4625-9b06-1609d6820cb5
Content-Type: application/json

--- request body ---
{"handle":"qa-37434adeefc0","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-f674989b-0ee1-4625-9b06-1609d6820cb5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_09b3ac8c-c189-45db-90fa-83068fc06d27"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-fe07e7b8-6b98-4475-b7f5-738966f6a643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe07e7b8-6b98-4475-b7f5-738966f6a643
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe07e7b8-6b98-4475-b7f5-738966f6a643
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

{"items":[{"id":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4119c3044fb7","qa-37434adeefc0"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-13T16:11:30.458580598Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-5494aaf3-e042-438e-9231-5020e3666b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5494aaf3-e042-438e-9231-5020e3666b8a
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-5494aaf3-e042-438e-9231-5020e3666b8a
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

{"items":[{"id":"msg_11877058-a9e4-4843-8e04-bca0a283aec6","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-4119c3044fb7","body":"Hi Ben, got a minute?","createdAt":"2026-12-13T16:11:30.465998086Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/read
correlation: qa-7b720ee9-bd27-4de0-8083-c29d860d6c21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b720ee9-bd27-4de0-8083-c29d860d6c21
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b720ee9-bd27-4de0-8083-c29d860d6c21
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

{"conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861
correlation: qa-237b0808-9cdb-4e6e-b67c-40b9fa69e339

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237b0808-9cdb-4e6e-b67c-40b9fa69e339
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-237b0808-9cdb-4e6e-b67c-40b9fa69e339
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

{"id":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4119c3044fb7","qa-37434adeefc0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:30.458580598Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-9f7db72e-4393-4eda-992a-d51bd99cf1fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f7db72e-4393-4eda-992a-d51bd99cf1fb
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f7db72e-4393-4eda-992a-d51bd99cf1fb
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

{"id":"msg_8f9b829f-dc8d-4b8e-899b-4c1cb12266e7","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-37434adeefc0","body":"Sure, now works","createdAt":"2026-12-13T16:11:30.958410049Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-ea8cd282-012f-459d-8790-803a95576d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea8cd282-012f-459d-8790-803a95576d54
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea8cd282-012f-459d-8790-803a95576d54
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

{"id":"msg_db1bc404-4457-423c-bf2b-43c1021ae1e9","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-37434adeefc0","body":"Calling you","createdAt":"2026-12-13T16:11:30.992285410Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861
correlation: qa-ebf01348-3c99-4efa-8d82-6921a94b2da7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebf01348-3c99-4efa-8d82-6921a94b2da7
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebf01348-3c99-4efa-8d82-6921a94b2da7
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

{"id":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4119c3044fb7","qa-37434adeefc0"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-13T16:11:30.458580598Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-4bf629cb-140b-4f2b-9a54-0d2b61646e03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf629cb-140b-4f2b-9a54-0d2b61646e03
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bf629cb-140b-4f2b-9a54-0d2b61646e03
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

{"items":[{"id":"msg_11877058-a9e4-4843-8e04-bca0a283aec6","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-4119c3044fb7","body":"Hi Ben, got a minute?","createdAt":"2026-12-13T16:11:30.465998086Z"},{"id":"msg_8f9b829f-dc8d-4b8e-899b-4c1cb12266e7","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-37434adeefc0","body":"Sure, now works","createdAt":"2026-12-13T16:11:30.958410049Z"},{"id":"msg_db1bc404-4457-423c-bf2b-43c1021ae1e9","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-37434adeefc0","body":"Calling you","createdAt":"2026-12-13T16:11:30.992285410Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-7ddda327-3906-4d8f-81c5-ed8d9c7f962b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ddda327-3906-4d8f-81c5-ed8d9c7f962b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ddda327-3906-4d8f-81c5-ed8d9c7f962b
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

{"balance":4,"currency":"credits","accountId":"acc_7f6289d2-af0b-43e6-8c68-f8d385f8d1b7"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-170ad009-6891-4d05-a9bd-9da196252025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-170ad009-6891-4d05-a9bd-9da196252025
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-170ad009-6891-4d05-a9bd-9da196252025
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

{"balance":3,"currency":"credits","accountId":"acc_09b3ac8c-c189-45db-90fa-83068fc06d27"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-bda7886e-c455-42b9-b3ca-62d8bfdf1868

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bda7886e-c455-42b9-b3ca-62d8bfdf1868
Content-Type: application/json

--- request body ---
{"handle":"qa-5a22606f50b2","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-bda7886e-c455-42b9-b3ca-62d8bfdf1868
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9fed64fb-f6d0-40b1-b3e1-507396a9a4c2"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861
correlation: qa-18cc8610-76c7-462e-8c8b-89e85a910b07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18cc8610-76c7-462e-8c8b-89e85a910b07
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18cc8610-76c7-462e-8c8b-89e85a910b07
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","correlationId":"qa-18cc8610-76c7-462e-8c8b-89e85a910b07"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-3aa6974f-9081-4c66-b859-0d6aacdaac92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aa6974f-9081-4c66-b859-0d6aacdaac92
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3aa6974f-9081-4c66-b859-0d6aacdaac92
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages","correlationId":"qa-3aa6974f-9081-4c66-b859-0d6aacdaac92"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-70240d54-b9b9-4219-8f0b-4ece47302165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70240d54-b9b9-4219-8f0b-4ece47302165
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70240d54-b9b9-4219-8f0b-4ece47302165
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages","correlationId":"qa-70240d54-b9b9-4219-8f0b-4ece47302165"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-f2a278e8-dfd4-4375-a64e-b07c78dcc5fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2a278e8-dfd4-4375-a64e-b07c78dcc5fb
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2a278e8-dfd4-4375-a64e-b07c78dcc5fb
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
correlation: qa-e3a40f69-1b5d-4c1d-8202-f24e9ab826c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3a40f69-1b5d-4c1d-8202-f24e9ab826c8
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3a40f69-1b5d-4c1d-8202-f24e9ab826c8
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

{"balance":5,"currency":"credits","accountId":"acc_9fed64fb-f6d0-40b1-b3e1-507396a9a4c2"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/close
correlation: qa-fa497b26-c4d7-4b9a-8fde-8dcaedfb97a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa497b26-c4d7-4b9a-8fde-8dcaedfb97a3
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa497b26-c4d7-4b9a-8fde-8dcaedfb97a3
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

{"id":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-4119c3044fb7","qa-37434adeefc0"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-13T16:11:30.458580598Z","closedAt":"2026-12-13T16:11:31.450495304Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/close
correlation: qa-d39a8429-af13-4613-8fbd-b829793d06c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d39a8429-af13-4613-8fbd-b829793d06c7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d39a8429-af13-4613-8fbd-b829793d06c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-4119c3044fb7","qa-37434adeefc0"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-13T16:11:30.458580598Z","closedAt":"2026-12-13T16:11:31.450495304Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-a76fd7cc-b8fd-4f29-9cc7-33bf894eff2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a76fd7cc-b8fd-4f29-9cc7-33bf894eff2d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-a76fd7cc-b8fd-4f29-9cc7-33bf894eff2d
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

{"items":[{"id":"msg_11877058-a9e4-4843-8e04-bca0a283aec6","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-4119c3044fb7","body":"Hi Ben, got a minute?","createdAt":"2026-12-13T16:11:30.465998086Z"},{"id":"msg_8f9b829f-dc8d-4b8e-899b-4c1cb12266e7","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-37434adeefc0","body":"Sure, now works","createdAt":"2026-12-13T16:11:30.958410049Z"},{"id":"msg_db1bc404-4457-423c-bf2b-43c1021ae1e9","conversationId":"cnv_f6fa760c-748f-47ba-9e21-78e2f747b861","sender":"qa-37434adeefc0","body":"Calling you","createdAt":"2026-12-13T16:11:30.992285410Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages
correlation: qa-ab37fea5-79dd-458a-b96e-3a2c51b0d896

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab37fea5-79dd-458a-b96e-3a2c51b0d896
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab37fea5-79dd-458a-b96e-3a2c51b0d896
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_f6fa760c-748f-47ba-9e21-78e2f747b861/messages","correlationId":"qa-ab37fea5-79dd-458a-b96e-3a2c51b0d896"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-1e5cc060-b850-43eb-a431-5344c6ff44b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e5cc060-b850-43eb-a431-5344c6ff44b5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e5cc060-b850-43eb-a431-5344c6ff44b5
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

{"balance":3,"currency":"credits","accountId":"acc_09b3ac8c-c189-45db-90fa-83068fc06d27"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5976b230-9518-4af9-bbe6-9aae5605c633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5976b230-9518-4af9-bbe6-9aae5605c633
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5976b230-9518-4af9-bbe6-9aae5605c633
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
correlation: qa-b250d9e5-0517-4dd4-8c77-a408c8f427a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b250d9e5-0517-4dd4-8c77-a408c8f427a9
Content-Type: application/json

--- request body ---
{"handle":"qa-5a22606f50b2","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b250d9e5-0517-4dd4-8c77-a408c8f427a9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b250d9e5-0517-4dd4-8c77-a408c8f427a9"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-595f882e-8404-4180-a9ba-34ba31967342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-595f882e-8404-4180-a9ba-34ba31967342
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-595f882e-8404-4180-a9ba-34ba31967342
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
correlation: qa-247cfa02-0f4f-4557-ace2-85df73649ca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-247cfa02-0f4f-4557-ace2-85df73649ca3
Content-Type: application/json

--- request body ---
{"handle":"qa-37434adeefc0","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-247cfa02-0f4f-4557-ace2-85df73649ca3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-247cfa02-0f4f-4557-ace2-85df73649ca3"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e236f41-8def-4287-839e-9f9a86b3d67b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e236f41-8def-4287-839e-9f9a86b3d67b
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e236f41-8def-4287-839e-9f9a86b3d67b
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
correlation: qa-e16df47e-040d-4633-ba5f-654cc34ef3b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e16df47e-040d-4633-ba5f-654cc34ef3b5
Content-Type: application/json

--- request body ---
{"handle":"qa-4119c3044fb7","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e16df47e-040d-4633-ba5f-654cc34ef3b5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e16df47e-040d-4633-ba5f-654cc34ef3b5"}
```
