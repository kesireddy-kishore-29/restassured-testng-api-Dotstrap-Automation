# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 65 | `qa-1ca6baaa-edff-4051-aa88-c98bdfaf59ba` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-985e44e1-adf0-4d94-b63f-b641711f2fbf` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-c7d38e3d-60a2-4c8a-8c2f-067f0a2fc0a1` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-b46bc089-7bf2-44cb-8b87-a2c16111e632` |
| 5 | `POST /v1/accounts` | 400 | 26 | `qa-9f4cfa41-f890-4003-98ae-dcd8c05dd338` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-4d8ab1e3-88aa-4023-ae36-01edfd3e3a79` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-ec38062f-4edc-47cd-be52-3067e0b7cd1a` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-96d754c6-024e-4ae8-a07f-1c597a20f821` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-4ae3d1e4-54f4-42b3-a956-3f45ade35ebb` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-eef43b4c-f3eb-484f-af75-3ac859cc36fb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ca6baaa-edff-4051-aa88-c98bdfaf59ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ca6baaa-edff-4051-aa88-c98bdfaf59ba
Content-Type: application/json

--- request body ---
{"handle":"qa-f60cbd1dc2fb","displayName":"QA f60cbd1dc2fb","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ca6baaa-edff-4051-aa88-c98bdfaf59ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-f60cbd1dc2fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0888b440-508e-4fe4-a9bf-249e879fe359","handle":"qa-f60cbd1dc2fb","displayName":"QA f60cbd1dc2fb","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.854078419Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-985e44e1-adf0-4d94-b63f-b641711f2fbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-985e44e1-adf0-4d94-b63f-b641711f2fbf
Content-Type: application/json

--- request body ---
{"handle":"qa-be65de5380e2","displayName":"QA be65de5380e2","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-985e44e1-adf0-4d94-b63f-b641711f2fbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Location: /v1/accounts/qa-be65de5380e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb0f96db-f809-453b-bdc5-dc51c979459c","handle":"qa-be65de5380e2","displayName":"QA be65de5380e2","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.932279953Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c7d38e3d-60a2-4c8a-8c2f-067f0a2fc0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7d38e3d-60a2-4c8a-8c2f-067f0a2fc0a1
Content-Type: application/json

--- request body ---
{"handle":"qa-f60cbd1dc2fb","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7d38e3d-60a2-4c8a-8c2f-067f0a2fc0a1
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0888b440-508e-4fe4-a9bf-249e879fe359"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b46bc089-7bf2-44cb-8b87-a2c16111e632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b46bc089-7bf2-44cb-8b87-a2c16111e632
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-be65de5380e2","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b46bc089-7bf2-44cb-8b87-a2c16111e632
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
Location: /v1/conversations/cnv_0a0da7e1-f28d-49f4-b06c-ae31ae86cb53
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0a0da7e1-f28d-49f4-b06c-ae31ae86cb53","subject":"Error contract","status":"open","region":"eu","participants":["qa-f60cbd1dc2fb","qa-be65de5380e2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.050459618Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9f4cfa41-f890-4003-98ae-dcd8c05dd338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f4cfa41-f890-4003-98ae-dcd8c05dd338
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f4cfa41-f890-4003-98ae-dcd8c05dd338
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-9f4cfa41-f890-4003-98ae-dcd8c05dd338"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4d8ab1e3-88aa-4023-ae36-01edfd3e3a79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d8ab1e3-88aa-4023-ae36-01edfd3e3a79
Content-Type: application/json

--- request body ---
{"handle":"qa-be65de5380e2","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d8ab1e3-88aa-4023-ae36-01edfd3e3a79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb0f96db-f809-453b-bdc5-dc51c979459c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec38062f-4edc-47cd-be52-3067e0b7cd1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec38062f-4edc-47cd-be52-3067e0b7cd1a
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec38062f-4edc-47cd-be52-3067e0b7cd1a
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
correlation: qa-96d754c6-024e-4ae8-a07f-1c597a20f821

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96d754c6-024e-4ae8-a07f-1c597a20f821
Content-Type: application/json

--- request body ---
{"handle":"qa-be65de5380e2","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96d754c6-024e-4ae8-a07f-1c597a20f821
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96d754c6-024e-4ae8-a07f-1c597a20f821"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4ae3d1e4-54f4-42b3-a956-3f45ade35ebb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ae3d1e4-54f4-42b3-a956-3f45ade35ebb
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4ae3d1e4-54f4-42b3-a956-3f45ade35ebb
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
correlation: qa-eef43b4c-f3eb-484f-af75-3ac859cc36fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef43b4c-f3eb-484f-af75-3ac859cc36fb
Content-Type: application/json

--- request body ---
{"handle":"qa-f60cbd1dc2fb","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eef43b4c-f3eb-484f-af75-3ac859cc36fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eef43b4c-f3eb-484f-af75-3ac859cc36fb"}
```
