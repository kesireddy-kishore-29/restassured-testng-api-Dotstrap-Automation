# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-5deafa4b-cf0b-4e9e-a034-75963040abbe` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-4a037c33-6f0c-49fe-9a7c-38622c4e75d2` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-bc5c2ec9-c7ae-4777-aeaa-5257573ad241` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-a195858f-1500-49ff-ba55-6cca036aa2db` |
| 5 | `POST /v1/auth/token` | 503 | 39 | `qa-080a292a-cc24-4218-8ea8-f530509a745a` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-3c913dc5-0a3e-494a-b63a-6e57f3592546` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-891f97aa-279a-4a32-9a2a-ef1a18a05214` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-f2f5dd42-5b29-4c1d-87ea-f928cb9cfa53` |
| 9 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-f5bac4f3-9a57-4dc4-82c4-66275491dabb` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-0b81ab67-2074-4348-b75d-6f0f965767a3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5deafa4b-cf0b-4e9e-a034-75963040abbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5deafa4b-cf0b-4e9e-a034-75963040abbe
Content-Type: application/json

--- request body ---
{"handle":"qa-1712c893937d","displayName":"QA 1712c893937d","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5deafa4b-cf0b-4e9e-a034-75963040abbe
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
Location: /v1/accounts/qa-1712c893937d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9967d99c-d35a-4c02-8b34-46c5146243ff","handle":"qa-1712c893937d","displayName":"QA 1712c893937d","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.282794596Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4a037c33-6f0c-49fe-9a7c-38622c4e75d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a037c33-6f0c-49fe-9a7c-38622c4e75d2
Content-Type: application/json

--- request body ---
{"handle":"qa-917026264dc6","displayName":"QA 917026264dc6","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a037c33-6f0c-49fe-9a7c-38622c4e75d2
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
Location: /v1/accounts/qa-917026264dc6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2ce9e6f4-ffe9-4352-9b21-1cb05b25ab9a","handle":"qa-917026264dc6","displayName":"QA 917026264dc6","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.319957335Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bc5c2ec9-c7ae-4777-aeaa-5257573ad241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc5c2ec9-c7ae-4777-aeaa-5257573ad241
Content-Type: application/json

--- request body ---
{"handle":"qa-1712c893937d","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc5c2ec9-c7ae-4777-aeaa-5257573ad241
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9967d99c-d35a-4c02-8b34-46c5146243ff"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a195858f-1500-49ff-ba55-6cca036aa2db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a195858f-1500-49ff-ba55-6cca036aa2db
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-917026264dc6","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-a195858f-1500-49ff-ba55-6cca036aa2db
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
Location: /v1/conversations/cnv_8bdae602-b027-4255-93ab-2c7f7b08d0ca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8bdae602-b027-4255-93ab-2c7f7b08d0ca","subject":"Error contract","status":"open","region":"eu","participants":["qa-1712c893937d","qa-917026264dc6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.417630658Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-080a292a-cc24-4218-8ea8-f530509a745a

--- request headers ---
Accept: application/json
X-Fault-Key: 23ef5ff9-e990-4e0e-a658-cf7443d9ceca
X-Fault: unavailable-once
X-Correlation-Id: qa-080a292a-cc24-4218-8ea8-f530509a745a
Content-Type: application/json

--- request body ---
{"handle":"qa-1712c893937d","password":"****"}

--- response: 503 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-080a292a-cc24-4218-8ea8-f530509a745a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-080a292a-cc24-4218-8ea8-f530509a745a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3c913dc5-0a3e-494a-b63a-6e57f3592546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c913dc5-0a3e-494a-b63a-6e57f3592546
Content-Type: application/json

--- request body ---
{"handle":"qa-917026264dc6","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c913dc5-0a3e-494a-b63a-6e57f3592546
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2ce9e6f4-ffe9-4352-9b21-1cb05b25ab9a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-891f97aa-279a-4a32-9a2a-ef1a18a05214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-891f97aa-279a-4a32-9a2a-ef1a18a05214
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-891f97aa-279a-4a32-9a2a-ef1a18a05214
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
correlation: qa-f2f5dd42-5b29-4c1d-87ea-f928cb9cfa53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2f5dd42-5b29-4c1d-87ea-f928cb9cfa53
Content-Type: application/json

--- request body ---
{"handle":"qa-917026264dc6","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2f5dd42-5b29-4c1d-87ea-f928cb9cfa53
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2f5dd42-5b29-4c1d-87ea-f928cb9cfa53"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5bac4f3-9a57-4dc4-82c4-66275491dabb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5bac4f3-9a57-4dc4-82c4-66275491dabb
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5bac4f3-9a57-4dc4-82c4-66275491dabb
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0b81ab67-2074-4348-b75d-6f0f965767a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b81ab67-2074-4348-b75d-6f0f965767a3
Content-Type: application/json

--- request body ---
{"handle":"qa-1712c893937d","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b81ab67-2074-4348-b75d-6f0f965767a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b81ab67-2074-4348-b75d-6f0f965767a3"}
```
