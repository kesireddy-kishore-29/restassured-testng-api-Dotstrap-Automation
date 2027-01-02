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
| 1 | `POST /v1/accounts` | 201 | 408 | `qa-51fcd079-50a3-4cba-a972-a3922162f402` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-b326c160-55ad-43d4-bad9-493204a27737` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-260ab73f-cdb1-4273-9fd9-2504eced03ff` |
| 4 | `POST /v1/conversations` | 201 | 64 | `qa-d078007f-3e51-457c-9743-6ab2881dca13` |
| 5 | `POST /v1/auth/token` | 200 | 19 | `qa-9ac6c298-db89-43c1-9ee0-1fdaeb31ca8f` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-d4f8b78d-b3aa-4cfa-b8f5-874d7894795b` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 24 | `qa-9d871033-88c3-45df-807a-75f759112d8f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-b105b553-bf59-478c-b38a-a972f2a2b30b` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-23b99883-d570-49ac-a1c7-22c0cfd63412` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c59f8d71-a208-4e87-a483-4520c7fcfd30` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-bc065e8d-a920-453c-9d4f-d58e90a338c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-51fcd079-50a3-4cba-a972-a3922162f402

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51fcd079-50a3-4cba-a972-a3922162f402
Content-Type: application/json

--- request body ---
{"handle":"qa-3ab625fa1c7a","displayName":"QA 3ab625fa1c7a","password":"****","region":"eu"}

--- response: 201 in 408 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-51fcd079-50a3-4cba-a972-a3922162f402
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
Location: /v1/accounts/qa-3ab625fa1c7a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b13ec379-1514-4e37-9ca0-d7f1681b5489","handle":"qa-3ab625fa1c7a","displayName":"QA 3ab625fa1c7a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.945102383Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b326c160-55ad-43d4-bad9-493204a27737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b326c160-55ad-43d4-bad9-493204a27737
Content-Type: application/json

--- request body ---
{"handle":"qa-9188dc9275a9","displayName":"QA 9188dc9275a9","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b326c160-55ad-43d4-bad9-493204a27737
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
Location: /v1/accounts/qa-9188dc9275a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_acd108de-39e5-4711-af0b-4c3ea0db29ca","handle":"qa-9188dc9275a9","displayName":"QA 9188dc9275a9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.423099055Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-260ab73f-cdb1-4273-9fd9-2504eced03ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-260ab73f-cdb1-4273-9fd9-2504eced03ff
Content-Type: application/json

--- request body ---
{"handle":"qa-3ab625fa1c7a","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-260ab73f-cdb1-4273-9fd9-2504eced03ff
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b13ec379-1514-4e37-9ca0-d7f1681b5489"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d078007f-3e51-457c-9743-6ab2881dca13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d078007f-3e51-457c-9743-6ab2881dca13
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9188dc9275a9","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 64 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d078007f-3e51-457c-9743-6ab2881dca13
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
Location: /v1/conversations/cnv_225780af-f893-4f32-9eb6-92f288844baa
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_225780af-f893-4f32-9eb6-92f288844baa","subject":"Lunch?","status":"open","region":"eu","participants":["qa-3ab625fa1c7a","qa-9188dc9275a9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.576041961Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9ac6c298-db89-43c1-9ee0-1fdaeb31ca8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ac6c298-db89-43c1-9ee0-1fdaeb31ca8f
Content-Type: application/json

--- request body ---
{"handle":"qa-9188dc9275a9","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ac6c298-db89-43c1-9ee0-1fdaeb31ca8f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acd108de-39e5-4711-af0b-4c3ea0db29ca"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_225780af-f893-4f32-9eb6-92f288844baa/messages
correlation: qa-d4f8b78d-b3aa-4cfa-b8f5-874d7894795b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4f8b78d-b3aa-4cfa-b8f5-874d7894795b
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4f8b78d-b3aa-4cfa-b8f5-874d7894795b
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

{"id":"msg_524d1a5d-a373-4528-94d2-24883944db4d","conversationId":"cnv_225780af-f893-4f32-9eb6-92f288844baa","sender":"qa-9188dc9275a9","body":"Friday works","createdAt":"2026-12-25T09:11:13.742816034Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_225780af-f893-4f32-9eb6-92f288844baa/messages
correlation: qa-9d871033-88c3-45df-807a-75f759112d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d871033-88c3-45df-807a-75f759112d8f
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d871033-88c3-45df-807a-75f759112d8f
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

{"items":[{"id":"msg_64a1a228-8e36-480b-82d9-5871db4dc9ec","conversationId":"cnv_225780af-f893-4f32-9eb6-92f288844baa","sender":"qa-3ab625fa1c7a","body":"Free on Friday?","createdAt":"2026-12-25T09:11:13.576296797Z"},{"id":"msg_524d1a5d-a373-4528-94d2-24883944db4d","conversationId":"cnv_225780af-f893-4f32-9eb6-92f288844baa","sender":"qa-9188dc9275a9","body":"Friday works","createdAt":"2026-12-25T09:11:13.742816034Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b105b553-bf59-478c-b38a-a972f2a2b30b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b105b553-bf59-478c-b38a-a972f2a2b30b
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b105b553-bf59-478c-b38a-a972f2a2b30b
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
correlation: qa-23b99883-d570-49ac-a1c7-22c0cfd63412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23b99883-d570-49ac-a1c7-22c0cfd63412
Content-Type: application/json

--- request body ---
{"handle":"qa-9188dc9275a9","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23b99883-d570-49ac-a1c7-22c0cfd63412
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23b99883-d570-49ac-a1c7-22c0cfd63412"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c59f8d71-a208-4e87-a483-4520c7fcfd30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59f8d71-a208-4e87-a483-4520c7fcfd30
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c59f8d71-a208-4e87-a483-4520c7fcfd30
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
correlation: qa-bc065e8d-a920-453c-9d4f-d58e90a338c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc065e8d-a920-453c-9d4f-d58e90a338c0
Content-Type: application/json

--- request body ---
{"handle":"qa-3ab625fa1c7a","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc065e8d-a920-453c-9d4f-d58e90a338c0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc065e8d-a920-453c-9d4f-d58e90a338c0"}
```
