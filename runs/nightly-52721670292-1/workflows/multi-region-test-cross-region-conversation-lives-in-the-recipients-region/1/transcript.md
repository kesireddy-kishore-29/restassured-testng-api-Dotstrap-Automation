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
| 1 | `POST /v1/accounts` | 201 | 402 | `qa-d545ecec-bbcb-4696-a901-6d36e099b643` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-31f93bb3-58ef-41ce-b175-3fedc996bf02` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-cae71eba-18e4-41e5-85a2-7109a3567ed7` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-db63f1f6-760e-4d36-82e9-02c6d3e4d1a3` |
| 5 | `GET /v1/conversations/{id}` | 200 | 37 | `qa-0c207697-f610-4e65-8191-cabd33f3d4c8` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-607db5d0-440b-4a0a-b0d8-185641b58f06` |
| 7 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-dc27bd51-dd4f-48da-98bf-07b39e69a70d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-cde0e594-2443-4425-8135-279d27c15333` |
| 9 | `POST /v1/auth/token` | 401 | 17 | `qa-65216412-4496-43d5-980f-5927aa8ab603` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-bad6a05b-aa7e-4c3e-8af8-a4c12b8dc957` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-96787871-6703-4245-8aa1-ca8acb72a830` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d545ecec-bbcb-4696-a901-6d36e099b643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d545ecec-bbcb-4696-a901-6d36e099b643
Content-Type: application/json

--- request body ---
{"handle":"qa-06079d336594","displayName":"QA 06079d336594","password":"****","region":"in"}

--- response: 201 in 402 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d545ecec-bbcb-4696-a901-6d36e099b643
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
Location: /v1/accounts/qa-06079d336594
X-Served-Region: in
Content-Length: 181

{"id":"acc_dd41dc00-b227-4c75-8bb3-e76bae6bcf3a","handle":"qa-06079d336594","displayName":"QA 06079d336594","region":"in","role":"user","createdAt":"2026-12-30T09:31:14.976926223Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-31f93bb3-58ef-41ce-b175-3fedc996bf02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31f93bb3-58ef-41ce-b175-3fedc996bf02
Content-Type: application/json

--- request body ---
{"handle":"qa-65f67c84a2ee","displayName":"QA 65f67c84a2ee","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-31f93bb3-58ef-41ce-b175-3fedc996bf02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-65f67c84a2ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01522918-06b6-4f59-8198-79b9348f8fcf","handle":"qa-65f67c84a2ee","displayName":"QA 65f67c84a2ee","region":"eu","role":"user","createdAt":"2026-12-30T09:31:15.334902952Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cae71eba-18e4-41e5-85a2-7109a3567ed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae71eba-18e4-41e5-85a2-7109a3567ed7
Content-Type: application/json

--- request body ---
{"handle":"qa-06079d336594","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cae71eba-18e4-41e5-85a2-7109a3567ed7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd41dc00-b227-4c75-8bb3-e76bae6bcf3a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-db63f1f6-760e-4d36-82e9-02c6d3e4d1a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db63f1f6-760e-4d36-82e9-02c6d3e4d1a3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-65f67c84a2ee","subject":"Across regions","message":"Namaste"}

--- response: 201 in 51 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-db63f1f6-760e-4d36-82e9-02c6d3e4d1a3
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
Location: /v1/conversations/cnv_d38c3e5b-ebf3-40a5-806b-917da4f5572f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d38c3e5b-ebf3-40a5-806b-917da4f5572f","subject":"Across regions","status":"open","region":"eu","participants":["qa-06079d336594","qa-65f67c84a2ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:15.471788860Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_d38c3e5b-ebf3-40a5-806b-917da4f5572f
correlation: qa-0c207697-f610-4e65-8191-cabd33f3d4c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c207697-f610-4e65-8191-cabd33f3d4c8
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c207697-f610-4e65-8191-cabd33f3d4c8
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

{"id":"cnv_d38c3e5b-ebf3-40a5-806b-917da4f5572f","subject":"Across regions","status":"open","region":"eu","participants":["qa-06079d336594","qa-65f67c84a2ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:15.471788860Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-607db5d0-440b-4a0a-b0d8-185641b58f06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-607db5d0-440b-4a0a-b0d8-185641b58f06
Content-Type: application/json

--- request body ---
{"handle":"qa-65f67c84a2ee","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-607db5d0-440b-4a0a-b0d8-185641b58f06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01522918-06b6-4f59-8198-79b9348f8fcf"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_d38c3e5b-ebf3-40a5-806b-917da4f5572f
correlation: qa-dc27bd51-dd4f-48da-98bf-07b39e69a70d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc27bd51-dd4f-48da-98bf-07b39e69a70d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc27bd51-dd4f-48da-98bf-07b39e69a70d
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

{"id":"cnv_d38c3e5b-ebf3-40a5-806b-917da4f5572f","subject":"Across regions","status":"open","region":"eu","participants":["qa-06079d336594","qa-65f67c84a2ee"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-30T09:31:15.471788860Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cde0e594-2443-4425-8135-279d27c15333

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cde0e594-2443-4425-8135-279d27c15333
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cde0e594-2443-4425-8135-279d27c15333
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
correlation: qa-65216412-4496-43d5-980f-5927aa8ab603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65216412-4496-43d5-980f-5927aa8ab603
Content-Type: application/json

--- request body ---
{"handle":"qa-65f67c84a2ee","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65216412-4496-43d5-980f-5927aa8ab603
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-65216412-4496-43d5-980f-5927aa8ab603"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bad6a05b-aa7e-4c3e-8af8-a4c12b8dc957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bad6a05b-aa7e-4c3e-8af8-a4c12b8dc957
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bad6a05b-aa7e-4c3e-8af8-a4c12b8dc957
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
correlation: qa-96787871-6703-4245-8aa1-ca8acb72a830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96787871-6703-4245-8aa1-ca8acb72a830
Content-Type: application/json

--- request body ---
{"handle":"qa-06079d336594","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96787871-6703-4245-8aa1-ca8acb72a830
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96787871-6703-4245-8aa1-ca8acb72a830"}
```
