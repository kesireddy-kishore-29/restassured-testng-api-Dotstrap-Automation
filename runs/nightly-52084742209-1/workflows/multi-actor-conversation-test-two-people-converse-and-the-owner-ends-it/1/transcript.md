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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-c2007e68-e56a-4dde-9d31-bf6a6770bc8b` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-05167cc5-fae4-4750-aa35-f9564564e45c` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-2473a67b-4f24-486e-b518-39b03a9437e1` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-ee1a1242-1e21-4c9e-9da1-11d4af35a1e6` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-b90fa849-dd31-46b8-84ea-4dbd818f8c35` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-c5fe04c2-def5-42ed-877c-d8fd8bf3cf9b` |
| 7 | `GET /v1/conversations` | 200 | 12 | `qa-d18afacd-1eb9-4adc-9dde-fbb3dd29ffef` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-4ad9d2e7-921d-421a-9ad1-ddda3f628854` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-b4ac94dc-d79d-4329-a049-d1b79eee1093` |
| 10 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-2b0324c1-29a3-41b5-9aad-936e9de8af56` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-b4fd25ad-cafb-4185-9824-5fd5bb815de3` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-6afc6389-ad31-4100-9596-592d1407357f` |
| 13 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-b5f3a6a0-a3c8-4643-8795-e9fb686129cd` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-05fdc063-3283-432f-9e12-7cb62f2eec11` |
| 15 | `GET /v1/credits/balance` | 200 | 6 | `qa-d358ded7-979e-4a91-9972-ace55b552504` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-7590b97d-eb86-4265-ba80-962bf8aaf16a` |
| 17 | `POST /v1/auth/token` | 200 | 15 | `qa-8b2685f7-bfd2-4731-8f6e-ab40d19f97e6` |
| 18 | `GET /v1/conversations/{id}` | 403 | 10 | `qa-49879336-f6b1-4037-ac46-cbc37876c15d` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-8dae2186-59e9-405d-b879-2d98f32bf7cc` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-d8f4c56b-0668-463c-8fe0-3fd4ef48c832` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-cdd4a9bf-09cc-4523-8aab-653854d4ad15` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-f31c2957-5ca6-4b69-ba80-20eebbd660e3` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-3979c748-27ac-42d8-9cc5-43b3d64eb513` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-909f4e9b-79e2-4a87-b52d-b462450c4860` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 4 | `qa-9483ed5f-72d5-48f9-9d86-dd8d21214197` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 4 | `qa-008405e6-0697-4834-a484-be3bd30fe807` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-08bd6fe0-3a4c-4571-82ef-63062dfd3e98` |
| 28 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f32f36b8-d3f7-4247-839a-190b7c292475` |
| 29 | `POST /v1/auth/token` | 401 | 4 | `qa-14f422dc-1164-496d-91fa-b07c18ad7dfb` |
| 30 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-0ab3cf93-08ee-414e-bcb8-fe966d473c83` |
| 31 | `POST /v1/auth/token` | 401 | 3 | `qa-429b9140-2025-4e51-98fc-e12b9969da67` |
| 32 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-4ad4e30c-e2a8-4c38-ba01-6970c75f7201` |
| 33 | `POST /v1/auth/token` | 401 | 9 | `qa-81f85434-8a3b-4812-934f-015825934faa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c2007e68-e56a-4dde-9d31-bf6a6770bc8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2007e68-e56a-4dde-9d31-bf6a6770bc8b
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2743a8ed0e","displayName":"QA ca2743a8ed0e","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2007e68-e56a-4dde-9d31-bf6a6770bc8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-ca2743a8ed0e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a06b3d8-7bc8-46d8-b3b6-f3ce23292505","handle":"qa-ca2743a8ed0e","displayName":"QA ca2743a8ed0e","region":"eu","role":"user","createdAt":"2026-12-27T08:59:07.099401261Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-05167cc5-fae4-4750-aa35-f9564564e45c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05167cc5-fae4-4750-aa35-f9564564e45c
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6adde600a1","displayName":"QA ec6adde600a1","password":"****","region":"us"}

--- response: 201 in 28 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-05167cc5-fae4-4750-aa35-f9564564e45c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-ec6adde600a1
X-Served-Region: us
Content-Length: 181

{"id":"acc_3826d94f-2efd-4f27-b279-01f123293c2a","handle":"qa-ec6adde600a1","displayName":"QA ec6adde600a1","region":"us","role":"user","createdAt":"2026-12-27T08:59:07.128577524Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-2473a67b-4f24-486e-b518-39b03a9437e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2473a67b-4f24-486e-b518-39b03a9437e1
Content-Type: application/json

--- request body ---
{"handle":"qa-5f9f11710327","displayName":"QA 5f9f11710327","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2473a67b-4f24-486e-b518-39b03a9437e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-5f9f11710327
X-Served-Region: in
Content-Length: 181

{"id":"acc_d66cc6bc-ce2f-4500-855f-bf9cf2fd870b","handle":"qa-5f9f11710327","displayName":"QA 5f9f11710327","region":"in","role":"user","createdAt":"2026-12-27T08:59:07.159646966Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ee1a1242-1e21-4c9e-9da1-11d4af35a1e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee1a1242-1e21-4c9e-9da1-11d4af35a1e6
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2743a8ed0e","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee1a1242-1e21-4c9e-9da1-11d4af35a1e6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a06b3d8-7bc8-46d8-b3b6-f3ce23292505"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b90fa849-dd31-46b8-84ea-4dbd818f8c35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b90fa849-dd31-46b8-84ea-4dbd818f8c35
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ec6adde600a1","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-b90fa849-dd31-46b8-84ea-4dbd818f8c35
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
Location: /v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb
X-Data-Region: us
Content-Length: 238

{"id":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ca2743a8ed0e","qa-ec6adde600a1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:07.221785708Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c5fe04c2-def5-42ed-877c-d8fd8bf3cf9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5fe04c2-def5-42ed-877c-d8fd8bf3cf9b
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6adde600a1","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5fe04c2-def5-42ed-877c-d8fd8bf3cf9b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3826d94f-2efd-4f27-b279-01f123293c2a"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-d18afacd-1eb9-4adc-9dde-fbb3dd29ffef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d18afacd-1eb9-4adc-9dde-fbb3dd29ffef
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-d18afacd-1eb9-4adc-9dde-fbb3dd29ffef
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

{"items":[{"id":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ca2743a8ed0e","qa-ec6adde600a1"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-27T08:59:07.221785708Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-4ad9d2e7-921d-421a-9ad1-ddda3f628854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad9d2e7-921d-421a-9ad1-ddda3f628854
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ad9d2e7-921d-421a-9ad1-ddda3f628854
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

{"items":[{"id":"msg_29abe417-57da-4bd5-8570-ca7f247d63e2","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ca2743a8ed0e","body":"Hi Ben, got a minute?","createdAt":"2026-12-27T08:59:07.221805136Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/read
correlation: qa-b4ac94dc-d79d-4329-a049-d1b79eee1093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ac94dc-d79d-4329-a049-d1b79eee1093
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4ac94dc-d79d-4329-a049-d1b79eee1093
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

{"conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb
correlation: qa-2b0324c1-29a3-41b5-9aad-936e9de8af56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b0324c1-29a3-41b5-9aad-936e9de8af56
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b0324c1-29a3-41b5-9aad-936e9de8af56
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

{"id":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ca2743a8ed0e","qa-ec6adde600a1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:07.221785708Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-b4fd25ad-cafb-4185-9824-5fd5bb815de3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4fd25ad-cafb-4185-9824-5fd5bb815de3
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4fd25ad-cafb-4185-9824-5fd5bb815de3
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

{"id":"msg_c3331d65-e5be-4363-91ec-96759c257b11","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ec6adde600a1","body":"Sure, now works","createdAt":"2026-12-27T08:59:07.349080236Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-6afc6389-ad31-4100-9596-592d1407357f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6afc6389-ad31-4100-9596-592d1407357f
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-6afc6389-ad31-4100-9596-592d1407357f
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

{"id":"msg_762a3ee5-0b3e-4511-ac3f-101e1be3f16c","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ec6adde600a1","body":"Calling you","createdAt":"2026-12-27T08:59:07.373479670Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb
correlation: qa-b5f3a6a0-a3c8-4643-8795-e9fb686129cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5f3a6a0-a3c8-4643-8795-e9fb686129cd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5f3a6a0-a3c8-4643-8795-e9fb686129cd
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

{"id":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ca2743a8ed0e","qa-ec6adde600a1"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-27T08:59:07.221785708Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-05fdc063-3283-432f-9e12-7cb62f2eec11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05fdc063-3283-432f-9e12-7cb62f2eec11
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-05fdc063-3283-432f-9e12-7cb62f2eec11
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

{"items":[{"id":"msg_29abe417-57da-4bd5-8570-ca7f247d63e2","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ca2743a8ed0e","body":"Hi Ben, got a minute?","createdAt":"2026-12-27T08:59:07.221805136Z"},{"id":"msg_c3331d65-e5be-4363-91ec-96759c257b11","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ec6adde600a1","body":"Sure, now works","createdAt":"2026-12-27T08:59:07.349080236Z"},{"id":"msg_762a3ee5-0b3e-4511-ac3f-101e1be3f16c","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ec6adde600a1","body":"Calling you","createdAt":"2026-12-27T08:59:07.373479670Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-d358ded7-979e-4a91-9972-ace55b552504

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d358ded7-979e-4a91-9972-ace55b552504
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-d358ded7-979e-4a91-9972-ace55b552504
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

{"balance":4,"currency":"credits","accountId":"acc_2a06b3d8-7bc8-46d8-b3b6-f3ce23292505"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-7590b97d-eb86-4265-ba80-962bf8aaf16a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7590b97d-eb86-4265-ba80-962bf8aaf16a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-7590b97d-eb86-4265-ba80-962bf8aaf16a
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

{"balance":3,"currency":"credits","accountId":"acc_3826d94f-2efd-4f27-b279-01f123293c2a"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-8b2685f7-bfd2-4731-8f6e-ab40d19f97e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b2685f7-bfd2-4731-8f6e-ab40d19f97e6
Content-Type: application/json

--- request body ---
{"handle":"qa-5f9f11710327","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b2685f7-bfd2-4731-8f6e-ab40d19f97e6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d66cc6bc-ce2f-4500-855f-bf9cf2fd870b"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb
correlation: qa-49879336-f6b1-4037-ac46-cbc37876c15d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49879336-f6b1-4037-ac46-cbc37876c15d
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49879336-f6b1-4037-ac46-cbc37876c15d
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","correlationId":"qa-49879336-f6b1-4037-ac46-cbc37876c15d"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-8dae2186-59e9-405d-b879-2d98f32bf7cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dae2186-59e9-405d-b879-2d98f32bf7cc
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8dae2186-59e9-405d-b879-2d98f32bf7cc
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages","correlationId":"qa-8dae2186-59e9-405d-b879-2d98f32bf7cc"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-d8f4c56b-0668-463c-8fe0-3fd4ef48c832

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8f4c56b-0668-463c-8fe0-3fd4ef48c832
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8f4c56b-0668-463c-8fe0-3fd4ef48c832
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages","correlationId":"qa-d8f4c56b-0668-463c-8fe0-3fd4ef48c832"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-cdd4a9bf-09cc-4523-8aab-653854d4ad15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd4a9bf-09cc-4523-8aab-653854d4ad15
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdd4a9bf-09cc-4523-8aab-653854d4ad15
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
correlation: qa-f31c2957-5ca6-4b69-ba80-20eebbd660e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f31c2957-5ca6-4b69-ba80-20eebbd660e3
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-f31c2957-5ca6-4b69-ba80-20eebbd660e3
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

{"balance":5,"currency":"credits","accountId":"acc_d66cc6bc-ce2f-4500-855f-bf9cf2fd870b"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/close
correlation: qa-3979c748-27ac-42d8-9cc5-43b3d64eb513

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3979c748-27ac-42d8-9cc5-43b3d64eb513
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3979c748-27ac-42d8-9cc5-43b3d64eb513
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

{"id":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-ca2743a8ed0e","qa-ec6adde600a1"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-27T08:59:07.221785708Z","closedAt":"2026-12-27T08:59:08.010088097Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/close
correlation: qa-909f4e9b-79e2-4a87-b52d-b462450c4860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-909f4e9b-79e2-4a87-b52d-b462450c4860
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-909f4e9b-79e2-4a87-b52d-b462450c4860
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

{"id":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-ca2743a8ed0e","qa-ec6adde600a1"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-27T08:59:07.221785708Z","closedAt":"2026-12-27T08:59:08.010088097Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-9483ed5f-72d5-48f9-9d86-dd8d21214197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9483ed5f-72d5-48f9-9d86-dd8d21214197
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9483ed5f-72d5-48f9-9d86-dd8d21214197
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

{"items":[{"id":"msg_29abe417-57da-4bd5-8570-ca7f247d63e2","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ca2743a8ed0e","body":"Hi Ben, got a minute?","createdAt":"2026-12-27T08:59:07.221805136Z"},{"id":"msg_c3331d65-e5be-4363-91ec-96759c257b11","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ec6adde600a1","body":"Sure, now works","createdAt":"2026-12-27T08:59:07.349080236Z"},{"id":"msg_762a3ee5-0b3e-4511-ac3f-101e1be3f16c","conversationId":"cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb","sender":"qa-ec6adde600a1","body":"Calling you","createdAt":"2026-12-27T08:59:07.373479670Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages
correlation: qa-008405e6-0697-4834-a484-be3bd30fe807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-008405e6-0697-4834-a484-be3bd30fe807
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-008405e6-0697-4834-a484-be3bd30fe807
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_6a3c4a64-7452-4b7c-bb88-23afcf2d2dbb/messages","correlationId":"qa-008405e6-0697-4834-a484-be3bd30fe807"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-08bd6fe0-3a4c-4571-82ef-63062dfd3e98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08bd6fe0-3a4c-4571-82ef-63062dfd3e98
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-08bd6fe0-3a4c-4571-82ef-63062dfd3e98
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

{"balance":3,"currency":"credits","accountId":"acc_3826d94f-2efd-4f27-b279-01f123293c2a"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f32f36b8-d3f7-4247-839a-190b7c292475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f32f36b8-d3f7-4247-839a-190b7c292475
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f32f36b8-d3f7-4247-839a-190b7c292475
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
correlation: qa-14f422dc-1164-496d-91fa-b07c18ad7dfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f422dc-1164-496d-91fa-b07c18ad7dfb
Content-Type: application/json

--- request body ---
{"handle":"qa-5f9f11710327","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14f422dc-1164-496d-91fa-b07c18ad7dfb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14f422dc-1164-496d-91fa-b07c18ad7dfb"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ab3cf93-08ee-414e-bcb8-fe966d473c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ab3cf93-08ee-414e-bcb8-fe966d473c83
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ab3cf93-08ee-414e-bcb8-fe966d473c83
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
correlation: qa-429b9140-2025-4e51-98fc-e12b9969da67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-429b9140-2025-4e51-98fc-e12b9969da67
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6adde600a1","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-429b9140-2025-4e51-98fc-e12b9969da67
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-429b9140-2025-4e51-98fc-e12b9969da67"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4ad4e30c-e2a8-4c38-ba01-6970c75f7201

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad4e30c-e2a8-4c38-ba01-6970c75f7201
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4ad4e30c-e2a8-4c38-ba01-6970c75f7201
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
correlation: qa-81f85434-8a3b-4812-934f-015825934faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81f85434-8a3b-4812-934f-015825934faa
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2743a8ed0e","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81f85434-8a3b-4812-934f-015825934faa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81f85434-8a3b-4812-934f-015825934faa"}
```
