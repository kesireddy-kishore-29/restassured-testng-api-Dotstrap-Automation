# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-4fa7471b-8255-47fd-a6a4-93240931f79a` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-dfa7292d-dc06-4ce3-8aa4-006c125fac48` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-824328c0-45d4-4388-ba45-1a26975af086` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-6e4ac393-8ce5-4c67-bbb6-8581358ab9ef` |
| 5 | `PATCH /v1/accounts/me` | 400 | 26 | `qa-140d0601-4d39-4e4c-b8d8-4cdc6b62e7a8` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-6631f4ee-b5c4-41eb-b842-ec54cfabf0cd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-b167c227-3cf9-403f-a413-413cce3ed121` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-22176be2-4303-445d-862f-9eed2b7ec8e9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c4c7a261-6e8a-4ea6-96d4-34d49fd4c549` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-d987c12a-cfda-4cff-8564-3fdfcc6c35cf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4fa7471b-8255-47fd-a6a4-93240931f79a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fa7471b-8255-47fd-a6a4-93240931f79a
Content-Type: application/json

--- request body ---
{"handle":"qa-8f6f2a8d1044","displayName":"QA 8f6f2a8d1044","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fa7471b-8255-47fd-a6a4-93240931f79a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Location: /v1/accounts/qa-8f6f2a8d1044
X-Served-Region: eu
Content-Length: 181

{"id":"acc_678df725-026e-4422-abe0-99847b8ac79a","handle":"qa-8f6f2a8d1044","displayName":"QA 8f6f2a8d1044","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.404146676Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dfa7292d-dc06-4ce3-8aa4-006c125fac48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfa7292d-dc06-4ce3-8aa4-006c125fac48
Content-Type: application/json

--- request body ---
{"handle":"qa-5253c16420b2","displayName":"QA 5253c16420b2","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfa7292d-dc06-4ce3-8aa4-006c125fac48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Location: /v1/accounts/qa-5253c16420b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5317a6eb-8d41-494e-ae7c-c928880294d0","handle":"qa-5253c16420b2","displayName":"QA 5253c16420b2","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.484762214Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-824328c0-45d4-4388-ba45-1a26975af086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-824328c0-45d4-4388-ba45-1a26975af086
Content-Type: application/json

--- request body ---
{"handle":"qa-8f6f2a8d1044","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-824328c0-45d4-4388-ba45-1a26975af086
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_678df725-026e-4422-abe0-99847b8ac79a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6e4ac393-8ce5-4c67-bbb6-8581358ab9ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e4ac393-8ce5-4c67-bbb6-8581358ab9ef
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5253c16420b2","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e4ac393-8ce5-4c67-bbb6-8581358ab9ef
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
Location: /v1/conversations/cnv_884f745b-e6dc-441e-9926-de24e3ca2f4e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_884f745b-e6dc-441e-9926-de24e3ca2f4e","subject":"Error contract","status":"open","region":"eu","participants":["qa-8f6f2a8d1044","qa-5253c16420b2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.581398280Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-140d0601-4d39-4e4c-b8d8-4cdc6b62e7a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-140d0601-4d39-4e4c-b8d8-4cdc6b62e7a8
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-140d0601-4d39-4e4c-b8d8-4cdc6b62e7a8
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-140d0601-4d39-4e4c-b8d8-4cdc6b62e7a8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6631f4ee-b5c4-41eb-b842-ec54cfabf0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6631f4ee-b5c4-41eb-b842-ec54cfabf0cd
Content-Type: application/json

--- request body ---
{"handle":"qa-5253c16420b2","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6631f4ee-b5c4-41eb-b842-ec54cfabf0cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5317a6eb-8d41-494e-ae7c-c928880294d0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b167c227-3cf9-403f-a413-413cce3ed121

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b167c227-3cf9-403f-a413-413cce3ed121
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b167c227-3cf9-403f-a413-413cce3ed121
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-22176be2-4303-445d-862f-9eed2b7ec8e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22176be2-4303-445d-862f-9eed2b7ec8e9
Content-Type: application/json

--- request body ---
{"handle":"qa-5253c16420b2","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22176be2-4303-445d-862f-9eed2b7ec8e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22176be2-4303-445d-862f-9eed2b7ec8e9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4c7a261-6e8a-4ea6-96d4-34d49fd4c549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4c7a261-6e8a-4ea6-96d4-34d49fd4c549
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4c7a261-6e8a-4ea6-96d4-34d49fd4c549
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d987c12a-cfda-4cff-8564-3fdfcc6c35cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d987c12a-cfda-4cff-8564-3fdfcc6c35cf
Content-Type: application/json

--- request body ---
{"handle":"qa-8f6f2a8d1044","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d987c12a-cfda-4cff-8564-3fdfcc6c35cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d987c12a-cfda-4cff-8564-3fdfcc6c35cf"}
```
