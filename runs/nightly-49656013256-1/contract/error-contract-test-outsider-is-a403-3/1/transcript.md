# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-5ac1bfb7-ac99-4ca2-abf1-e829a24df73a` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-054864df-aad7-4dfe-8c05-c29c30deb86c` |
| 3 | `POST /v1/accounts` | 201 | 52 | `qa-6d6392ff-96a0-4da3-a398-0045831a7ce5` |
| 4 | `POST /v1/auth/token` | 200 | 55 | `qa-b9e50ace-538c-4b51-aec0-7e73c8e839f1` |
| 5 | `POST /v1/conversations` | 201 | 21 | `qa-41105c1c-96e6-465f-9123-254d276da6cc` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-2058e856-d615-445e-bd9f-8cd15a9ca264` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 8 | `qa-7e5ffa0a-3d9d-4877-92cc-8d8107c7a378` |
| 8 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-8f03392c-263f-4e25-957a-97023628fe60` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-033d33cd-e619-49dc-ac04-df9005efe435` |
| 10 | `POST /v1/auth/token` | 200 | 38 | `qa-eaaaca6a-7472-4f3b-a72d-b81de6f93f5c` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-52034806-7833-49fa-84fb-dfd1cae01686` |
| 12 | `POST /v1/auth/token` | 401 | 26 | `qa-b0379660-23a9-4b33-aff5-e7922d4ebf0b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-97c159df-416e-4001-8376-22b75da4d78e` |
| 14 | `POST /v1/auth/token` | 401 | 35 | `qa-51baab54-314f-4ac2-93dc-0555acacd1e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ac1bfb7-ac99-4ca2-abf1-e829a24df73a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ac1bfb7-ac99-4ca2-abf1-e829a24df73a
Content-Type: application/json

--- request body ---
{"handle":"qa-178382219666","displayName":"QA 178382219666","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ac1bfb7-ac99-4ca2-abf1-e829a24df73a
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
Location: /v1/accounts/qa-178382219666
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a02faa1e-61ac-4067-8e1c-cdb002a562b9","handle":"qa-178382219666","displayName":"QA 178382219666","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.864574013Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-054864df-aad7-4dfe-8c05-c29c30deb86c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-054864df-aad7-4dfe-8c05-c29c30deb86c
Content-Type: application/json

--- request body ---
{"handle":"qa-ad332f6fce3b","displayName":"QA ad332f6fce3b","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-054864df-aad7-4dfe-8c05-c29c30deb86c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Location: /v1/accounts/qa-ad332f6fce3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_91a0f565-b985-43e1-99dc-0aad25d69f40","handle":"qa-ad332f6fce3b","displayName":"QA ad332f6fce3b","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.937226568Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-6d6392ff-96a0-4da3-a398-0045831a7ce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d6392ff-96a0-4da3-a398-0045831a7ce5
Content-Type: application/json

--- request body ---
{"handle":"qa-3d4963e3da37","displayName":"QA 3d4963e3da37","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d6392ff-96a0-4da3-a398-0045831a7ce5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-3d4963e3da37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd09c038-f93a-412e-bcac-34ce7adea4cb","handle":"qa-3d4963e3da37","displayName":"QA 3d4963e3da37","region":"eu","role":"user","createdAt":"2026-12-15T21:50:30.005189450Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b9e50ace-538c-4b51-aec0-7e73c8e839f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9e50ace-538c-4b51-aec0-7e73c8e839f1
Content-Type: application/json

--- request body ---
{"handle":"qa-178382219666","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9e50ace-538c-4b51-aec0-7e73c8e839f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a02faa1e-61ac-4067-8e1c-cdb002a562b9"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-41105c1c-96e6-465f-9123-254d276da6cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41105c1c-96e6-465f-9123-254d276da6cc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ad332f6fce3b","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-41105c1c-96e6-465f-9123-254d276da6cc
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
Location: /v1/conversations/cnv_d1e08b3f-7e53-4665-8a73-662e198dfe82
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1e08b3f-7e53-4665-8a73-662e198dfe82","subject":"Error contract","status":"open","region":"eu","participants":["qa-178382219666","qa-ad332f6fce3b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.116087541Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2058e856-d615-445e-bd9f-8cd15a9ca264

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2058e856-d615-445e-bd9f-8cd15a9ca264
Content-Type: application/json

--- request body ---
{"handle":"qa-3d4963e3da37","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-2058e856-d615-445e-bd9f-8cd15a9ca264
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd09c038-f93a-412e-bcac-34ce7adea4cb"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d1e08b3f-7e53-4665-8a73-662e198dfe82/read
correlation: qa-7e5ffa0a-3d9d-4877-92cc-8d8107c7a378

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e5ffa0a-3d9d-4877-92cc-8d8107c7a378
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e5ffa0a-3d9d-4877-92cc-8d8107c7a378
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d1e08b3f-7e53-4665-8a73-662e198dfe82/read","correlationId":"qa-7e5ffa0a-3d9d-4877-92cc-8d8107c7a378"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f03392c-263f-4e25-957a-97023628fe60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f03392c-263f-4e25-957a-97023628fe60
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f03392c-263f-4e25-957a-97023628fe60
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
correlation: qa-033d33cd-e619-49dc-ac04-df9005efe435

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-033d33cd-e619-49dc-ac04-df9005efe435
Content-Type: application/json

--- request body ---
{"handle":"qa-3d4963e3da37","password":"****"}

--- response: 401 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-033d33cd-e619-49dc-ac04-df9005efe435
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-033d33cd-e619-49dc-ac04-df9005efe435"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-eaaaca6a-7472-4f3b-a72d-b81de6f93f5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaaaca6a-7472-4f3b-a72d-b81de6f93f5c
Content-Type: application/json

--- request body ---
{"handle":"qa-ad332f6fce3b","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaaaca6a-7472-4f3b-a72d-b81de6f93f5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_91a0f565-b985-43e1-99dc-0aad25d69f40"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52034806-7833-49fa-84fb-dfd1cae01686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52034806-7833-49fa-84fb-dfd1cae01686
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52034806-7833-49fa-84fb-dfd1cae01686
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
correlation: qa-b0379660-23a9-4b33-aff5-e7922d4ebf0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0379660-23a9-4b33-aff5-e7922d4ebf0b
Content-Type: application/json

--- request body ---
{"handle":"qa-ad332f6fce3b","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0379660-23a9-4b33-aff5-e7922d4ebf0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0379660-23a9-4b33-aff5-e7922d4ebf0b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97c159df-416e-4001-8376-22b75da4d78e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c159df-416e-4001-8376-22b75da4d78e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97c159df-416e-4001-8376-22b75da4d78e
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
correlation: qa-51baab54-314f-4ac2-93dc-0555acacd1e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51baab54-314f-4ac2-93dc-0555acacd1e0
Content-Type: application/json

--- request body ---
{"handle":"qa-178382219666","password":"****"}

--- response: 401 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51baab54-314f-4ac2-93dc-0555acacd1e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51baab54-314f-4ac2-93dc-0555acacd1e0"}
```
