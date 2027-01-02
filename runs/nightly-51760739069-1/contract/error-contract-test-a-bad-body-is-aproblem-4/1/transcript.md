# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-b8b27bf2-ad35-4da4-9fc7-6a1c7a55e4b2` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-066cfc18-8fcd-42de-a94b-941cce11b9dd` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-36e6a1f1-ba47-41af-a477-d04b6db577ed` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-802b04e2-9a57-445c-a31e-5c1103b0ced9` |
| 5 | `POST /v1/accounts` | 415 | 38 | `qa-fb1fb010-149d-4525-b97c-9a8d332aa109` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-6f30e286-ee4b-441e-902a-2105b109cf8f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-00f84faa-0802-413c-b55b-d0d7562cb661` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-51c215be-a5ed-40b3-9a3a-279d960c20e9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-814f6117-2a2e-402b-8559-7e8f3e333270` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-0d7093cf-4d5a-42b4-b37a-a8b3ca0a5870` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b8b27bf2-ad35-4da4-9fc7-6a1c7a55e4b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8b27bf2-ad35-4da4-9fc7-6a1c7a55e4b2
Content-Type: application/json

--- request body ---
{"handle":"qa-d498dbca2064","displayName":"QA d498dbca2064","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8b27bf2-ad35-4da4-9fc7-6a1c7a55e4b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Location: /v1/accounts/qa-d498dbca2064
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2782661c-ea92-4574-93ae-52e20a2b61cd","handle":"qa-d498dbca2064","displayName":"QA d498dbca2064","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.485085711Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-066cfc18-8fcd-42de-a94b-941cce11b9dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-066cfc18-8fcd-42de-a94b-941cce11b9dd
Content-Type: application/json

--- request body ---
{"handle":"qa-e976b9118a4a","displayName":"QA e976b9118a4a","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-066cfc18-8fcd-42de-a94b-941cce11b9dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Location: /v1/accounts/qa-e976b9118a4a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c038dcfe-3c03-4fb3-afde-c578fbacd1d3","handle":"qa-e976b9118a4a","displayName":"QA e976b9118a4a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.565741952Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36e6a1f1-ba47-41af-a477-d04b6db577ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36e6a1f1-ba47-41af-a477-d04b6db577ed
Content-Type: application/json

--- request body ---
{"handle":"qa-d498dbca2064","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-36e6a1f1-ba47-41af-a477-d04b6db577ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2782661c-ea92-4574-93ae-52e20a2b61cd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-802b04e2-9a57-445c-a31e-5c1103b0ced9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-802b04e2-9a57-445c-a31e-5c1103b0ced9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e976b9118a4a","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-802b04e2-9a57-445c-a31e-5c1103b0ced9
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
Location: /v1/conversations/cnv_96d33a18-d849-40d0-924b-67b02f64c1a5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_96d33a18-d849-40d0-924b-67b02f64c1a5","subject":"Error contract","status":"open","region":"eu","participants":["qa-d498dbca2064","qa-e976b9118a4a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.703095670Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-fb1fb010-149d-4525-b97c-9a8d332aa109

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb1fb010-149d-4525-b97c-9a8d332aa109
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb1fb010-149d-4525-b97c-9a8d332aa109
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-fb1fb010-149d-4525-b97c-9a8d332aa109"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6f30e286-ee4b-441e-902a-2105b109cf8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f30e286-ee4b-441e-902a-2105b109cf8f
Content-Type: application/json

--- request body ---
{"handle":"qa-e976b9118a4a","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f30e286-ee4b-441e-902a-2105b109cf8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c038dcfe-3c03-4fb3-afde-c578fbacd1d3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00f84faa-0802-413c-b55b-d0d7562cb661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00f84faa-0802-413c-b55b-d0d7562cb661
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00f84faa-0802-413c-b55b-d0d7562cb661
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
correlation: qa-51c215be-a5ed-40b3-9a3a-279d960c20e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c215be-a5ed-40b3-9a3a-279d960c20e9
Content-Type: application/json

--- request body ---
{"handle":"qa-e976b9118a4a","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51c215be-a5ed-40b3-9a3a-279d960c20e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51c215be-a5ed-40b3-9a3a-279d960c20e9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-814f6117-2a2e-402b-8559-7e8f3e333270

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-814f6117-2a2e-402b-8559-7e8f3e333270
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-814f6117-2a2e-402b-8559-7e8f3e333270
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0d7093cf-4d5a-42b4-b37a-a8b3ca0a5870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d7093cf-4d5a-42b4-b37a-a8b3ca0a5870
Content-Type: application/json

--- request body ---
{"handle":"qa-d498dbca2064","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d7093cf-4d5a-42b4-b37a-a8b3ca0a5870
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d7093cf-4d5a-42b4-b37a-a8b3ca0a5870"}
```
