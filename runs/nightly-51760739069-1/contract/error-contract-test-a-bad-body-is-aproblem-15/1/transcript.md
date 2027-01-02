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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-41639678-03d8-411f-9add-966be9bd9c1c` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-28678b4f-0496-4957-a0a1-04fa3d3952f9` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-e6b45da9-f344-4548-b454-bc0fdcb947ce` |
| 4 | `POST /v1/conversations` | 201 | 62 | `qa-ac1bb71c-134b-4516-85e2-db0481b227f3` |
| 5 | `POST /v1/credits/purchases` | 400 | 34 | `qa-9eec67d4-fd95-4dfb-b10d-662dde28dfc0` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-41eaf43b-4456-4d7a-8d10-2016f4b5c89b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-5d3aa5d5-f765-4ebf-90d3-d3948c8a82fd` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-a0fd24dd-23e8-4574-9d80-e7e857b37b36` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ce08ac97-bfbb-46bb-a3ae-80052adb45d4` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-b7736f9d-1112-4fe3-858e-71658ddd4888` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-41639678-03d8-411f-9add-966be9bd9c1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41639678-03d8-411f-9add-966be9bd9c1c
Content-Type: application/json

--- request body ---
{"handle":"qa-0b1afa11656a","displayName":"QA 0b1afa11656a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-41639678-03d8-411f-9add-966be9bd9c1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Location: /v1/accounts/qa-0b1afa11656a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37781612-c763-4118-9aba-42abef5e7738","handle":"qa-0b1afa11656a","displayName":"QA 0b1afa11656a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.106145655Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-28678b4f-0496-4957-a0a1-04fa3d3952f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28678b4f-0496-4957-a0a1-04fa3d3952f9
Content-Type: application/json

--- request body ---
{"handle":"qa-2e769025143a","displayName":"QA 2e769025143a","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-28678b4f-0496-4957-a0a1-04fa3d3952f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Location: /v1/accounts/qa-2e769025143a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_404f8771-870f-40ba-91df-599828a196ad","handle":"qa-2e769025143a","displayName":"QA 2e769025143a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.164439543Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e6b45da9-f344-4548-b454-bc0fdcb947ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6b45da9-f344-4548-b454-bc0fdcb947ce
Content-Type: application/json

--- request body ---
{"handle":"qa-0b1afa11656a","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6b45da9-f344-4548-b454-bc0fdcb947ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37781612-c763-4118-9aba-42abef5e7738"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ac1bb71c-134b-4516-85e2-db0481b227f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac1bb71c-134b-4516-85e2-db0481b227f3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2e769025143a","subject":"Error contract","message":"Hi"}

--- response: 201 in 62 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac1bb71c-134b-4516-85e2-db0481b227f3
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
Location: /v1/conversations/cnv_f9cb007f-12ca-44cf-a542-b9bc3d3e4306
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f9cb007f-12ca-44cf-a542-b9bc3d3e4306","subject":"Error contract","status":"open","region":"eu","participants":["qa-0b1afa11656a","qa-2e769025143a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.306555150Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9eec67d4-fd95-4dfb-b10d-662dde28dfc0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-585622734df34f36a89b022d501e4560
X-Correlation-Id: qa-9eec67d4-fd95-4dfb-b10d-662dde28dfc0
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9eec67d4-fd95-4dfb-b10d-662dde28dfc0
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-9eec67d4-fd95-4dfb-b10d-662dde28dfc0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-41eaf43b-4456-4d7a-8d10-2016f4b5c89b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41eaf43b-4456-4d7a-8d10-2016f4b5c89b
Content-Type: application/json

--- request body ---
{"handle":"qa-2e769025143a","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-41eaf43b-4456-4d7a-8d10-2016f4b5c89b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_404f8771-870f-40ba-91df-599828a196ad"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d3aa5d5-f765-4ebf-90d3-d3948c8a82fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d3aa5d5-f765-4ebf-90d3-d3948c8a82fd
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d3aa5d5-f765-4ebf-90d3-d3948c8a82fd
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
correlation: qa-a0fd24dd-23e8-4574-9d80-e7e857b37b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0fd24dd-23e8-4574-9d80-e7e857b37b36
Content-Type: application/json

--- request body ---
{"handle":"qa-2e769025143a","password":"****"}

--- response: 401 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0fd24dd-23e8-4574-9d80-e7e857b37b36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0fd24dd-23e8-4574-9d80-e7e857b37b36"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce08ac97-bfbb-46bb-a3ae-80052adb45d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce08ac97-bfbb-46bb-a3ae-80052adb45d4
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce08ac97-bfbb-46bb-a3ae-80052adb45d4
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
correlation: qa-b7736f9d-1112-4fe3-858e-71658ddd4888

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7736f9d-1112-4fe3-858e-71658ddd4888
Content-Type: application/json

--- request body ---
{"handle":"qa-0b1afa11656a","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7736f9d-1112-4fe3-858e-71658ddd4888
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7736f9d-1112-4fe3-858e-71658ddd4888"}
```
