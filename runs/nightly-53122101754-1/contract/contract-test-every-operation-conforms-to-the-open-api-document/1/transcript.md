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
| 1 | `POST /v1/accounts` | 201 | 495 | `qa-8af4cf2f-6d79-45b3-97f9-1256914beedc` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-dda1fe07-c0e7-4d26-af3d-0759c8645a52` |
| 3 | `GET /health` | 200 | 35 | `qa-259cc8a9-2c9a-4fb5-9dbe-134e29f539f6` |
| 4 | `POST /v1/auth/token` | 200 | 30 | `qa-314d769c-4097-4778-8c60-3bc0687d69e9` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-f5347e78-d949-411d-835f-534aff28cdb5` |
| 6 | `PATCH /v1/accounts/me` | 200 | 22 | `qa-309d00b3-af68-4851-b238-be569089cf24` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 20 | `qa-cc2be7a5-7895-4727-a6ad-767a98002294` |
| 8 | `POST /v1/conversations` | 201 | 23 | `qa-64a90de6-1f53-4428-988f-ec1c5a32ab77` |
| 9 | `GET /v1/conversations` | 200 | 16 | `qa-7802d115-6877-4a34-833f-e0045b2cab4b` |
| 10 | `POST /v1/auth/token` | 200 | 21 | `qa-97445779-1dfd-4615-becd-84d37692eb2a` |
| 11 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-965fec61-5c5f-4069-a18a-ff95287fbd70` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-b97f5477-4b24-47f0-b2b0-321be3057d59` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-da97afce-35bd-4237-b46b-bdc9e3db9786` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-6911121e-db70-45cb-9da1-b4d6122c68c7` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 14 | `qa-8d70522b-0906-4c35-aedd-861eca5b790e` |
| 16 | `GET /v1/credits/balance` | 200 | 5 | `qa-d0a3a04b-d8b9-43d4-b6c2-02b186a81f68` |
| 17 | `GET /v1/credits/ledger` | 200 | 13 | `qa-f6522542-4e25-4026-bbaa-9a6762a270e3` |
| 18 | `POST /v1/credits/purchases` | 201 | 23 | `qa-305f7c4e-be36-4dcb-a84f-b188313b41f7` |
| 19 | `GET /v1/admin/stats` | 403 | 12 | `qa-d080c078-22fb-45fc-9962-49241e3f8902` |
| 20 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-6b78dff1-7ee2-491c-83f5-d9fecc914b72` |
| 21 | `POST /v1/auth/token` | 401 | 12 | `qa-1f17e5a0-ae90-4b9b-b11b-05f20e7b9e76` |
| 22 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-fb514703-66cc-4ac3-8a62-5c2e3e684ddf` |
| 23 | `POST /v1/auth/token` | 401 | 31 | `qa-814866a0-7898-42b6-9466-b1a1c794d4b8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8af4cf2f-6d79-45b3-97f9-1256914beedc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8af4cf2f-6d79-45b3-97f9-1256914beedc
Content-Type: application/json

--- request body ---
{"handle":"qa-f4d1cdfa0ccd","displayName":"QA f4d1cdfa0ccd","password":"****","region":"eu"}

--- response: 201 in 495 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8af4cf2f-6d79-45b3-97f9-1256914beedc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-f4d1cdfa0ccd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_412fdfc6-6558-40a2-9324-34d5fabef6ba","handle":"qa-f4d1cdfa0ccd","displayName":"QA f4d1cdfa0ccd","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.222700901Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dda1fe07-c0e7-4d26-af3d-0759c8645a52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dda1fe07-c0e7-4d26-af3d-0759c8645a52
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab9ffc25001","displayName":"QA 4ab9ffc25001","password":"****","region":"us"}

--- response: 201 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-dda1fe07-c0e7-4d26-af3d-0759c8645a52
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
Location: /v1/accounts/qa-4ab9ffc25001
X-Served-Region: us
Content-Length: 181

{"id":"acc_04cb6074-a1a5-4e30-8fb2-cc93346d3638","handle":"qa-4ab9ffc25001","displayName":"QA 4ab9ffc25001","region":"us","role":"user","createdAt":"2027-01-01T09:55:08.674715722Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-259cc8a9-2c9a-4fb5-9dbe-134e29f539f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-259cc8a9-2c9a-4fb5-9dbe-134e29f539f6
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-259cc8a9-2c9a-4fb5-9dbe-134e29f539f6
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
correlation: qa-314d769c-4097-4778-8c60-3bc0687d69e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-314d769c-4097-4778-8c60-3bc0687d69e9
Content-Type: application/json

--- request body ---
{"handle":"qa-f4d1cdfa0ccd","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-314d769c-4097-4778-8c60-3bc0687d69e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_412fdfc6-6558-40a2-9324-34d5fabef6ba"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5347e78-d949-411d-835f-534aff28cdb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5347e78-d949-411d-835f-534aff28cdb5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5347e78-d949-411d-835f-534aff28cdb5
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

{"id":"acc_412fdfc6-6558-40a2-9324-34d5fabef6ba","handle":"qa-f4d1cdfa0ccd","displayName":"QA f4d1cdfa0ccd","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.222700901Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-309d00b3-af68-4851-b238-be569089cf24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-309d00b3-af68-4851-b238-be569089cf24
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-309d00b3-af68-4851-b238-be569089cf24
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

{"id":"acc_412fdfc6-6558-40a2-9324-34d5fabef6ba","handle":"qa-f4d1cdfa0ccd","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.222700901Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-4ab9ffc25001
correlation: qa-cc2be7a5-7895-4727-a6ad-767a98002294

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc2be7a5-7895-4727-a6ad-767a98002294
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc2be7a5-7895-4727-a6ad-767a98002294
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

{"handle":"qa-4ab9ffc25001","displayName":"QA 4ab9ffc25001","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-64a90de6-1f53-4428-988f-ec1c5a32ab77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a90de6-1f53-4428-988f-ec1c5a32ab77
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4ab9ffc25001","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-64a90de6-1f53-4428-988f-ec1c5a32ab77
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
Location: /v1/conversations/cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34
X-Data-Region: us
Content-Length: 238

{"id":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f4d1cdfa0ccd","qa-4ab9ffc25001"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.962014939Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-7802d115-6877-4a34-833f-e0045b2cab4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7802d115-6877-4a34-833f-e0045b2cab4b
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-7802d115-6877-4a34-833f-e0045b2cab4b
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

{"items":[{"id":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f4d1cdfa0ccd","qa-4ab9ffc25001"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.962014939Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-97445779-1dfd-4615-becd-84d37692eb2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97445779-1dfd-4615-becd-84d37692eb2a
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab9ffc25001","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-97445779-1dfd-4615-becd-84d37692eb2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04cb6074-a1a5-4e30-8fb2-cc93346d3638"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34
correlation: qa-965fec61-5c5f-4069-a18a-ff95287fbd70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-965fec61-5c5f-4069-a18a-ff95287fbd70
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-965fec61-5c5f-4069-a18a-ff95287fbd70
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

{"id":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-f4d1cdfa0ccd","qa-4ab9ffc25001"],"messageCount":1,"unreadCount":1,"createdAt":"2027-01-01T09:55:08.962014939Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34/messages
correlation: qa-b97f5477-4b24-47f0-b2b0-321be3057d59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b97f5477-4b24-47f0-b2b0-321be3057d59
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b97f5477-4b24-47f0-b2b0-321be3057d59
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

{"items":[{"id":"msg_34370a3b-6565-4dba-9a26-9c7ad986bdfc","conversationId":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","sender":"qa-f4d1cdfa0ccd","body":"Hi","createdAt":"2027-01-01T09:55:08.962049503Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34/messages
correlation: qa-da97afce-35bd-4237-b46b-bdc9e3db9786

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da97afce-35bd-4237-b46b-bdc9e3db9786
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-da97afce-35bd-4237-b46b-bdc9e3db9786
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

{"id":"msg_9f2707da-fa14-48be-8c3c-ae6a557f70a6","conversationId":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","sender":"qa-4ab9ffc25001","body":"Reply","createdAt":"2027-01-01T09:55:09.121525371Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34/read
correlation: qa-6911121e-db70-45cb-9da1-b4d6122c68c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6911121e-db70-45cb-9da1-b4d6122c68c7
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-6911121e-db70-45cb-9da1-b4d6122c68c7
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

{"conversationId":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34/close
correlation: qa-8d70522b-0906-4c35-aedd-861eca5b790e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d70522b-0906-4c35-aedd-861eca5b790e
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d70522b-0906-4c35-aedd-861eca5b790e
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

{"id":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-f4d1cdfa0ccd","qa-4ab9ffc25001"],"messageCount":2,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.962014939Z","closedAt":"2027-01-01T09:55:09.163697139Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-d0a3a04b-d8b9-43d4-b6c2-02b186a81f68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0a3a04b-d8b9-43d4-b6c2-02b186a81f68
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0a3a04b-d8b9-43d4-b6c2-02b186a81f68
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

{"balance":4,"currency":"credits","accountId":"acc_412fdfc6-6558-40a2-9324-34d5fabef6ba"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f6522542-4e25-4026-bbaa-9a6762a270e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6522542-4e25-4026-bbaa-9a6762a270e3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6522542-4e25-4026-bbaa-9a6762a270e3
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

{"items":[{"id":"led_99e91790-12c6-4e08-a731-467dc2dbd19b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:08.222716050Z"},{"id":"led_08ae1efb-52e0-4a3d-8b4b-06bd49977667","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_93aca217-31f2-4d79-a2d1-dfa6fa15aa34","createdAt":"2027-01-01T09:55:08.961996023Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-305f7c4e-be36-4dcb-a84f-b188313b41f7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fb88fce11f18409c9dcce3c5088b69fa
X-Correlation-Id: qa-305f7c4e-be36-4dcb-a84f-b188313b41f7
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-305f7c4e-be36-4dcb-a84f-b188313b41f7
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
Location: /v1/credits/purchases/pur_039b6b72-f96e-4a8e-90cc-0583400ed3fa
Content-Length: 144

{"id":"pur_039b6b72-f96e-4a8e-90cc-0583400ed3fa","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2027-01-01T09:55:09.225119209Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-d080c078-22fb-45fc-9962-49241e3f8902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d080c078-22fb-45fc-9962-49241e3f8902
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d080c078-22fb-45fc-9962-49241e3f8902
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-d080c078-22fb-45fc-9962-49241e3f8902"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b78dff1-7ee2-491c-83f5-d9fecc914b72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b78dff1-7ee2-491c-83f5-d9fecc914b72
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b78dff1-7ee2-491c-83f5-d9fecc914b72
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
correlation: qa-1f17e5a0-ae90-4b9b-b11b-05f20e7b9e76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f17e5a0-ae90-4b9b-b11b-05f20e7b9e76
Content-Type: application/json

--- request body ---
{"handle":"qa-4ab9ffc25001","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f17e5a0-ae90-4b9b-b11b-05f20e7b9e76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f17e5a0-ae90-4b9b-b11b-05f20e7b9e76"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fb514703-66cc-4ac3-8a62-5c2e3e684ddf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb514703-66cc-4ac3-8a62-5c2e3e684ddf
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fb514703-66cc-4ac3-8a62-5c2e3e684ddf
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
correlation: qa-814866a0-7898-42b6-9466-b1a1c794d4b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-814866a0-7898-42b6-9466-b1a1c794d4b8
Content-Type: application/json

--- request body ---
{"handle":"qa-f4d1cdfa0ccd","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-814866a0-7898-42b6-9466-b1a1c794d4b8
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-814866a0-7898-42b6-9466-b1a1c794d4b8"}
```
