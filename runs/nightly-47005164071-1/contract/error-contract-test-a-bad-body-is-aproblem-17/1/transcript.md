# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-0eb9d236-4bef-428f-b96c-754af350dc6c` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-5ad6c45b-8ab3-4697-83ec-5936586a70e1` |
| 3 | `POST /v1/auth/token` | 200 | 4 | `qa-10af219c-54be-4160-a5fc-51f609ee34ec` |
| 4 | `POST /v1/conversations` | 201 | 4 | `qa-544fc122-80fc-46e4-b1ca-24bd13a144cc` |
| 5 | `POST /v1/credits/purchases` | 422 | 5 | `qa-085f69b0-a20f-49ca-9464-32c709098f18` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-82a511a6-2461-4f85-9ca3-c662ebb5595b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-a86995e6-2ee8-4bae-84b1-4c088e322cd1` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-9c54f39e-ccaf-4297-bd11-433c0b1c4161` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-6c3acc94-d1bf-459f-b56f-251abf646d8d` |
| 10 | `POST /v1/auth/token` | 401 | 2 | `qa-a4ec0ae6-22be-4a3c-9357-7e9782c545b6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0eb9d236-4bef-428f-b96c-754af350dc6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eb9d236-4bef-428f-b96c-754af350dc6c
Content-Type: application/json

--- request body ---
{"handle":"qa-1ba2ea1fb01b","displayName":"QA 1ba2ea1fb01b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0eb9d236-4bef-428f-b96c-754af350dc6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Location: /v1/accounts/qa-1ba2ea1fb01b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_59585cee-dc57-4311-8413-96cf18c285ee","handle":"qa-1ba2ea1fb01b","displayName":"QA 1ba2ea1fb01b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.160554462Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5ad6c45b-8ab3-4697-83ec-5936586a70e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad6c45b-8ab3-4697-83ec-5936586a70e1
Content-Type: application/json

--- request body ---
{"handle":"qa-e5f73f4f6a01","displayName":"QA e5f73f4f6a01","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ad6c45b-8ab3-4697-83ec-5936586a70e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Location: /v1/accounts/qa-e5f73f4f6a01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b494ea00-2c07-4a2e-9453-9e9a9d838b0d","handle":"qa-e5f73f4f6a01","displayName":"QA e5f73f4f6a01","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.185604020Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-10af219c-54be-4160-a5fc-51f609ee34ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10af219c-54be-4160-a5fc-51f609ee34ec
Content-Type: application/json

--- request body ---
{"handle":"qa-1ba2ea1fb01b","password":"****"}

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-10af219c-54be-4160-a5fc-51f609ee34ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_59585cee-dc57-4311-8413-96cf18c285ee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-544fc122-80fc-46e4-b1ca-24bd13a144cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-544fc122-80fc-46e4-b1ca-24bd13a144cc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e5f73f4f6a01","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-544fc122-80fc-46e4-b1ca-24bd13a144cc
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
Location: /v1/conversations/cnv_88763eec-a1fe-4fce-8bc8-fa4ab3100222
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_88763eec-a1fe-4fce-8bc8-fa4ab3100222","subject":"Error contract","status":"open","region":"eu","participants":["qa-1ba2ea1fb01b","qa-e5f73f4f6a01"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:42.213078405Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-085f69b0-a20f-49ca-9464-32c709098f18

--- request headers ---
Accept: application/json
Idempotency-Key: qa-329b82a0b9a44ec8bc7c01036eea57f8
X-Correlation-Id: qa-085f69b0-a20f-49ca-9464-32c709098f18
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-085f69b0-a20f-49ca-9464-32c709098f18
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-085f69b0-a20f-49ca-9464-32c709098f18","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-82a511a6-2461-4f85-9ca3-c662ebb5595b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82a511a6-2461-4f85-9ca3-c662ebb5595b
Content-Type: application/json

--- request body ---
{"handle":"qa-e5f73f4f6a01","password":"****"}

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-82a511a6-2461-4f85-9ca3-c662ebb5595b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b494ea00-2c07-4a2e-9453-9e9a9d838b0d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a86995e6-2ee8-4bae-84b1-4c088e322cd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a86995e6-2ee8-4bae-84b1-4c088e322cd1
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a86995e6-2ee8-4bae-84b1-4c088e322cd1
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
correlation: qa-9c54f39e-ccaf-4297-bd11-433c0b1c4161

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c54f39e-ccaf-4297-bd11-433c0b1c4161
Content-Type: application/json

--- request body ---
{"handle":"qa-e5f73f4f6a01","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c54f39e-ccaf-4297-bd11-433c0b1c4161
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c54f39e-ccaf-4297-bd11-433c0b1c4161"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c3acc94-d1bf-459f-b56f-251abf646d8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c3acc94-d1bf-459f-b56f-251abf646d8d
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c3acc94-d1bf-459f-b56f-251abf646d8d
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
correlation: qa-a4ec0ae6-22be-4a3c-9357-7e9782c545b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ec0ae6-22be-4a3c-9357-7e9782c545b6
Content-Type: application/json

--- request body ---
{"handle":"qa-1ba2ea1fb01b","password":"****"}

--- response: 401 in 2 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4ec0ae6-22be-4a3c-9357-7e9782c545b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4ec0ae6-22be-4a3c-9357-7e9782c545b6"}
```
