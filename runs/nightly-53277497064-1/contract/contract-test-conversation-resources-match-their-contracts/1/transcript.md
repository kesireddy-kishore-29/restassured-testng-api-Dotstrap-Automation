# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-f43e57cc-4201-4fea-af18-d4b686babb4c` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-4d8af333-02ab-4599-8c75-5c5f769720ee` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-13d8608d-0131-4bd7-8316-6644f7b2c1bd` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-a5dbfa94-dd7b-4030-b2c2-40b944115011` |
| 5 | `GET /v1/conversations` | 200 | 11 | `qa-fe4e694d-ec05-4ea7-8db2-41f2b714ca4d` |
| 6 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-06c00704-3163-4d3b-8d0d-544d6605ccbe` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 4 | `qa-f3e70f03-0f33-4f86-9e5e-c21473fb6fd5` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-7ecb5343-1d93-4ac8-8457-317ac07e8de5` |
| 9 | `POST /v1/auth/token` | 200 | 10 | `qa-814fe45a-807d-4cc2-92d3-1a4b5e6d8511` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-bace5ede-c23d-438e-9c7b-5455f5331b8b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-0d1a0ee4-fc8b-4e85-8da4-73a4ee7a34fe` |
| 12 | `POST /v1/auth/token` | 401 | 4 | `qa-34f6f251-c3a2-46a6-975d-204b35950b7c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0b8a4b65-1de7-49e9-b571-341b60e79c9d` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-82044d3f-df57-4755-b715-ceaafdfe58ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f43e57cc-4201-4fea-af18-d4b686babb4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f43e57cc-4201-4fea-af18-d4b686babb4c
Content-Type: application/json

--- request body ---
{"handle":"qa-ca0e350399e3","displayName":"QA ca0e350399e3","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-f43e57cc-4201-4fea-af18-d4b686babb4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-ca0e350399e3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1143f968-b4c8-4709-8581-1cec75129b21","handle":"qa-ca0e350399e3","displayName":"QA ca0e350399e3","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.174427326Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d8af333-02ab-4599-8c75-5c5f769720ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d8af333-02ab-4599-8c75-5c5f769720ee
Content-Type: application/json

--- request body ---
{"handle":"qa-181e08f1052b","displayName":"QA 181e08f1052b","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d8af333-02ab-4599-8c75-5c5f769720ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Location: /v1/accounts/qa-181e08f1052b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0154c326-5bda-418b-8a79-94cfb445daac","handle":"qa-181e08f1052b","displayName":"QA 181e08f1052b","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.200213579Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-13d8608d-0131-4bd7-8316-6644f7b2c1bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13d8608d-0131-4bd7-8316-6644f7b2c1bd
Content-Type: application/json

--- request body ---
{"handle":"qa-ca0e350399e3","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-13d8608d-0131-4bd7-8316-6644f7b2c1bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1143f968-b4c8-4709-8581-1cec75129b21"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a5dbfa94-dd7b-4030-b2c2-40b944115011

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5dbfa94-dd7b-4030-b2c2-40b944115011
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-181e08f1052b","subject":"Contract check","message":"Hello"}

--- response: 201 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5dbfa94-dd7b-4030-b2c2-40b944115011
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
Location: /v1/conversations/cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","subject":"Contract check","status":"open","region":"eu","participants":["qa-ca0e350399e3","qa-181e08f1052b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:02.228231228Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-fe4e694d-ec05-4ea7-8db2-41f2b714ca4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe4e694d-ec05-4ea7-8db2-41f2b714ca4d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe4e694d-ec05-4ea7-8db2-41f2b714ca4d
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
Content-Length: 259

{"items":[{"id":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","subject":"Contract check","status":"open","region":"eu","participants":["qa-ca0e350399e3","qa-181e08f1052b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:02.228231228Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b
correlation: qa-06c00704-3163-4d3b-8d0d-544d6605ccbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06c00704-3163-4d3b-8d0d-544d6605ccbe
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-06c00704-3163-4d3b-8d0d-544d6605ccbe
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
Content-Length: 237

{"id":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","subject":"Contract check","status":"open","region":"eu","participants":["qa-ca0e350399e3","qa-181e08f1052b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:02.228231228Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b/messages
correlation: qa-f3e70f03-0f33-4f86-9e5e-c21473fb6fd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3e70f03-0f33-4f86-9e5e-c21473fb6fd5
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3e70f03-0f33-4f86-9e5e-c21473fb6fd5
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
Content-Length: 197

{"id":"msg_8e919256-31ee-4f43-9f5e-e3dc82508588","conversationId":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","sender":"qa-ca0e350399e3","body":"Second","createdAt":"2027-01-02T09:20:02.293506202Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b/messages
correlation: qa-7ecb5343-1d93-4ac8-8457-317ac07e8de5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ecb5343-1d93-4ac8-8457-317ac07e8de5
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ecb5343-1d93-4ac8-8457-317ac07e8de5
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
Content-Length: 416

{"items":[{"id":"msg_4dedc832-d89f-4480-9490-e9b1db90ba64","conversationId":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","sender":"qa-ca0e350399e3","body":"Hello","createdAt":"2027-01-02T09:20:02.228248323Z"},{"id":"msg_8e919256-31ee-4f43-9f5e-e3dc82508588","conversationId":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","sender":"qa-ca0e350399e3","body":"Second","createdAt":"2027-01-02T09:20:02.293506202Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-814fe45a-807d-4cc2-92d3-1a4b5e6d8511

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-814fe45a-807d-4cc2-92d3-1a4b5e6d8511
Content-Type: application/json

--- request body ---
{"handle":"qa-181e08f1052b","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-814fe45a-807d-4cc2-92d3-1a4b5e6d8511
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0154c326-5bda-418b-8a79-94cfb445daac"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b/read
correlation: qa-bace5ede-c23d-438e-9c7b-5455f5331b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bace5ede-c23d-438e-9c7b-5455f5331b8b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-bace5ede-c23d-438e-9c7b-5455f5331b8b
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
Content-Length: 77

{"conversationId":"cnv_6df59a85-cb59-4c1d-8ce7-86a42c24b11b","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d1a0ee4-fc8b-4e85-8da4-73a4ee7a34fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d1a0ee4-fc8b-4e85-8da4-73a4ee7a34fe
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d1a0ee4-fc8b-4e85-8da4-73a4ee7a34fe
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-34f6f251-c3a2-46a6-975d-204b35950b7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34f6f251-c3a2-46a6-975d-204b35950b7c
Content-Type: application/json

--- request body ---
{"handle":"qa-181e08f1052b","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34f6f251-c3a2-46a6-975d-204b35950b7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34f6f251-c3a2-46a6-975d-204b35950b7c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b8a4b65-1de7-49e9-b571-341b60e79c9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b8a4b65-1de7-49e9-b571-341b60e79c9d
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b8a4b65-1de7-49e9-b571-341b60e79c9d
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
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-82044d3f-df57-4755-b715-ceaafdfe58ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82044d3f-df57-4755-b715-ceaafdfe58ba
Content-Type: application/json

--- request body ---
{"handle":"qa-ca0e350399e3","password":"****"}

--- response: 401 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82044d3f-df57-4755-b715-ceaafdfe58ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82044d3f-df57-4755-b715-ceaafdfe58ba"}
```
