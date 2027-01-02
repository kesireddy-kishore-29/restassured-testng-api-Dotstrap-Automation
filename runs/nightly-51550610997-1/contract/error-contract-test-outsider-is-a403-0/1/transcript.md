# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 481 | `qa-fc89ff39-2b49-4c8c-9b16-49447fe701e6` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-54c74fc3-558a-49cd-acfc-8cf1ef781cef` |
| 3 | `POST /v1/accounts` | 201 | 39 | `qa-90638aaf-496f-4975-a60b-5fee99dd2ba0` |
| 4 | `POST /v1/auth/token` | 200 | 42 | `qa-c7ac1175-e657-49f4-8fa4-c205ea450c34` |
| 5 | `POST /v1/conversations` | 201 | 86 | `qa-7dcd3e8c-2962-426d-a3a8-714993a857be` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-2263551e-4a5d-4786-8fa6-846a6bc5de63` |
| 7 | `GET /v1/conversations/{id}` | 403 | 20 | `qa-b2ebdd88-20de-4f55-884f-8d6ad6aa0876` |
| 8 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-537c3321-9428-4097-ad83-2ff8795bdb0c` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-69b25ce9-ce5b-492b-8cc7-fb0e92f0d074` |
| 10 | `POST /v1/auth/token` | 200 | 50 | `qa-2552415c-87a4-4d0a-a5ff-bb012b1bf4dd` |
| 11 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-ac958442-6ba7-4fe6-9efe-836d1130e0e6` |
| 12 | `POST /v1/auth/token` | 401 | 19 | `qa-f3f05676-25e8-49a1-9570-b836e31d34bb` |
| 13 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-ffeb2e29-edc1-4166-8ac4-9137f188414e` |
| 14 | `POST /v1/auth/token` | 401 | 37 | `qa-93fbab18-8795-476b-ab1d-dbdd6d8d6086` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fc89ff39-2b49-4c8c-9b16-49447fe701e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc89ff39-2b49-4c8c-9b16-49447fe701e6
Content-Type: application/json

--- request body ---
{"handle":"qa-ec5bb4b6de70","displayName":"QA ec5bb4b6de70","password":"****","region":"eu"}

--- response: 201 in 481 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc89ff39-2b49-4c8c-9b16-49447fe701e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-ec5bb4b6de70
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b9b717db-c537-4b9d-b719-1812df7e3812","handle":"qa-ec5bb4b6de70","displayName":"QA ec5bb4b6de70","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.399276473Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-54c74fc3-558a-49cd-acfc-8cf1ef781cef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54c74fc3-558a-49cd-acfc-8cf1ef781cef
Content-Type: application/json

--- request body ---
{"handle":"qa-a6a91f2089f6","displayName":"QA a6a91f2089f6","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-54c74fc3-558a-49cd-acfc-8cf1ef781cef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-a6a91f2089f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16e92d82-85b5-47d9-8f03-4191e4b05552","handle":"qa-a6a91f2089f6","displayName":"QA a6a91f2089f6","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.863675074Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-90638aaf-496f-4975-a60b-5fee99dd2ba0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90638aaf-496f-4975-a60b-5fee99dd2ba0
Content-Type: application/json

--- request body ---
{"handle":"qa-e044ef0cc034","displayName":"QA e044ef0cc034","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-90638aaf-496f-4975-a60b-5fee99dd2ba0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-e044ef0cc034
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ceb14622-4c3e-4501-978f-8d7fda5070a4","handle":"qa-e044ef0cc034","displayName":"QA e044ef0cc034","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.935798019Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-c7ac1175-e657-49f4-8fa4-c205ea450c34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ac1175-e657-49f4-8fa4-c205ea450c34
Content-Type: application/json

--- request body ---
{"handle":"qa-ec5bb4b6de70","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7ac1175-e657-49f4-8fa4-c205ea450c34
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b9b717db-c537-4b9d-b719-1812df7e3812"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7dcd3e8c-2962-426d-a3a8-714993a857be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dcd3e8c-2962-426d-a3a8-714993a857be
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a6a91f2089f6","subject":"Error contract","message":"Hi"}

--- response: 201 in 86 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dcd3e8c-2962-426d-a3a8-714993a857be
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
Location: /v1/conversations/cnv_db6459dc-55cf-471d-861d-2960ab67b069
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_db6459dc-55cf-471d-861d-2960ab67b069","subject":"Error contract","status":"open","region":"eu","participants":["qa-ec5bb4b6de70","qa-a6a91f2089f6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094155080Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2263551e-4a5d-4786-8fa6-846a6bc5de63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2263551e-4a5d-4786-8fa6-846a6bc5de63
Content-Type: application/json

--- request body ---
{"handle":"qa-e044ef0cc034","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2263551e-4a5d-4786-8fa6-846a6bc5de63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceb14622-4c3e-4501-978f-8d7fda5070a4"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_db6459dc-55cf-471d-861d-2960ab67b069
correlation: qa-b2ebdd88-20de-4f55-884f-8d6ad6aa0876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2ebdd88-20de-4f55-884f-8d6ad6aa0876
Content-Type: application/json

--- response: 403 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2ebdd88-20de-4f55-884f-8d6ad6aa0876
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_db6459dc-55cf-471d-861d-2960ab67b069","correlationId":"qa-b2ebdd88-20de-4f55-884f-8d6ad6aa0876"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-537c3321-9428-4097-ad83-2ff8795bdb0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-537c3321-9428-4097-ad83-2ff8795bdb0c
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-537c3321-9428-4097-ad83-2ff8795bdb0c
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
correlation: qa-69b25ce9-ce5b-492b-8cc7-fb0e92f0d074

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69b25ce9-ce5b-492b-8cc7-fb0e92f0d074
Content-Type: application/json

--- request body ---
{"handle":"qa-e044ef0cc034","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69b25ce9-ce5b-492b-8cc7-fb0e92f0d074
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69b25ce9-ce5b-492b-8cc7-fb0e92f0d074"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2552415c-87a4-4d0a-a5ff-bb012b1bf4dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2552415c-87a4-4d0a-a5ff-bb012b1bf4dd
Content-Type: application/json

--- request body ---
{"handle":"qa-a6a91f2089f6","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2552415c-87a4-4d0a-a5ff-bb012b1bf4dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16e92d82-85b5-47d9-8f03-4191e4b05552"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac958442-6ba7-4fe6-9efe-836d1130e0e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac958442-6ba7-4fe6-9efe-836d1130e0e6
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac958442-6ba7-4fe6-9efe-836d1130e0e6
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
correlation: qa-f3f05676-25e8-49a1-9570-b836e31d34bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3f05676-25e8-49a1-9570-b836e31d34bb
Content-Type: application/json

--- request body ---
{"handle":"qa-a6a91f2089f6","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3f05676-25e8-49a1-9570-b836e31d34bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3f05676-25e8-49a1-9570-b836e31d34bb"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffeb2e29-edc1-4166-8ac4-9137f188414e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffeb2e29-edc1-4166-8ac4-9137f188414e
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffeb2e29-edc1-4166-8ac4-9137f188414e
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
correlation: qa-93fbab18-8795-476b-ab1d-dbdd6d8d6086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93fbab18-8795-476b-ab1d-dbdd6d8d6086
Content-Type: application/json

--- request body ---
{"handle":"qa-ec5bb4b6de70","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93fbab18-8795-476b-ab1d-dbdd6d8d6086
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-93fbab18-8795-476b-ab1d-dbdd6d8d6086"}
```
