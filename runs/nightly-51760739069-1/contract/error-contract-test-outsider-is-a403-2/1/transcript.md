# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 582 | `qa-8ad8863f-ecb0-4e83-a398-848f79e21f99` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-acd97c8e-3405-4404-aebb-59d4bb1b9cd9` |
| 3 | `POST /v1/accounts` | 201 | 33 | `qa-40cdafe3-d63f-45e6-af25-ec140d81b579` |
| 4 | `POST /v1/auth/token` | 200 | 48 | `qa-2a33993b-e4b2-4178-b694-38b0b45b518a` |
| 5 | `POST /v1/conversations` | 201 | 57 | `qa-fdcc58c5-d215-438f-997a-93c380ed1ce0` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-ff025fa3-2b84-4bc8-99c7-7d94b05d01bb` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 26 | `qa-6b3fdf6a-aa7d-40e7-b6bd-81d862d1874d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-05b43c40-549b-4fdd-8613-d96aa9f5b2e4` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-8457c6d3-5f36-4174-9ddb-2e36d5652844` |
| 10 | `POST /v1/auth/token` | 200 | 37 | `qa-30012f9f-5d84-478f-a950-35b1fe2d7f07` |
| 11 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-eeebc9cb-690e-47c5-ae8b-3e12a34bc0c3` |
| 12 | `POST /v1/auth/token` | 401 | 31 | `qa-dcd03453-826d-49de-965a-2758ae2389db` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-b0c6b418-7151-4b27-9130-daffad0426ed` |
| 14 | `POST /v1/auth/token` | 401 | 18 | `qa-c8173fda-fb99-4312-a863-44292f659027` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8ad8863f-ecb0-4e83-a398-848f79e21f99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ad8863f-ecb0-4e83-a398-848f79e21f99
Content-Type: application/json

--- request body ---
{"handle":"qa-84ed692810fb","displayName":"QA 84ed692810fb","password":"****","region":"eu"}

--- response: 201 in 582 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ad8863f-ecb0-4e83-a398-848f79e21f99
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
Location: /v1/accounts/qa-84ed692810fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_169f871e-b827-4aa4-8642-bc4be7d1b1ba","handle":"qa-84ed692810fb","displayName":"QA 84ed692810fb","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.618031912Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-acd97c8e-3405-4404-aebb-59d4bb1b9cd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acd97c8e-3405-4404-aebb-59d4bb1b9cd9
Content-Type: application/json

--- request body ---
{"handle":"qa-31aef18af47b","displayName":"QA 31aef18af47b","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-acd97c8e-3405-4404-aebb-59d4bb1b9cd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-31aef18af47b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81a887ec-35d2-482b-85d0-84bb98a694d0","handle":"qa-31aef18af47b","displayName":"QA 31aef18af47b","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.926067433Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-40cdafe3-d63f-45e6-af25-ec140d81b579

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40cdafe3-d63f-45e6-af25-ec140d81b579
Content-Type: application/json

--- request body ---
{"handle":"qa-b1951c2c7b34","displayName":"QA b1951c2c7b34","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-40cdafe3-d63f-45e6-af25-ec140d81b579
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
Location: /v1/accounts/qa-b1951c2c7b34
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62702b26-73fb-4f23-b1f3-7d53125aab7c","handle":"qa-b1951c2c7b34","displayName":"QA b1951c2c7b34","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.992608596Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2a33993b-e4b2-4178-b694-38b0b45b518a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a33993b-e4b2-4178-b694-38b0b45b518a
Content-Type: application/json

--- request body ---
{"handle":"qa-84ed692810fb","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a33993b-e4b2-4178-b694-38b0b45b518a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_169f871e-b827-4aa4-8642-bc4be7d1b1ba"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fdcc58c5-d215-438f-997a-93c380ed1ce0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdcc58c5-d215-438f-997a-93c380ed1ce0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-31aef18af47b","subject":"Error contract","message":"Hi"}

--- response: 201 in 57 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdcc58c5-d215-438f-997a-93c380ed1ce0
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
Location: /v1/conversations/cnv_5f9f1544-e921-4adc-bd60-5b1e319f429f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5f9f1544-e921-4adc-bd60-5b1e319f429f","subject":"Error contract","status":"open","region":"eu","participants":["qa-84ed692810fb","qa-31aef18af47b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.185456994Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff025fa3-2b84-4bc8-99c7-7d94b05d01bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff025fa3-2b84-4bc8-99c7-7d94b05d01bb
Content-Type: application/json

--- request body ---
{"handle":"qa-b1951c2c7b34","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff025fa3-2b84-4bc8-99c7-7d94b05d01bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62702b26-73fb-4f23-b1f3-7d53125aab7c"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5f9f1544-e921-4adc-bd60-5b1e319f429f/messages
correlation: qa-6b3fdf6a-aa7d-40e7-b6bd-81d862d1874d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b3fdf6a-aa7d-40e7-b6bd-81d862d1874d
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b3fdf6a-aa7d-40e7-b6bd-81d862d1874d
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_5f9f1544-e921-4adc-bd60-5b1e319f429f/messages","correlationId":"qa-6b3fdf6a-aa7d-40e7-b6bd-81d862d1874d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05b43c40-549b-4fdd-8613-d96aa9f5b2e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05b43c40-549b-4fdd-8613-d96aa9f5b2e4
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05b43c40-549b-4fdd-8613-d96aa9f5b2e4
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
correlation: qa-8457c6d3-5f36-4174-9ddb-2e36d5652844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8457c6d3-5f36-4174-9ddb-2e36d5652844
Content-Type: application/json

--- request body ---
{"handle":"qa-b1951c2c7b34","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8457c6d3-5f36-4174-9ddb-2e36d5652844
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8457c6d3-5f36-4174-9ddb-2e36d5652844"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-30012f9f-5d84-478f-a950-35b1fe2d7f07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30012f9f-5d84-478f-a950-35b1fe2d7f07
Content-Type: application/json

--- request body ---
{"handle":"qa-31aef18af47b","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-30012f9f-5d84-478f-a950-35b1fe2d7f07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81a887ec-35d2-482b-85d0-84bb98a694d0"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eeebc9cb-690e-47c5-ae8b-3e12a34bc0c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeebc9cb-690e-47c5-ae8b-3e12a34bc0c3
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eeebc9cb-690e-47c5-ae8b-3e12a34bc0c3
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-dcd03453-826d-49de-965a-2758ae2389db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcd03453-826d-49de-965a-2758ae2389db
Content-Type: application/json

--- request body ---
{"handle":"qa-31aef18af47b","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcd03453-826d-49de-965a-2758ae2389db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dcd03453-826d-49de-965a-2758ae2389db"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0c6b418-7151-4b27-9130-daffad0426ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0c6b418-7151-4b27-9130-daffad0426ed
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0c6b418-7151-4b27-9130-daffad0426ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-c8173fda-fb99-4312-a863-44292f659027

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8173fda-fb99-4312-a863-44292f659027
Content-Type: application/json

--- request body ---
{"handle":"qa-84ed692810fb","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8173fda-fb99-4312-a863-44292f659027
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c8173fda-fb99-4312-a863-44292f659027"}
```
