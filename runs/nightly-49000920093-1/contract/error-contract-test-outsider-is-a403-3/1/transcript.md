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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-b478be2a-285e-4a92-bec1-f9b98fac90dd` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-c2200ca4-08fb-4ebf-962f-7dba1ff4fcb0` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-62fa6bba-643e-4655-b66b-70183d373ae7` |
| 4 | `POST /v1/auth/token` | 200 | 7 | `qa-d7f396b5-a813-4654-8efc-c08a2bfa35ca` |
| 5 | `POST /v1/conversations` | 201 | 13 | `qa-b2c40595-d864-4033-9c64-677d3db52448` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-e94782c7-4bec-4097-82bc-a5a986f13cd1` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 4 | `qa-74aa50fa-4711-4737-b0ed-55b9fd98862f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-1847928f-3c2e-441b-a3dc-20c339395b06` |
| 9 | `POST /v1/auth/token` | 401 | 48 | `qa-f3bc6659-4c1d-4584-9a53-df64958ec65c` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-74c78bc1-763f-4762-8ce3-290760b7b93b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-f08c2a47-ef06-4c69-a2a4-9c8db0ef5721` |
| 12 | `POST /v1/auth/token` | 401 | 53 | `qa-724cb396-553a-4e65-bda7-2e3aa9318359` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-d0df3cbc-a5bf-4fec-a22d-7094c4c055ec` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-ca98161e-d886-4027-a31c-c215427277ee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b478be2a-285e-4a92-bec1-f9b98fac90dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b478be2a-285e-4a92-bec1-f9b98fac90dd
Content-Type: application/json

--- request body ---
{"handle":"qa-b8d85c25c3a6","displayName":"QA b8d85c25c3a6","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b478be2a-285e-4a92-bec1-f9b98fac90dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Location: /v1/accounts/qa-b8d85c25c3a6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_26f4e54d-bfb8-4226-9bde-0987a5e7b9c4","handle":"qa-b8d85c25c3a6","displayName":"QA b8d85c25c3a6","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.725246476Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c2200ca4-08fb-4ebf-962f-7dba1ff4fcb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2200ca4-08fb-4ebf-962f-7dba1ff4fcb0
Content-Type: application/json

--- request body ---
{"handle":"qa-317ae7b9461d","displayName":"QA 317ae7b9461d","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2200ca4-08fb-4ebf-962f-7dba1ff4fcb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Location: /v1/accounts/qa-317ae7b9461d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d3a2e93-ef40-48a6-b83e-79a82fb14e71","handle":"qa-317ae7b9461d","displayName":"QA 317ae7b9461d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.788134249Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-62fa6bba-643e-4655-b66b-70183d373ae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62fa6bba-643e-4655-b66b-70183d373ae7
Content-Type: application/json

--- request body ---
{"handle":"qa-f8b67e19dada","displayName":"QA f8b67e19dada","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-62fa6bba-643e-4655-b66b-70183d373ae7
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
Location: /v1/accounts/qa-f8b67e19dada
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3266339-5262-4b43-b1a8-86754c9d03eb","handle":"qa-f8b67e19dada","displayName":"QA f8b67e19dada","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.845947825Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d7f396b5-a813-4654-8efc-c08a2bfa35ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7f396b5-a813-4654-8efc-c08a2bfa35ca
Content-Type: application/json

--- request body ---
{"handle":"qa-b8d85c25c3a6","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7f396b5-a813-4654-8efc-c08a2bfa35ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26f4e54d-bfb8-4226-9bde-0987a5e7b9c4"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b2c40595-d864-4033-9c64-677d3db52448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2c40595-d864-4033-9c64-677d3db52448
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-317ae7b9461d","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2c40595-d864-4033-9c64-677d3db52448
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
Location: /v1/conversations/cnv_ea1d73ef-3ad4-4f4e-bb59-cc3bd7dfc643
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ea1d73ef-3ad4-4f4e-bb59-cc3bd7dfc643","subject":"Error contract","status":"open","region":"eu","participants":["qa-b8d85c25c3a6","qa-317ae7b9461d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.884146706Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e94782c7-4bec-4097-82bc-a5a986f13cd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e94782c7-4bec-4097-82bc-a5a986f13cd1
Content-Type: application/json

--- request body ---
{"handle":"qa-f8b67e19dada","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e94782c7-4bec-4097-82bc-a5a986f13cd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3266339-5262-4b43-b1a8-86754c9d03eb"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ea1d73ef-3ad4-4f4e-bb59-cc3bd7dfc643/read
correlation: qa-74aa50fa-4711-4737-b0ed-55b9fd98862f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74aa50fa-4711-4737-b0ed-55b9fd98862f
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74aa50fa-4711-4737-b0ed-55b9fd98862f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ea1d73ef-3ad4-4f4e-bb59-cc3bd7dfc643/read","correlationId":"qa-74aa50fa-4711-4737-b0ed-55b9fd98862f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1847928f-3c2e-441b-a3dc-20c339395b06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1847928f-3c2e-441b-a3dc-20c339395b06
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1847928f-3c2e-441b-a3dc-20c339395b06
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
correlation: qa-f3bc6659-4c1d-4584-9a53-df64958ec65c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3bc6659-4c1d-4584-9a53-df64958ec65c
Content-Type: application/json

--- request body ---
{"handle":"qa-f8b67e19dada","password":"****"}

--- response: 401 in 48 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3bc6659-4c1d-4584-9a53-df64958ec65c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3bc6659-4c1d-4584-9a53-df64958ec65c"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-74c78bc1-763f-4762-8ce3-290760b7b93b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74c78bc1-763f-4762-8ce3-290760b7b93b
Content-Type: application/json

--- request body ---
{"handle":"qa-317ae7b9461d","password":"****"}

--- response: 200 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-74c78bc1-763f-4762-8ce3-290760b7b93b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d3a2e93-ef40-48a6-b83e-79a82fb14e71"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f08c2a47-ef06-4c69-a2a4-9c8db0ef5721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f08c2a47-ef06-4c69-a2a4-9c8db0ef5721
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f08c2a47-ef06-4c69-a2a4-9c8db0ef5721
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
correlation: qa-724cb396-553a-4e65-bda7-2e3aa9318359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-724cb396-553a-4e65-bda7-2e3aa9318359
Content-Type: application/json

--- request body ---
{"handle":"qa-317ae7b9461d","password":"****"}

--- response: 401 in 53 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-724cb396-553a-4e65-bda7-2e3aa9318359
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-724cb396-553a-4e65-bda7-2e3aa9318359"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d0df3cbc-a5bf-4fec-a22d-7094c4c055ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0df3cbc-a5bf-4fec-a22d-7094c4c055ec
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d0df3cbc-a5bf-4fec-a22d-7094c4c055ec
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
correlation: qa-ca98161e-d886-4027-a31c-c215427277ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca98161e-d886-4027-a31c-c215427277ee
Content-Type: application/json

--- request body ---
{"handle":"qa-b8d85c25c3a6","password":"****"}

--- response: 401 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca98161e-d886-4027-a31c-c215427277ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ca98161e-d886-4027-a31c-c215427277ee"}
```
