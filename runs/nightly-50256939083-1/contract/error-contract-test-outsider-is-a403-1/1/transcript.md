# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 426 | `qa-bc82d5b3-0c63-4bc3-b366-062b3b9977a5` |
| 2 | `POST /v1/accounts` | 201 | 66 | `qa-8e8a3421-3fef-47cf-944d-398fcd7142d6` |
| 3 | `POST /v1/accounts` | 201 | 45 | `qa-8bfef328-e1e6-4009-aa1e-c49d3fc9d501` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-e3695106-183a-41d1-8606-b56a16b554ba` |
| 5 | `POST /v1/conversations` | 201 | 43 | `qa-f6b48da8-1f67-4847-b589-5fdadacbcdd5` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-11f150c7-4e68-4f1b-a924-d677604952c2` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-716376d7-d840-42b6-8ba2-12254e5c6075` |
| 8 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-c48d96e0-45a6-42aa-bfec-98744b8baa50` |
| 9 | `POST /v1/auth/token` | 401 | 32 | `qa-5dae83e6-44e9-4537-a409-4604a498bcc0` |
| 10 | `POST /v1/auth/token` | 200 | 20 | `qa-622e438f-c363-480f-a2ff-5160e0bcf8b8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-4b397616-0afa-40bc-ac69-82d241b40210` |
| 12 | `POST /v1/auth/token` | 401 | 29 | `qa-20e0248a-287c-4f1e-9348-6bb4f31170a1` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f75f0b97-1dc7-4999-9ab9-c6a401408c37` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-cc9d1613-b642-4991-8b8b-d1328f809b36` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc82d5b3-0c63-4bc3-b366-062b3b9977a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc82d5b3-0c63-4bc3-b366-062b3b9977a5
Content-Type: application/json

--- request body ---
{"handle":"qa-0c14e86365c2","displayName":"QA 0c14e86365c2","password":"****","region":"eu"}

--- response: 201 in 426 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc82d5b3-0c63-4bc3-b366-062b3b9977a5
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
Location: /v1/accounts/qa-0c14e86365c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc4aae7d-42ea-49ad-9bce-322ec16faf33","handle":"qa-0c14e86365c2","displayName":"QA 0c14e86365c2","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.012430633Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8e8a3421-3fef-47cf-944d-398fcd7142d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e8a3421-3fef-47cf-944d-398fcd7142d6
Content-Type: application/json

--- request body ---
{"handle":"qa-0f2b96da12b1","displayName":"QA 0f2b96da12b1","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e8a3421-3fef-47cf-944d-398fcd7142d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-0f2b96da12b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d757b996-b312-4d01-a4b6-bc2b7e632076","handle":"qa-0f2b96da12b1","displayName":"QA 0f2b96da12b1","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.371993895Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-8bfef328-e1e6-4009-aa1e-c49d3fc9d501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bfef328-e1e6-4009-aa1e-c49d3fc9d501
Content-Type: application/json

--- request body ---
{"handle":"qa-c8793c9d2966","displayName":"QA c8793c9d2966","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bfef328-e1e6-4009-aa1e-c49d3fc9d501
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-c8793c9d2966
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35bc9ee0-4e1e-45cb-9301-07b57bcbbdf4","handle":"qa-c8793c9d2966","displayName":"QA c8793c9d2966","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.424085474Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e3695106-183a-41d1-8606-b56a16b554ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3695106-183a-41d1-8606-b56a16b554ba
Content-Type: application/json

--- request body ---
{"handle":"qa-0c14e86365c2","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3695106-183a-41d1-8606-b56a16b554ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc4aae7d-42ea-49ad-9bce-322ec16faf33"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f6b48da8-1f67-4847-b589-5fdadacbcdd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6b48da8-1f67-4847-b589-5fdadacbcdd5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0f2b96da12b1","subject":"Error contract","message":"Hi"}

--- response: 201 in 43 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6b48da8-1f67-4847-b589-5fdadacbcdd5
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
Location: /v1/conversations/cnv_575a884f-a88e-4c22-8300-4bb9d154e910
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_575a884f-a88e-4c22-8300-4bb9d154e910","subject":"Error contract","status":"open","region":"eu","participants":["qa-0c14e86365c2","qa-0f2b96da12b1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.547723408Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-11f150c7-4e68-4f1b-a924-d677604952c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11f150c7-4e68-4f1b-a924-d677604952c2
Content-Type: application/json

--- request body ---
{"handle":"qa-c8793c9d2966","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-11f150c7-4e68-4f1b-a924-d677604952c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35bc9ee0-4e1e-45cb-9301-07b57bcbbdf4"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_575a884f-a88e-4c22-8300-4bb9d154e910/messages
correlation: qa-716376d7-d840-42b6-8ba2-12254e5c6075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-716376d7-d840-42b6-8ba2-12254e5c6075
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-716376d7-d840-42b6-8ba2-12254e5c6075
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_575a884f-a88e-4c22-8300-4bb9d154e910/messages","correlationId":"qa-716376d7-d840-42b6-8ba2-12254e5c6075"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c48d96e0-45a6-42aa-bfec-98744b8baa50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c48d96e0-45a6-42aa-bfec-98744b8baa50
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c48d96e0-45a6-42aa-bfec-98744b8baa50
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
correlation: qa-5dae83e6-44e9-4537-a409-4604a498bcc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dae83e6-44e9-4537-a409-4604a498bcc0
Content-Type: application/json

--- request body ---
{"handle":"qa-c8793c9d2966","password":"****"}

--- response: 401 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dae83e6-44e9-4537-a409-4604a498bcc0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5dae83e6-44e9-4537-a409-4604a498bcc0"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-622e438f-c363-480f-a2ff-5160e0bcf8b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-622e438f-c363-480f-a2ff-5160e0bcf8b8
Content-Type: application/json

--- request body ---
{"handle":"qa-0f2b96da12b1","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-622e438f-c363-480f-a2ff-5160e0bcf8b8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d757b996-b312-4d01-a4b6-bc2b7e632076"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b397616-0afa-40bc-ac69-82d241b40210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b397616-0afa-40bc-ac69-82d241b40210
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b397616-0afa-40bc-ac69-82d241b40210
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
correlation: qa-20e0248a-287c-4f1e-9348-6bb4f31170a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20e0248a-287c-4f1e-9348-6bb4f31170a1
Content-Type: application/json

--- request body ---
{"handle":"qa-0f2b96da12b1","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20e0248a-287c-4f1e-9348-6bb4f31170a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20e0248a-287c-4f1e-9348-6bb4f31170a1"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f75f0b97-1dc7-4999-9ab9-c6a401408c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f75f0b97-1dc7-4999-9ab9-c6a401408c37
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f75f0b97-1dc7-4999-9ab9-c6a401408c37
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
correlation: qa-cc9d1613-b642-4991-8b8b-d1328f809b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc9d1613-b642-4991-8b8b-d1328f809b36
Content-Type: application/json

--- request body ---
{"handle":"qa-0c14e86365c2","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc9d1613-b642-4991-8b8b-d1328f809b36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc9d1613-b642-4991-8b8b-d1328f809b36"}
```
