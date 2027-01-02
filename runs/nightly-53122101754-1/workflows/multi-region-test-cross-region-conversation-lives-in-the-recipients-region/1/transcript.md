# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-5fc58ba0-fe19-4be3-86d7-28717d4278f9` |
| 2 | `POST /v1/accounts` | 201 | 78 | `qa-2ebefc2b-b5b2-414c-8562-a3e2201b1be5` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-4e24a927-da67-4d1e-925d-a31e5ce08c51` |
| 4 | `POST /v1/conversations` | 201 | 109 | `qa-e481a5f1-b91f-4964-bc25-d62fd779b89a` |
| 5 | `GET /v1/conversations/{id}` | 200 | 38 | `qa-8aeaea56-2e06-451d-9500-cd330664922b` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-9c15b210-d771-4ef3-90e5-c55d43b00698` |
| 7 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-b8cb1a6a-da79-4ebd-b024-dcccd761a8df` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-74ef6779-1ccb-4704-b7e8-e5cd31f17062` |
| 9 | `POST /v1/auth/token` | 401 | 17 | `qa-f0bc21e9-0ead-48b5-b28c-0ec3a1cc26ee` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e8c9027c-a968-49c8-b770-516350937fff` |
| 11 | `POST /v1/auth/token` | 401 | 16 | `qa-3ea7fdad-d702-462c-8f87-b4b5846d0092` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5fc58ba0-fe19-4be3-86d7-28717d4278f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fc58ba0-fe19-4be3-86d7-28717d4278f9
Content-Type: application/json

--- request body ---
{"handle":"qa-8da398be4d9d","displayName":"QA 8da398be4d9d","password":"****","region":"in"}

--- response: 201 in 405 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fc58ba0-fe19-4be3-86d7-28717d4278f9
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
Location: /v1/accounts/qa-8da398be4d9d
X-Served-Region: in
Content-Length: 181

{"id":"acc_35baba02-1197-4b95-ba15-4ed3a186788b","handle":"qa-8da398be4d9d","displayName":"QA 8da398be4d9d","region":"in","role":"user","createdAt":"2027-01-01T09:55:08.271454807Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ebefc2b-b5b2-414c-8562-a3e2201b1be5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ebefc2b-b5b2-414c-8562-a3e2201b1be5
Content-Type: application/json

--- request body ---
{"handle":"qa-c43952b5f9a7","displayName":"QA c43952b5f9a7","password":"****","region":"eu"}

--- response: 201 in 78 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ebefc2b-b5b2-414c-8562-a3e2201b1be5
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
Location: /v1/accounts/qa-c43952b5f9a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54a8f54c-66ea-4e8d-aad9-a1ef82c36d53","handle":"qa-c43952b5f9a7","displayName":"QA c43952b5f9a7","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.783341912Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4e24a927-da67-4d1e-925d-a31e5ce08c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e24a927-da67-4d1e-925d-a31e5ce08c51
Content-Type: application/json

--- request body ---
{"handle":"qa-8da398be4d9d","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e24a927-da67-4d1e-925d-a31e5ce08c51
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35baba02-1197-4b95-ba15-4ed3a186788b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e481a5f1-b91f-4964-bc25-d62fd779b89a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e481a5f1-b91f-4964-bc25-d62fd779b89a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c43952b5f9a7","subject":"Across regions","message":"Namaste"}

--- response: 201 in 109 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e481a5f1-b91f-4964-bc25-d62fd779b89a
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
Location: /v1/conversations/cnv_73350fc6-84f4-4529-b7e6-6c2d55640530
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_73350fc6-84f4-4529-b7e6-6c2d55640530","subject":"Across regions","status":"open","region":"eu","participants":["qa-8da398be4d9d","qa-c43952b5f9a7"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.986098013Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_73350fc6-84f4-4529-b7e6-6c2d55640530
correlation: qa-8aeaea56-2e06-451d-9500-cd330664922b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aeaea56-2e06-451d-9500-cd330664922b
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-8aeaea56-2e06-451d-9500-cd330664922b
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_73350fc6-84f4-4529-b7e6-6c2d55640530","subject":"Across regions","status":"open","region":"eu","participants":["qa-8da398be4d9d","qa-c43952b5f9a7"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:08.986098013Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9c15b210-d771-4ef3-90e5-c55d43b00698

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c15b210-d771-4ef3-90e5-c55d43b00698
Content-Type: application/json

--- request body ---
{"handle":"qa-c43952b5f9a7","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c15b210-d771-4ef3-90e5-c55d43b00698
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54a8f54c-66ea-4e8d-aad9-a1ef82c36d53"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_73350fc6-84f4-4529-b7e6-6c2d55640530
correlation: qa-b8cb1a6a-da79-4ebd-b024-dcccd761a8df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8cb1a6a-da79-4ebd-b024-dcccd761a8df
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8cb1a6a-da79-4ebd-b024-dcccd761a8df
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
Content-Length: 237

{"id":"cnv_73350fc6-84f4-4529-b7e6-6c2d55640530","subject":"Across regions","status":"open","region":"eu","participants":["qa-8da398be4d9d","qa-c43952b5f9a7"],"messageCount":1,"unreadCount":1,"createdAt":"2027-01-01T09:55:08.986098013Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-74ef6779-1ccb-4704-b7e8-e5cd31f17062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ef6779-1ccb-4704-b7e8-e5cd31f17062
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-74ef6779-1ccb-4704-b7e8-e5cd31f17062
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f0bc21e9-0ead-48b5-b28c-0ec3a1cc26ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0bc21e9-0ead-48b5-b28c-0ec3a1cc26ee
Content-Type: application/json

--- request body ---
{"handle":"qa-c43952b5f9a7","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0bc21e9-0ead-48b5-b28c-0ec3a1cc26ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0bc21e9-0ead-48b5-b28c-0ec3a1cc26ee"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8c9027c-a968-49c8-b770-516350937fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8c9027c-a968-49c8-b770-516350937fff
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8c9027c-a968-49c8-b770-516350937fff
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-3ea7fdad-d702-462c-8f87-b4b5846d0092

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ea7fdad-d702-462c-8f87-b4b5846d0092
Content-Type: application/json

--- request body ---
{"handle":"qa-8da398be4d9d","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ea7fdad-d702-462c-8f87-b4b5846d0092
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ea7fdad-d702-462c-8f87-b4b5846d0092"}
```
