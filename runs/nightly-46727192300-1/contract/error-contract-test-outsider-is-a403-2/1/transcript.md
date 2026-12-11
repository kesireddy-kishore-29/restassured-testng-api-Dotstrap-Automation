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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-50990408-5380-4d2c-92bd-98f0a1327eb3` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-577fe811-0403-451b-8326-87ed4feecc06` |
| 3 | `POST /v1/accounts` | 201 | 46 | `qa-f613c92d-3359-40ea-bb72-bc4bec08426c` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-cfbf6fbb-5cc4-49ad-9e2d-f004f692e68d` |
| 5 | `POST /v1/conversations` | 201 | 28 | `qa-3ea49860-0f4e-4ae4-9c51-5a973852ae38` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-1375a03a-bdb8-4af7-b64e-0832fe1064ec` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 11 | `qa-df061cac-5a57-428b-8bb6-97339a539033` |
| 8 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-4fec1983-bc2b-4230-8a0b-96455edfceb0` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-f1496150-22ae-44b5-8791-1ebce01c1cc2` |
| 10 | `POST /v1/auth/token` | 200 | 61 | `qa-40ddaf83-3aaa-4f5e-b942-0c0a27bc57a8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 53 | `qa-250d08c4-2ea2-4dee-8ded-a5af8da73702` |
| 12 | `POST /v1/auth/token` | 401 | 47 | `qa-0ae22d82-95a1-4da9-b338-75909b9c0a57` |
| 13 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-8ebbbb2f-47ed-45e1-acc4-c4bd02c4451d` |
| 14 | `POST /v1/auth/token` | 401 | 25 | `qa-43fe9717-f10f-4df9-8bad-7e51d7453157` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-50990408-5380-4d2c-92bd-98f0a1327eb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50990408-5380-4d2c-92bd-98f0a1327eb3
Content-Type: application/json

--- request body ---
{"handle":"qa-8d8f51b5ef06","displayName":"QA 8d8f51b5ef06","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-50990408-5380-4d2c-92bd-98f0a1327eb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Location: /v1/accounts/qa-8d8f51b5ef06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_addcaa46-6093-4091-b122-06d9d5e29ad6","handle":"qa-8d8f51b5ef06","displayName":"QA 8d8f51b5ef06","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.124144811Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-577fe811-0403-451b-8326-87ed4feecc06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-577fe811-0403-451b-8326-87ed4feecc06
Content-Type: application/json

--- request body ---
{"handle":"qa-2a0deb62ae4a","displayName":"QA 2a0deb62ae4a","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-577fe811-0403-451b-8326-87ed4feecc06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Location: /v1/accounts/qa-2a0deb62ae4a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9af1767e-c329-442e-9b51-55aa76c7bdf1","handle":"qa-2a0deb62ae4a","displayName":"QA 2a0deb62ae4a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.193632904Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f613c92d-3359-40ea-bb72-bc4bec08426c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f613c92d-3359-40ea-bb72-bc4bec08426c
Content-Type: application/json

--- request body ---
{"handle":"qa-08894ecfae36","displayName":"QA 08894ecfae36","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-f613c92d-3359-40ea-bb72-bc4bec08426c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Location: /v1/accounts/qa-08894ecfae36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d113735-4848-4b0d-95c0-941e8ba9fb13","handle":"qa-08894ecfae36","displayName":"QA 08894ecfae36","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.264422006Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-cfbf6fbb-5cc4-49ad-9e2d-f004f692e68d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfbf6fbb-5cc4-49ad-9e2d-f004f692e68d
Content-Type: application/json

--- request body ---
{"handle":"qa-8d8f51b5ef06","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfbf6fbb-5cc4-49ad-9e2d-f004f692e68d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_addcaa46-6093-4091-b122-06d9d5e29ad6"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3ea49860-0f4e-4ae4-9c51-5a973852ae38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ea49860-0f4e-4ae4-9c51-5a973852ae38
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a0deb62ae4a","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ea49860-0f4e-4ae4-9c51-5a973852ae38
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
Location: /v1/conversations/cnv_249c5cc7-b286-4140-9b98-335098eafcfd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_249c5cc7-b286-4140-9b98-335098eafcfd","subject":"Error contract","status":"open","region":"eu","participants":["qa-8d8f51b5ef06","qa-2a0deb62ae4a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.328745985Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1375a03a-bdb8-4af7-b64e-0832fe1064ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1375a03a-bdb8-4af7-b64e-0832fe1064ec
Content-Type: application/json

--- request body ---
{"handle":"qa-08894ecfae36","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1375a03a-bdb8-4af7-b64e-0832fe1064ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d113735-4848-4b0d-95c0-941e8ba9fb13"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_249c5cc7-b286-4140-9b98-335098eafcfd/messages
correlation: qa-df061cac-5a57-428b-8bb6-97339a539033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df061cac-5a57-428b-8bb6-97339a539033
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df061cac-5a57-428b-8bb6-97339a539033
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_249c5cc7-b286-4140-9b98-335098eafcfd/messages","correlationId":"qa-df061cac-5a57-428b-8bb6-97339a539033"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4fec1983-bc2b-4230-8a0b-96455edfceb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fec1983-bc2b-4230-8a0b-96455edfceb0
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4fec1983-bc2b-4230-8a0b-96455edfceb0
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-f1496150-22ae-44b5-8791-1ebce01c1cc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1496150-22ae-44b5-8791-1ebce01c1cc2
Content-Type: application/json

--- request body ---
{"handle":"qa-08894ecfae36","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1496150-22ae-44b5-8791-1ebce01c1cc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1496150-22ae-44b5-8791-1ebce01c1cc2"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-40ddaf83-3aaa-4f5e-b942-0c0a27bc57a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40ddaf83-3aaa-4f5e-b942-0c0a27bc57a8
Content-Type: application/json

--- request body ---
{"handle":"qa-2a0deb62ae4a","password":"****"}

--- response: 200 in 61 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-40ddaf83-3aaa-4f5e-b942-0c0a27bc57a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9af1767e-c329-442e-9b51-55aa76c7bdf1"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-250d08c4-2ea2-4dee-8ded-a5af8da73702

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-250d08c4-2ea2-4dee-8ded-a5af8da73702
Content-Type: application/json

--- response: 204 in 53 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-250d08c4-2ea2-4dee-8ded-a5af8da73702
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
correlation: qa-0ae22d82-95a1-4da9-b338-75909b9c0a57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ae22d82-95a1-4da9-b338-75909b9c0a57
Content-Type: application/json

--- request body ---
{"handle":"qa-2a0deb62ae4a","password":"****"}

--- response: 401 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ae22d82-95a1-4da9-b338-75909b9c0a57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ae22d82-95a1-4da9-b338-75909b9c0a57"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ebbbb2f-47ed-45e1-acc4-c4bd02c4451d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ebbbb2f-47ed-45e1-acc4-c4bd02c4451d
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ebbbb2f-47ed-45e1-acc4-c4bd02c4451d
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
correlation: qa-43fe9717-f10f-4df9-8bad-7e51d7453157

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43fe9717-f10f-4df9-8bad-7e51d7453157
Content-Type: application/json

--- request body ---
{"handle":"qa-8d8f51b5ef06","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43fe9717-f10f-4df9-8bad-7e51d7453157
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-43fe9717-f10f-4df9-8bad-7e51d7453157"}
```
