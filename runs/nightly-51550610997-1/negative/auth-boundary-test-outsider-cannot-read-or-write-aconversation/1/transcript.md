# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-57bfcc94-cb32-4e2f-b9d3-2369725ba050` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-395b8c12-d708-406e-9ca5-261925f77d84` |
| 3 | `POST /v1/accounts` | 201 | 21 | `qa-8d6e5bc8-d21e-4a70-8970-20c56e99d2b0` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-069a334b-57f6-4610-b642-9a4575013f5d` |
| 5 | `POST /v1/conversations` | 201 | 11 | `qa-5ef9425a-4e48-43cf-b1f8-085d3158ed53` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-4f5b3e08-a998-4c64-9dd6-ff02f6049643` |
| 7 | `GET /v1/conversations/{id}` | 403 | 15 | `qa-01266085-337b-481e-b109-853d60f614b4` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-c86bfc13-c4e6-4d82-8d21-e53b89cff703` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 9 | `qa-dd502e9a-0456-4615-aec7-fecf9212f274` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-18d4f507-f3af-4dd4-a729-72dac037efd7` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-a8557fb8-4997-4011-bf92-84c81d75630f` |
| 12 | `POST /v1/auth/token` | 200 | 6 | `qa-2b2b7e82-78a0-4504-9193-040fea8adbb2` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-08bdcaec-b23c-444f-9bd8-7a7dfab14ece` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-920dd509-f16d-4d7d-90bc-d54a77b732f0` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ff1b5931-a7d2-4bdd-a6c3-524f5dcac636` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-40047f62-853e-479b-8c90-b99d16f45871` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57bfcc94-cb32-4e2f-b9d3-2369725ba050

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57bfcc94-cb32-4e2f-b9d3-2369725ba050
Content-Type: application/json

--- request body ---
{"handle":"qa-e6afc1ca9db9","displayName":"QA e6afc1ca9db9","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-57bfcc94-cb32-4e2f-b9d3-2369725ba050
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-e6afc1ca9db9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63786055-6254-4b5f-8152-00b5087da802","handle":"qa-e6afc1ca9db9","displayName":"QA e6afc1ca9db9","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.385034351Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-395b8c12-d708-406e-9ca5-261925f77d84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-395b8c12-d708-406e-9ca5-261925f77d84
Content-Type: application/json

--- request body ---
{"handle":"qa-ba3fef0e721c","displayName":"QA ba3fef0e721c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-395b8c12-d708-406e-9ca5-261925f77d84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-ba3fef0e721c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_785b7587-cf33-405e-8c1b-e9bb56554bdf","handle":"qa-ba3fef0e721c","displayName":"QA ba3fef0e721c","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.433038192Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-8d6e5bc8-d21e-4a70-8970-20c56e99d2b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d6e5bc8-d21e-4a70-8970-20c56e99d2b0
Content-Type: application/json

--- request body ---
{"handle":"qa-e72d9b2da98b","displayName":"QA e72d9b2da98b","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d6e5bc8-d21e-4a70-8970-20c56e99d2b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-e72d9b2da98b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5175dd7d-99ce-4dae-88d2-708ce614aa47","handle":"qa-e72d9b2da98b","displayName":"QA e72d9b2da98b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.460105194Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-069a334b-57f6-4610-b642-9a4575013f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-069a334b-57f6-4610-b642-9a4575013f5d
Content-Type: application/json

--- request body ---
{"handle":"qa-e6afc1ca9db9","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-069a334b-57f6-4610-b642-9a4575013f5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63786055-6254-4b5f-8152-00b5087da802"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5ef9425a-4e48-43cf-b1f8-085d3158ed53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ef9425a-4e48-43cf-b1f8-085d3158ed53
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ba3fef0e721c","subject":"Private","message":"Just us"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ef9425a-4e48-43cf-b1f8-085d3158ed53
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
Location: /v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675","subject":"Private","status":"open","region":"eu","participants":["qa-e6afc1ca9db9","qa-ba3fef0e721c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:13.507086615Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4f5b3e08-a998-4c64-9dd6-ff02f6049643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f5b3e08-a998-4c64-9dd6-ff02f6049643
Content-Type: application/json

--- request body ---
{"handle":"qa-e72d9b2da98b","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f5b3e08-a998-4c64-9dd6-ff02f6049643
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5175dd7d-99ce-4dae-88d2-708ce614aa47"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675
correlation: qa-01266085-337b-481e-b109-853d60f614b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01266085-337b-481e-b109-853d60f614b4
Content-Type: application/json

--- response: 403 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01266085-337b-481e-b109-853d60f614b4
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675","correlationId":"qa-01266085-337b-481e-b109-853d60f614b4"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675/messages
correlation: qa-c86bfc13-c4e6-4d82-8d21-e53b89cff703

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c86bfc13-c4e6-4d82-8d21-e53b89cff703
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c86bfc13-c4e6-4d82-8d21-e53b89cff703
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675/messages","correlationId":"qa-c86bfc13-c4e6-4d82-8d21-e53b89cff703"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675/messages
correlation: qa-dd502e9a-0456-4615-aec7-fecf9212f274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd502e9a-0456-4615-aec7-fecf9212f274
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd502e9a-0456-4615-aec7-fecf9212f274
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_aacaa9e0-8036-4a1f-8f1b-e0645293c675/messages","correlationId":"qa-dd502e9a-0456-4615-aec7-fecf9212f274"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-18d4f507-f3af-4dd4-a729-72dac037efd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18d4f507-f3af-4dd4-a729-72dac037efd7
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-18d4f507-f3af-4dd4-a729-72dac037efd7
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a8557fb8-4997-4011-bf92-84c81d75630f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8557fb8-4997-4011-bf92-84c81d75630f
Content-Type: application/json

--- request body ---
{"handle":"qa-e72d9b2da98b","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8557fb8-4997-4011-bf92-84c81d75630f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8557fb8-4997-4011-bf92-84c81d75630f"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-2b2b7e82-78a0-4504-9193-040fea8adbb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b2b7e82-78a0-4504-9193-040fea8adbb2
Content-Type: application/json

--- request body ---
{"handle":"qa-ba3fef0e721c","password":"****"}

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b2b7e82-78a0-4504-9193-040fea8adbb2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_785b7587-cf33-405e-8c1b-e9bb56554bdf"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08bdcaec-b23c-444f-9bd8-7a7dfab14ece

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08bdcaec-b23c-444f-9bd8-7a7dfab14ece
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08bdcaec-b23c-444f-9bd8-7a7dfab14ece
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
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-920dd509-f16d-4d7d-90bc-d54a77b732f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-920dd509-f16d-4d7d-90bc-d54a77b732f0
Content-Type: application/json

--- request body ---
{"handle":"qa-ba3fef0e721c","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-920dd509-f16d-4d7d-90bc-d54a77b732f0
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-920dd509-f16d-4d7d-90bc-d54a77b732f0"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff1b5931-a7d2-4bdd-a6c3-524f5dcac636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff1b5931-a7d2-4bdd-a6c3-524f5dcac636
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff1b5931-a7d2-4bdd-a6c3-524f5dcac636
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-40047f62-853e-479b-8c90-b99d16f45871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40047f62-853e-479b-8c90-b99d16f45871
Content-Type: application/json

--- request body ---
{"handle":"qa-e6afc1ca9db9","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40047f62-853e-479b-8c90-b99d16f45871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40047f62-853e-479b-8c90-b99d16f45871"}
```
