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
| 1 | `POST /v1/accounts` | 201 | 538 | `qa-af9ffce0-c488-41a5-bba8-02b091bb8024` |
| 2 | `POST /v1/accounts` | 201 | 73 | `qa-7618d99f-33c7-4ca8-8c5d-a8d73b4d9976` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-a19259c4-803a-492b-999d-f8f4af7428ec` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-65a49f60-5cdf-45f0-92d0-629e2da5e341` |
| 5 | `GET /v1/conversations/{id}` | 200 | 34 | `qa-7b090fab-e72c-4b43-ba24-2257927d4ed3` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-413d86b8-c67a-4422-a07b-892f35bd27a7` |
| 7 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-71037bfb-40f1-4ee2-8b9f-5ee149cb14ac` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-9d265b0d-7290-4938-a91a-2a70d9fad986` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-ce68a24f-9a43-47d9-99ce-4562eeb45dee` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-244edde1-aa6c-4a74-b9c6-9ad5e58f0b29` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-258c7b3b-08cb-4bb2-8b1f-c3ef2476217e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-af9ffce0-c488-41a5-bba8-02b091bb8024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af9ffce0-c488-41a5-bba8-02b091bb8024
Content-Type: application/json

--- request body ---
{"handle":"qa-e5b51c3242e8","displayName":"QA e5b51c3242e8","password":"****","region":"in"}

--- response: 201 in 538 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-af9ffce0-c488-41a5-bba8-02b091bb8024
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-e5b51c3242e8
X-Served-Region: in
Content-Length: 181

{"id":"acc_0200691a-8509-49a0-8cbc-88664b383b6c","handle":"qa-e5b51c3242e8","displayName":"QA e5b51c3242e8","region":"in","role":"user","createdAt":"2026-12-24T08:59:13.485865009Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7618d99f-33c7-4ca8-8c5d-a8d73b4d9976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7618d99f-33c7-4ca8-8c5d-a8d73b4d9976
Content-Type: application/json

--- request body ---
{"handle":"qa-54212b549cd6","displayName":"QA 54212b549cd6","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7618d99f-33c7-4ca8-8c5d-a8d73b4d9976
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
Location: /v1/accounts/qa-54212b549cd6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0a70a40-69b9-4250-a93f-f37cc03fe3bc","handle":"qa-54212b549cd6","displayName":"QA 54212b549cd6","region":"eu","role":"user","createdAt":"2026-12-24T08:59:14.120196142Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a19259c4-803a-492b-999d-f8f4af7428ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19259c4-803a-492b-999d-f8f4af7428ec
Content-Type: application/json

--- request body ---
{"handle":"qa-e5b51c3242e8","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a19259c4-803a-492b-999d-f8f4af7428ec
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0200691a-8509-49a0-8cbc-88664b383b6c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65a49f60-5cdf-45f0-92d0-629e2da5e341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65a49f60-5cdf-45f0-92d0-629e2da5e341
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54212b549cd6","subject":"Across regions","message":"Namaste"}

--- response: 201 in 70 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-65a49f60-5cdf-45f0-92d0-629e2da5e341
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
Location: /v1/conversations/cnv_f2b7d5c8-7247-45d0-bcde-f99f3a1e0f67
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f2b7d5c8-7247-45d0-bcde-f99f3a1e0f67","subject":"Across regions","status":"open","region":"eu","participants":["qa-e5b51c3242e8","qa-54212b549cd6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:14.319011753Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_f2b7d5c8-7247-45d0-bcde-f99f3a1e0f67
correlation: qa-7b090fab-e72c-4b43-ba24-2257927d4ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b090fab-e72c-4b43-ba24-2257927d4ed3
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b090fab-e72c-4b43-ba24-2257927d4ed3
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

{"id":"cnv_f2b7d5c8-7247-45d0-bcde-f99f3a1e0f67","subject":"Across regions","status":"open","region":"eu","participants":["qa-e5b51c3242e8","qa-54212b549cd6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:14.319011753Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-413d86b8-c67a-4422-a07b-892f35bd27a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-413d86b8-c67a-4422-a07b-892f35bd27a7
Content-Type: application/json

--- request body ---
{"handle":"qa-54212b549cd6","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-413d86b8-c67a-4422-a07b-892f35bd27a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0a70a40-69b9-4250-a93f-f37cc03fe3bc"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_f2b7d5c8-7247-45d0-bcde-f99f3a1e0f67
correlation: qa-71037bfb-40f1-4ee2-8b9f-5ee149cb14ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71037bfb-40f1-4ee2-8b9f-5ee149cb14ac
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-71037bfb-40f1-4ee2-8b9f-5ee149cb14ac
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

{"id":"cnv_f2b7d5c8-7247-45d0-bcde-f99f3a1e0f67","subject":"Across regions","status":"open","region":"eu","participants":["qa-e5b51c3242e8","qa-54212b549cd6"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-24T08:59:14.319011753Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d265b0d-7290-4938-a91a-2a70d9fad986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d265b0d-7290-4938-a91a-2a70d9fad986
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d265b0d-7290-4938-a91a-2a70d9fad986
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
correlation: qa-ce68a24f-9a43-47d9-99ce-4562eeb45dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce68a24f-9a43-47d9-99ce-4562eeb45dee
Content-Type: application/json

--- request body ---
{"handle":"qa-54212b549cd6","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce68a24f-9a43-47d9-99ce-4562eeb45dee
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce68a24f-9a43-47d9-99ce-4562eeb45dee"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-244edde1-aa6c-4a74-b9c6-9ad5e58f0b29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244edde1-aa6c-4a74-b9c6-9ad5e58f0b29
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-244edde1-aa6c-4a74-b9c6-9ad5e58f0b29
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
correlation: qa-258c7b3b-08cb-4bb2-8b1f-c3ef2476217e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-258c7b3b-08cb-4bb2-8b1f-c3ef2476217e
Content-Type: application/json

--- request body ---
{"handle":"qa-e5b51c3242e8","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-258c7b3b-08cb-4bb2-8b1f-c3ef2476217e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-258c7b3b-08cb-4bb2-8b1f-c3ef2476217e"}
```
