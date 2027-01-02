# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-687300cd-3523-40f9-9eaa-5ae2717dc13d` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-dc550894-d4a2-42bb-9ae9-5405c2e4a84c` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-e11b2d95-ee49-427c-8f26-c76d6614e4e3` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-f74aeb46-4cc1-4ef9-b4ad-a2ce6bd50c45` |
| 5 | `PATCH /v1/accounts/me` | 422 | 21 | `qa-424c47a6-1375-4900-b888-aa47e4375041` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-fc99931a-eb22-4686-8826-b3378ea6a0f7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-b28b3aa5-71b3-4a4d-9af4-3f0d5c3c71b2` |
| 8 | `POST /v1/auth/token` | 401 | 52 | `qa-03575bcf-680d-4c69-87eb-75692652a1bf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-1ff557f2-ae08-4e27-b944-b3d5495e5fff` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-17dcaab3-6495-4fe3-8780-7eaf78deb17d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-687300cd-3523-40f9-9eaa-5ae2717dc13d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-687300cd-3523-40f9-9eaa-5ae2717dc13d
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d3e06cc5d6","displayName":"QA a2d3e06cc5d6","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-687300cd-3523-40f9-9eaa-5ae2717dc13d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Location: /v1/accounts/qa-a2d3e06cc5d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c04e64bc-4b1d-4e30-9d55-72126e7127c6","handle":"qa-a2d3e06cc5d6","displayName":"QA a2d3e06cc5d6","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.936642019Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dc550894-d4a2-42bb-9ae9-5405c2e4a84c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc550894-d4a2-42bb-9ae9-5405c2e4a84c
Content-Type: application/json

--- request body ---
{"handle":"qa-c0388a940289","displayName":"QA c0388a940289","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc550894-d4a2-42bb-9ae9-5405c2e4a84c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-c0388a940289
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eeb2d7e0-0d86-4f7a-8f70-8ba26004adc9","handle":"qa-c0388a940289","displayName":"QA c0388a940289","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.978543762Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e11b2d95-ee49-427c-8f26-c76d6614e4e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e11b2d95-ee49-427c-8f26-c76d6614e4e3
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d3e06cc5d6","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e11b2d95-ee49-427c-8f26-c76d6614e4e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c04e64bc-4b1d-4e30-9d55-72126e7127c6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f74aeb46-4cc1-4ef9-b4ad-a2ce6bd50c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f74aeb46-4cc1-4ef9-b4ad-a2ce6bd50c45
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c0388a940289","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74aeb46-4cc1-4ef9-b4ad-a2ce6bd50c45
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
Location: /v1/conversations/cnv_ed5bfd3e-4e4b-42bf-a672-6674f1d01962
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ed5bfd3e-4e4b-42bf-a672-6674f1d01962","subject":"Error contract","status":"open","region":"eu","participants":["qa-a2d3e06cc5d6","qa-c0388a940289"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.055164589Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-424c47a6-1375-4900-b888-aa47e4375041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-424c47a6-1375-4900-b888-aa47e4375041
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-424c47a6-1375-4900-b888-aa47e4375041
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-424c47a6-1375-4900-b888-aa47e4375041","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fc99931a-eb22-4686-8826-b3378ea6a0f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc99931a-eb22-4686-8826-b3378ea6a0f7
Content-Type: application/json

--- request body ---
{"handle":"qa-c0388a940289","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc99931a-eb22-4686-8826-b3378ea6a0f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eeb2d7e0-0d86-4f7a-8f70-8ba26004adc9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b28b3aa5-71b3-4a4d-9af4-3f0d5c3c71b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b28b3aa5-71b3-4a4d-9af4-3f0d5c3c71b2
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b28b3aa5-71b3-4a4d-9af4-3f0d5c3c71b2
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
correlation: qa-03575bcf-680d-4c69-87eb-75692652a1bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03575bcf-680d-4c69-87eb-75692652a1bf
Content-Type: application/json

--- request body ---
{"handle":"qa-c0388a940289","password":"****"}

--- response: 401 in 52 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03575bcf-680d-4c69-87eb-75692652a1bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03575bcf-680d-4c69-87eb-75692652a1bf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ff557f2-ae08-4e27-b944-b3d5495e5fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ff557f2-ae08-4e27-b944-b3d5495e5fff
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ff557f2-ae08-4e27-b944-b3d5495e5fff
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
correlation: qa-17dcaab3-6495-4fe3-8780-7eaf78deb17d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17dcaab3-6495-4fe3-8780-7eaf78deb17d
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d3e06cc5d6","password":"****"}

--- response: 401 in 34 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17dcaab3-6495-4fe3-8780-7eaf78deb17d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17dcaab3-6495-4fe3-8780-7eaf78deb17d"}
```
