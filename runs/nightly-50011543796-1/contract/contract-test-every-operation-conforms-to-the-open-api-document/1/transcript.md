# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-0cb547be-3a23-4a33-a917-73a25f8cf90e` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-361d4a03-5f1b-4761-93c5-4c75110486b6` |
| 3 | `GET /health` | 200 | 17 | `qa-e8bacad4-e930-44e1-96ad-a69e1651cb2d` |
| 4 | `POST /v1/auth/token` | 200 | 53 | `qa-895e15fe-3452-4845-a53d-b5b7747ffa4a` |
| 5 | `GET /v1/accounts/me` | 200 | 23 | `qa-5156f591-bcbd-414e-a729-78d41981b0a0` |
| 6 | `PATCH /v1/accounts/me` | 200 | 15 | `qa-81d88385-bfe0-47ca-9a3c-e7f899e47cd6` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 24 | `qa-69154685-d13b-4d3c-b343-01eb097eb5a3` |
| 8 | `POST /v1/conversations` | 201 | 17 | `qa-c5d60839-0038-41a4-bc01-8de74c7bc3e9` |
| 9 | `GET /v1/conversations` | 200 | 49 | `qa-cfd0166d-5571-4fa0-983a-7aa1e5398852` |
| 10 | `POST /v1/auth/token` | 200 | 18 | `qa-dc42e6cf-90aa-445b-b5ed-820b6c380b8b` |
| 11 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-79c80ef0-a7d3-43dd-b7fc-a8f5efe973f1` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-22a962a3-76ae-4096-828e-44c4958f3571` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-bd90b316-e9da-47f3-a6a9-69252918d0d7` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-a448d5d3-a2ac-4d7d-80c0-4a72108a5c55` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 10 | `qa-f5d22ffb-cfc1-4824-8e08-f80bb98df0b6` |
| 16 | `GET /v1/credits/balance` | 200 | 6 | `qa-4d53bfc0-23f7-40fd-b1c2-927adb90cee7` |
| 17 | `GET /v1/credits/ledger` | 200 | 8 | `qa-7e376fdb-2217-4f9e-9d96-cb991b298bee` |
| 18 | `POST /v1/credits/purchases` | 201 | 5 | `qa-631d10ed-7b1b-41e3-a29a-ab6ac5782673` |
| 19 | `GET /v1/admin/stats` | 403 | 5 | `qa-5e283f5b-99a4-4358-bb07-4bad29defccc` |
| 20 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0b7e10b8-d346-488c-91f0-6225493c0f69` |
| 21 | `POST /v1/auth/token` | 401 | 6 | `qa-17f311f9-79e8-4f9c-b6df-df7fa7783065` |
| 22 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ac2b642d-c45f-4e6f-a758-3b8910e0df35` |
| 23 | `POST /v1/auth/token` | 401 | 5 | `qa-519c32d9-73e5-4bbb-b204-c75ed66d6862` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0cb547be-3a23-4a33-a917-73a25f8cf90e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cb547be-3a23-4a33-a917-73a25f8cf90e
Content-Type: application/json

--- request body ---
{"handle":"qa-12247ecb76a3","displayName":"QA 12247ecb76a3","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cb547be-3a23-4a33-a917-73a25f8cf90e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 5
Location: /v1/accounts/qa-12247ecb76a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd7028e6-9295-432b-9aef-8262706d7607","handle":"qa-12247ecb76a3","displayName":"QA 12247ecb76a3","region":"eu","role":"user","createdAt":"2026-12-17T08:36:01.263211209Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-361d4a03-5f1b-4761-93c5-4c75110486b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-361d4a03-5f1b-4761-93c5-4c75110486b6
Content-Type: application/json

--- request body ---
{"handle":"qa-f1c7c3bc7d9b","displayName":"QA f1c7c3bc7d9b","password":"****","region":"us"}

--- response: 201 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-361d4a03-5f1b-4761-93c5-4c75110486b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Location: /v1/accounts/qa-f1c7c3bc7d9b
X-Served-Region: us
Content-Length: 181

{"id":"acc_79a08e43-5646-4dae-a8b0-5acfa865d803","handle":"qa-f1c7c3bc7d9b","displayName":"QA f1c7c3bc7d9b","region":"us","role":"user","createdAt":"2026-12-17T08:36:01.294728890Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-e8bacad4-e930-44e1-96ad-a69e1651cb2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8bacad4-e930-44e1-96ad-a69e1651cb2d
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8bacad4-e930-44e1-96ad-a69e1651cb2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-895e15fe-3452-4845-a53d-b5b7747ffa4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-895e15fe-3452-4845-a53d-b5b7747ffa4a
Content-Type: application/json

--- request body ---
{"handle":"qa-12247ecb76a3","password":"****"}

--- response: 200 in 53 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-895e15fe-3452-4845-a53d-b5b7747ffa4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd7028e6-9295-432b-9aef-8262706d7607"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5156f591-bcbd-414e-a729-78d41981b0a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5156f591-bcbd-414e-a729-78d41981b0a0
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5156f591-bcbd-414e-a729-78d41981b0a0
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
Content-Length: 181

{"id":"acc_fd7028e6-9295-432b-9aef-8262706d7607","handle":"qa-12247ecb76a3","displayName":"QA 12247ecb76a3","region":"eu","role":"user","createdAt":"2026-12-17T08:36:01.263211209Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-81d88385-bfe0-47ca-9a3c-e7f899e47cd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81d88385-bfe0-47ca-9a3c-e7f899e47cd6
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-81d88385-bfe0-47ca-9a3c-e7f899e47cd6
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
Content-Length: 178

{"id":"acc_fd7028e6-9295-432b-9aef-8262706d7607","handle":"qa-12247ecb76a3","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-17T08:36:01.263211209Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-f1c7c3bc7d9b
correlation: qa-69154685-d13b-4d3c-b343-01eb097eb5a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69154685-d13b-4d3c-b343-01eb097eb5a3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-69154685-d13b-4d3c-b343-01eb097eb5a3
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
Content-Length: 74

{"handle":"qa-f1c7c3bc7d9b","displayName":"QA f1c7c3bc7d9b","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-c5d60839-0038-41a4-bc01-8de74c7bc3e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5d60839-0038-41a4-bc01-8de74c7bc3e9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f1c7c3bc7d9b","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5d60839-0038-41a4-bc01-8de74c7bc3e9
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
Location: /v1/conversations/cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c
X-Data-Region: us
Content-Length: 238

{"id":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-12247ecb76a3","qa-f1c7c3bc7d9b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:01.558700525Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-cfd0166d-5571-4fa0-983a-7aa1e5398852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfd0166d-5571-4fa0-983a-7aa1e5398852
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfd0166d-5571-4fa0-983a-7aa1e5398852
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
Content-Length: 260

{"items":[{"id":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-12247ecb76a3","qa-f1c7c3bc7d9b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:01.558700525Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-dc42e6cf-90aa-445b-b5ed-820b6c380b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc42e6cf-90aa-445b-b5ed-820b6c380b8b
Content-Type: application/json

--- request body ---
{"handle":"qa-f1c7c3bc7d9b","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc42e6cf-90aa-445b-b5ed-820b6c380b8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79a08e43-5646-4dae-a8b0-5acfa865d803"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c
correlation: qa-79c80ef0-a7d3-43dd-b7fc-a8f5efe973f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79c80ef0-a7d3-43dd-b7fc-a8f5efe973f1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-79c80ef0-a7d3-43dd-b7fc-a8f5efe973f1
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-12247ecb76a3","qa-f1c7c3bc7d9b"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-17T08:36:01.558700525Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c/messages
correlation: qa-22a962a3-76ae-4096-828e-44c4958f3571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a962a3-76ae-4096-828e-44c4958f3571
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-22a962a3-76ae-4096-828e-44c4958f3571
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
Content-Length: 215

{"items":[{"id":"msg_d078cb4f-8a51-4264-ad96-56ec700c45d5","conversationId":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","sender":"qa-12247ecb76a3","body":"Hi","createdAt":"2026-12-17T08:36:01.558706215Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c/messages
correlation: qa-bd90b316-e9da-47f3-a6a9-69252918d0d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd90b316-e9da-47f3-a6a9-69252918d0d7
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd90b316-e9da-47f3-a6a9-69252918d0d7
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
Content-Length: 196

{"id":"msg_cddef56c-12e0-41e2-b28f-9ac60d7601a3","conversationId":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","sender":"qa-f1c7c3bc7d9b","body":"Reply","createdAt":"2026-12-17T08:36:01.717693216Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c/read
correlation: qa-a448d5d3-a2ac-4d7d-80c0-4a72108a5c55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a448d5d3-a2ac-4d7d-80c0-4a72108a5c55
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a448d5d3-a2ac-4d7d-80c0-4a72108a5c55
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
Content-Length: 77

{"conversationId":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c/close
correlation: qa-f5d22ffb-cfc1-4824-8e08-f80bb98df0b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5d22ffb-cfc1-4824-8e08-f80bb98df0b6
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5d22ffb-cfc1-4824-8e08-f80bb98df0b6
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
Content-Length: 284

{"id":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-12247ecb76a3","qa-f1c7c3bc7d9b"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-17T08:36:01.558700525Z","closedAt":"2026-12-17T08:36:01.757878093Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-4d53bfc0-23f7-40fd-b1c2-927adb90cee7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d53bfc0-23f7-40fd-b1c2-927adb90cee7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d53bfc0-23f7-40fd-b1c2-927adb90cee7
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
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_fd7028e6-9295-432b-9aef-8262706d7607"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-7e376fdb-2217-4f9e-9d96-cb991b298bee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e376fdb-2217-4f9e-9d96-cb991b298bee
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e376fdb-2217-4f9e-9d96-cb991b298bee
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
X-Served-Region: eu
Content-Length: 393

{"items":[{"id":"led_12caab16-e8c5-4e52-bda4-b8f8d98854a6","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:36:01.263224884Z"},{"id":"led_223abc35-00a6-467a-8c44-9a5e613a4b4c","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_fcb3c7cf-517d-4ce6-9151-ac9a757a942c","createdAt":"2026-12-17T08:36:01.558689434Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-631d10ed-7b1b-41e3-a29a-ab6ac5782673

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f8da63b3d2774ed2944b16ed72fb1877
X-Correlation-Id: qa-631d10ed-7b1b-41e3-a29a-ab6ac5782673
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-631d10ed-7b1b-41e3-a29a-ab6ac5782673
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
X-Served-Region: eu
Location: /v1/credits/purchases/pur_0bb7d474-469f-45f6-8c3d-5b41001f41fd
Content-Length: 144

{"id":"pur_0bb7d474-469f-45f6-8c3d-5b41001f41fd","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-17T08:36:01.802515592Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-5e283f5b-99a4-4358-bb07-4bad29defccc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e283f5b-99a4-4358-bb07-4bad29defccc
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e283f5b-99a4-4358-bb07-4bad29defccc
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
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-5e283f5b-99a4-4358-bb07-4bad29defccc"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b7e10b8-d346-488c-91f0-6225493c0f69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b7e10b8-d346-488c-91f0-6225493c0f69
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b7e10b8-d346-488c-91f0-6225493c0f69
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
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-17f311f9-79e8-4f9c-b6df-df7fa7783065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17f311f9-79e8-4f9c-b6df-df7fa7783065
Content-Type: application/json

--- request body ---
{"handle":"qa-f1c7c3bc7d9b","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17f311f9-79e8-4f9c-b6df-df7fa7783065
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17f311f9-79e8-4f9c-b6df-df7fa7783065"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac2b642d-c45f-4e6f-a758-3b8910e0df35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac2b642d-c45f-4e6f-a758-3b8910e0df35
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac2b642d-c45f-4e6f-a758-3b8910e0df35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-519c32d9-73e5-4bbb-b204-c75ed66d6862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-519c32d9-73e5-4bbb-b204-c75ed66d6862
Content-Type: application/json

--- request body ---
{"handle":"qa-12247ecb76a3","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-519c32d9-73e5-4bbb-b204-c75ed66d6862
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-519c32d9-73e5-4bbb-b204-c75ed66d6862"}
```
