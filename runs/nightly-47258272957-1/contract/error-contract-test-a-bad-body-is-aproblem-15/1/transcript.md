# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-bfa6a935-41f5-48ad-a9f3-4a9b28828e8f` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-2a7b6282-eafa-49da-bd17-75b4e9857fba` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-f8535774-581c-411e-baf9-1f988ba3a325` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-b64f53c8-a975-4f8a-8354-6c408233aeee` |
| 5 | `POST /v1/credits/purchases` | 400 | 12 | `qa-3fca59c6-5ded-4493-96de-720c15f9704a` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-4eecf080-ebd8-4f2c-9383-821576e35abf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-7b2f27f1-c06e-472c-a785-1aa7da84c245` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-5c8d35ed-e494-4bfe-8ddf-2ed5afe49636` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-287d2f79-08fd-4b06-980e-0f6010678819` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-6249d785-b364-401c-801e-a9403969fe4c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bfa6a935-41f5-48ad-a9f3-4a9b28828e8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa6a935-41f5-48ad-a9f3-4a9b28828e8f
Content-Type: application/json

--- request body ---
{"handle":"qa-60bc1df0663a","displayName":"QA 60bc1df0663a","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfa6a935-41f5-48ad-a9f3-4a9b28828e8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-60bc1df0663a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aae52937-20d4-4ac0-acf5-385f894a4485","handle":"qa-60bc1df0663a","displayName":"QA 60bc1df0663a","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.999165089Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2a7b6282-eafa-49da-bd17-75b4e9857fba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a7b6282-eafa-49da-bd17-75b4e9857fba
Content-Type: application/json

--- request body ---
{"handle":"qa-86d3ebc13be6","displayName":"QA 86d3ebc13be6","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a7b6282-eafa-49da-bd17-75b4e9857fba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Location: /v1/accounts/qa-86d3ebc13be6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2079a1e0-db89-4823-afef-44d1edc89d23","handle":"qa-86d3ebc13be6","displayName":"QA 86d3ebc13be6","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.049661932Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f8535774-581c-411e-baf9-1f988ba3a325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8535774-581c-411e-baf9-1f988ba3a325
Content-Type: application/json

--- request body ---
{"handle":"qa-60bc1df0663a","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8535774-581c-411e-baf9-1f988ba3a325
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aae52937-20d4-4ac0-acf5-385f894a4485"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b64f53c8-a975-4f8a-8354-6c408233aeee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b64f53c8-a975-4f8a-8354-6c408233aeee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-86d3ebc13be6","subject":"Error contract","message":"Hi"}

--- response: 201 in 50 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b64f53c8-a975-4f8a-8354-6c408233aeee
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
Location: /v1/conversations/cnv_d04ddae5-1534-467e-a188-2c2c12196a0e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d04ddae5-1534-467e-a188-2c2c12196a0e","subject":"Error contract","status":"open","region":"eu","participants":["qa-60bc1df0663a","qa-86d3ebc13be6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.163923407Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3fca59c6-5ded-4493-96de-720c15f9704a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e7c6bc1e15034d508359c72087a4463c
X-Correlation-Id: qa-3fca59c6-5ded-4493-96de-720c15f9704a
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3fca59c6-5ded-4493-96de-720c15f9704a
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-3fca59c6-5ded-4493-96de-720c15f9704a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4eecf080-ebd8-4f2c-9383-821576e35abf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eecf080-ebd8-4f2c-9383-821576e35abf
Content-Type: application/json

--- request body ---
{"handle":"qa-86d3ebc13be6","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-4eecf080-ebd8-4f2c-9383-821576e35abf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2079a1e0-db89-4823-afef-44d1edc89d23"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b2f27f1-c06e-472c-a785-1aa7da84c245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b2f27f1-c06e-472c-a785-1aa7da84c245
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b2f27f1-c06e-472c-a785-1aa7da84c245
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
correlation: qa-5c8d35ed-e494-4bfe-8ddf-2ed5afe49636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c8d35ed-e494-4bfe-8ddf-2ed5afe49636
Content-Type: application/json

--- request body ---
{"handle":"qa-86d3ebc13be6","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c8d35ed-e494-4bfe-8ddf-2ed5afe49636
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c8d35ed-e494-4bfe-8ddf-2ed5afe49636"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-287d2f79-08fd-4b06-980e-0f6010678819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-287d2f79-08fd-4b06-980e-0f6010678819
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-287d2f79-08fd-4b06-980e-0f6010678819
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
correlation: qa-6249d785-b364-401c-801e-a9403969fe4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6249d785-b364-401c-801e-a9403969fe4c
Content-Type: application/json

--- request body ---
{"handle":"qa-60bc1df0663a","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6249d785-b364-401c-801e-a9403969fe4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6249d785-b364-401c-801e-a9403969fe4c"}
```
