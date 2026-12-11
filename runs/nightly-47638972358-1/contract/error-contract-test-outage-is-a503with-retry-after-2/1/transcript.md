# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-f7cd8ae1-193d-4662-a09f-65ce7edf7253` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-497d465a-1513-4af8-adc4-cf6164d4d898` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-7ec12555-7525-49ba-83f0-89570bfb361a` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-f2b81b33-34e9-450b-b183-4ba19e86b731` |
| 5 | `GET /v1/accounts/me` | 503 | 7 | `qa-dcf60aba-cc49-4f56-ab33-2f0bef82124e` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-e7b885d9-fd52-41d2-89a4-c9803803fc53` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a958e4a5-fdd1-4fef-80d5-86dbe2dec3a0` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-e2b1eed8-45d0-4ea8-bb21-f8a42f4fc03c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-5b570fdb-6a8c-4a7c-a1be-dc17b57526e5` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-3ad9967c-113d-4648-80f7-0db2f124cee9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f7cd8ae1-193d-4662-a09f-65ce7edf7253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7cd8ae1-193d-4662-a09f-65ce7edf7253
Content-Type: application/json

--- request body ---
{"handle":"qa-8e5145b90143","displayName":"QA 8e5145b90143","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7cd8ae1-193d-4662-a09f-65ce7edf7253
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
Location: /v1/accounts/qa-8e5145b90143
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2d85fbfb-8b92-4c8f-a86e-33624bb87edf","handle":"qa-8e5145b90143","displayName":"QA 8e5145b90143","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.978638356Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-497d465a-1513-4af8-adc4-cf6164d4d898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-497d465a-1513-4af8-adc4-cf6164d4d898
Content-Type: application/json

--- request body ---
{"handle":"qa-c4c89e35981e","displayName":"QA c4c89e35981e","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-497d465a-1513-4af8-adc4-cf6164d4d898
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-c4c89e35981e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_87fa2f42-1673-466b-a7f9-5d307a226143","handle":"qa-c4c89e35981e","displayName":"QA c4c89e35981e","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.014431161Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7ec12555-7525-49ba-83f0-89570bfb361a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ec12555-7525-49ba-83f0-89570bfb361a
Content-Type: application/json

--- request body ---
{"handle":"qa-8e5145b90143","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ec12555-7525-49ba-83f0-89570bfb361a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2d85fbfb-8b92-4c8f-a86e-33624bb87edf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f2b81b33-34e9-450b-b183-4ba19e86b731

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2b81b33-34e9-450b-b183-4ba19e86b731
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c4c89e35981e","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2b81b33-34e9-450b-b183-4ba19e86b731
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
Location: /v1/conversations/cnv_f6da6947-239c-423f-93e6-5debcab71163
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f6da6947-239c-423f-93e6-5debcab71163","subject":"Error contract","status":"open","region":"eu","participants":["qa-8e5145b90143","qa-c4c89e35981e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.095086520Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcf60aba-cc49-4f56-ab33-2f0bef82124e

--- request headers ---
Accept: application/json
X-Fault-Key: 898e0481-8022-42f5-80f9-b8037e3962c8
X-Fault: unavailable-once
X-Correlation-Id: qa-dcf60aba-cc49-4f56-ab33-2f0bef82124e
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcf60aba-cc49-4f56-ab33-2f0bef82124e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-dcf60aba-cc49-4f56-ab33-2f0bef82124e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e7b885d9-fd52-41d2-89a4-c9803803fc53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b885d9-fd52-41d2-89a4-c9803803fc53
Content-Type: application/json

--- request body ---
{"handle":"qa-c4c89e35981e","password":"****"}

--- response: 200 in 45 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7b885d9-fd52-41d2-89a4-c9803803fc53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_87fa2f42-1673-466b-a7f9-5d307a226143"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a958e4a5-fdd1-4fef-80d5-86dbe2dec3a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a958e4a5-fdd1-4fef-80d5-86dbe2dec3a0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a958e4a5-fdd1-4fef-80d5-86dbe2dec3a0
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
correlation: qa-e2b1eed8-45d0-4ea8-bb21-f8a42f4fc03c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2b1eed8-45d0-4ea8-bb21-f8a42f4fc03c
Content-Type: application/json

--- request body ---
{"handle":"qa-c4c89e35981e","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2b1eed8-45d0-4ea8-bb21-f8a42f4fc03c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2b1eed8-45d0-4ea8-bb21-f8a42f4fc03c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b570fdb-6a8c-4a7c-a1be-dc17b57526e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b570fdb-6a8c-4a7c-a1be-dc17b57526e5
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b570fdb-6a8c-4a7c-a1be-dc17b57526e5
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
correlation: qa-3ad9967c-113d-4648-80f7-0db2f124cee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ad9967c-113d-4648-80f7-0db2f124cee9
Content-Type: application/json

--- request body ---
{"handle":"qa-8e5145b90143","password":"****"}

--- response: 401 in 34 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ad9967c-113d-4648-80f7-0db2f124cee9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ad9967c-113d-4648-80f7-0db2f124cee9"}
```
