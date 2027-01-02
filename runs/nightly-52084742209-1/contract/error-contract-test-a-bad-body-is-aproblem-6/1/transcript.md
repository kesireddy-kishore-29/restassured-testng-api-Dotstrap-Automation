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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-c6e6aa46-7cb6-46dc-8b4c-d88f4388f799` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-3c4d9390-4400-4ba1-94f5-ada3165f9054` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-36cc4596-8ab3-4539-9ffa-a6cd6b7d589d` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-8fadac31-f56a-4d4a-a17b-1b1a969c6cbc` |
| 5 | `PATCH /v1/accounts/me` | 400 | 26 | `qa-458db81a-2635-41ae-8e27-a070d090c1cf` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-375eba24-847e-4af3-acad-04bd6419f62f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-435aa48d-041b-4e22-bd47-468e6599f632` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-40b75dc3-c3f8-4e18-ac8b-82aad67916bc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-c7108a97-961d-41b4-bdf1-8c45fed87486` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-fbc4d39f-3114-44e9-8d53-416372d9e670` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c6e6aa46-7cb6-46dc-8b4c-d88f4388f799

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6e6aa46-7cb6-46dc-8b4c-d88f4388f799
Content-Type: application/json

--- request body ---
{"handle":"qa-a8592a3e2927","displayName":"QA a8592a3e2927","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6e6aa46-7cb6-46dc-8b4c-d88f4388f799
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 9
Location: /v1/accounts/qa-a8592a3e2927
X-Served-Region: eu
Content-Length: 181

{"id":"acc_90c758a8-b822-4b02-a693-5c27e1ae14d7","handle":"qa-a8592a3e2927","displayName":"QA a8592a3e2927","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.485924673Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c4d9390-4400-4ba1-94f5-ada3165f9054

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c4d9390-4400-4ba1-94f5-ada3165f9054
Content-Type: application/json

--- request body ---
{"handle":"qa-fd747b422f16","displayName":"QA fd747b422f16","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c4d9390-4400-4ba1-94f5-ada3165f9054
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 9
Location: /v1/accounts/qa-fd747b422f16
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dbe82e15-798b-4ade-a47f-6dfe2e6fc7fa","handle":"qa-fd747b422f16","displayName":"QA fd747b422f16","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.522374546Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36cc4596-8ab3-4539-9ffa-a6cd6b7d589d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36cc4596-8ab3-4539-9ffa-a6cd6b7d589d
Content-Type: application/json

--- request body ---
{"handle":"qa-a8592a3e2927","password":"****"}

--- response: 200 in 39 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-36cc4596-8ab3-4539-9ffa-a6cd6b7d589d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_90c758a8-b822-4b02-a693-5c27e1ae14d7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8fadac31-f56a-4d4a-a17b-1b1a969c6cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fadac31-f56a-4d4a-a17b-1b1a969c6cbc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fd747b422f16","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fadac31-f56a-4d4a-a17b-1b1a969c6cbc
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
Location: /v1/conversations/cnv_3b507bbe-6a9a-4684-9f85-1b92ebb9860f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3b507bbe-6a9a-4684-9f85-1b92ebb9860f","subject":"Error contract","status":"open","region":"eu","participants":["qa-a8592a3e2927","qa-fd747b422f16"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.605361806Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-458db81a-2635-41ae-8e27-a070d090c1cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-458db81a-2635-41ae-8e27-a070d090c1cf
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-458db81a-2635-41ae-8e27-a070d090c1cf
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-458db81a-2635-41ae-8e27-a070d090c1cf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-375eba24-847e-4af3-acad-04bd6419f62f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-375eba24-847e-4af3-acad-04bd6419f62f
Content-Type: application/json

--- request body ---
{"handle":"qa-fd747b422f16","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-375eba24-847e-4af3-acad-04bd6419f62f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dbe82e15-798b-4ade-a47f-6dfe2e6fc7fa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-435aa48d-041b-4e22-bd47-468e6599f632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435aa48d-041b-4e22-bd47-468e6599f632
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-435aa48d-041b-4e22-bd47-468e6599f632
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
correlation: qa-40b75dc3-c3f8-4e18-ac8b-82aad67916bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40b75dc3-c3f8-4e18-ac8b-82aad67916bc
Content-Type: application/json

--- request body ---
{"handle":"qa-fd747b422f16","password":"****"}

--- response: 401 in 40 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40b75dc3-c3f8-4e18-ac8b-82aad67916bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40b75dc3-c3f8-4e18-ac8b-82aad67916bc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7108a97-961d-41b4-bdf1-8c45fed87486

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7108a97-961d-41b4-bdf1-8c45fed87486
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7108a97-961d-41b4-bdf1-8c45fed87486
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
correlation: qa-fbc4d39f-3114-44e9-8d53-416372d9e670

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbc4d39f-3114-44e9-8d53-416372d9e670
Content-Type: application/json

--- request body ---
{"handle":"qa-a8592a3e2927","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbc4d39f-3114-44e9-8d53-416372d9e670
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbc4d39f-3114-44e9-8d53-416372d9e670"}
```
