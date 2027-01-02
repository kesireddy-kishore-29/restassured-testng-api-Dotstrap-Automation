# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 379 | `qa-c58d6221-197b-41d4-b496-d4d251dc1586` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-65fd41be-b336-45d6-85d7-00e92c0197fc` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-968a38bc-ead3-495c-b922-8a50bca1a06b` |
| 4 | `POST /v1/conversations` | 201 | 54 | `qa-20dcd12a-0b7c-4ffe-b480-62fcc243d7fe` |
| 5 | `POST /v1/auth/token` | 200 | 15 | `qa-cbb83618-bf26-4b0a-98bf-a394100f28d8` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 27 | `qa-f8444ada-31ea-46f9-91c8-451a5b0fca02` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-dc574c44-1bf9-4a09-8567-ad44b45e744c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-383d96f1-8d89-4189-af38-9dc6cf7b19db` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-b30a2bed-c8d1-4043-89e5-f54516f61662` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-c2378e67-cf22-410e-9933-433b49cd18b4` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-6e3071f8-eacb-462d-bdd4-bbdc059b231e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c58d6221-197b-41d4-b496-d4d251dc1586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c58d6221-197b-41d4-b496-d4d251dc1586
Content-Type: application/json

--- request body ---
{"handle":"qa-850f08625c58","displayName":"QA 850f08625c58","password":"****","region":"eu"}

--- response: 201 in 379 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-c58d6221-197b-41d4-b496-d4d251dc1586
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-850f08625c58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a4ef0dc-424e-4f46-9a1c-7702a7386061","handle":"qa-850f08625c58","displayName":"QA 850f08625c58","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.212957375Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-65fd41be-b336-45d6-85d7-00e92c0197fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65fd41be-b336-45d6-85d7-00e92c0197fc
Content-Type: application/json

--- request body ---
{"handle":"qa-b0838379574e","displayName":"QA b0838379574e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-65fd41be-b336-45d6-85d7-00e92c0197fc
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
Location: /v1/accounts/qa-b0838379574e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab468d39-966a-447a-84f9-0651646e146b","handle":"qa-b0838379574e","displayName":"QA b0838379574e","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.537205300Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-968a38bc-ead3-495c-b922-8a50bca1a06b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-968a38bc-ead3-495c-b922-8a50bca1a06b
Content-Type: application/json

--- request body ---
{"handle":"qa-850f08625c58","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-968a38bc-ead3-495c-b922-8a50bca1a06b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a4ef0dc-424e-4f46-9a1c-7702a7386061"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-20dcd12a-0b7c-4ffe-b480-62fcc243d7fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20dcd12a-0b7c-4ffe-b480-62fcc243d7fe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b0838379574e","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 54 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-20dcd12a-0b7c-4ffe-b480-62fcc243d7fe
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
Location: /v1/conversations/cnv_04cf3095-f430-4a33-accf-dcb74a377453
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_04cf3095-f430-4a33-accf-dcb74a377453","subject":"Lunch?","status":"open","region":"eu","participants":["qa-850f08625c58","qa-b0838379574e"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:37.680597487Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cbb83618-bf26-4b0a-98bf-a394100f28d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbb83618-bf26-4b0a-98bf-a394100f28d8
Content-Type: application/json

--- request body ---
{"handle":"qa-b0838379574e","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbb83618-bf26-4b0a-98bf-a394100f28d8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab468d39-966a-447a-84f9-0651646e146b"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_04cf3095-f430-4a33-accf-dcb74a377453/messages
correlation: qa-f8444ada-31ea-46f9-91c8-451a5b0fca02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8444ada-31ea-46f9-91c8-451a5b0fca02
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8444ada-31ea-46f9-91c8-451a5b0fca02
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
Content-Length: 203

{"id":"msg_35d7f11e-0f87-40ed-a861-7e293cbd4d2a","conversationId":"cnv_04cf3095-f430-4a33-accf-dcb74a377453","sender":"qa-b0838379574e","body":"Friday works","createdAt":"2027-01-02T09:19:37.776131385Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_04cf3095-f430-4a33-accf-dcb74a377453/messages
correlation: qa-dc574c44-1bf9-4a09-8567-ad44b45e744c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc574c44-1bf9-4a09-8567-ad44b45e744c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc574c44-1bf9-4a09-8567-ad44b45e744c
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
Content-Length: 432

{"items":[{"id":"msg_78458951-c7e6-4050-b737-cd122cc62c02","conversationId":"cnv_04cf3095-f430-4a33-accf-dcb74a377453","sender":"qa-850f08625c58","body":"Free on Friday?","createdAt":"2027-01-02T09:19:37.680801360Z"},{"id":"msg_35d7f11e-0f87-40ed-a861-7e293cbd4d2a","conversationId":"cnv_04cf3095-f430-4a33-accf-dcb74a377453","sender":"qa-b0838379574e","body":"Friday works","createdAt":"2027-01-02T09:19:37.776131385Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-383d96f1-8d89-4189-af38-9dc6cf7b19db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-383d96f1-8d89-4189-af38-9dc6cf7b19db
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-383d96f1-8d89-4189-af38-9dc6cf7b19db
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
correlation: qa-b30a2bed-c8d1-4043-89e5-f54516f61662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b30a2bed-c8d1-4043-89e5-f54516f61662
Content-Type: application/json

--- request body ---
{"handle":"qa-b0838379574e","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b30a2bed-c8d1-4043-89e5-f54516f61662
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b30a2bed-c8d1-4043-89e5-f54516f61662"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2378e67-cf22-410e-9933-433b49cd18b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2378e67-cf22-410e-9933-433b49cd18b4
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2378e67-cf22-410e-9933-433b49cd18b4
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
correlation: qa-6e3071f8-eacb-462d-bdd4-bbdc059b231e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e3071f8-eacb-462d-bdd4-bbdc059b231e
Content-Type: application/json

--- request body ---
{"handle":"qa-850f08625c58","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e3071f8-eacb-462d-bdd4-bbdc059b231e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e3071f8-eacb-462d-bdd4-bbdc059b231e"}
```
