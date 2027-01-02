# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 540 | `qa-e92aab16-ae75-4c58-a37e-1272be1f5778` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-2bbfad01-44c0-4cf0-942f-5bccf2d66e42` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-f216ca88-050b-445b-b60d-5e0f4838e1ca` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-3cde361e-3692-40e4-a693-8618307d5a32` |
| 5 | `GET /v1/accounts/me` | 200 | 39 | `qa-26111b57-4eb7-4ae8-87ba-55bddf5cfd45` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 37 | `qa-d558292d-1ee9-4fee-bcd3-c32ebc83b0ef` |
| 7 | `POST /v1/auth/token` | 200 | 24 | `qa-86f52a14-da83-484b-9770-e3f46d1d50ab` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-2cc24a08-6a53-401a-9e41-1f6dafdec57e` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-07e38a52-add7-4074-aeee-27ea379e0308` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-0daeb1a6-592d-4ef6-a080-9345a5bcfcbf` |
| 11 | `POST /v1/auth/token` | 401 | 19 | `qa-81c2d35a-664d-4ebb-a845-eb70eb39669b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e92aab16-ae75-4c58-a37e-1272be1f5778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e92aab16-ae75-4c58-a37e-1272be1f5778
Content-Type: application/json

--- request body ---
{"handle":"qa-19751ce374ad","displayName":"QA 19751ce374ad","password":"****","region":"eu"}

--- response: 201 in 540 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e92aab16-ae75-4c58-a37e-1272be1f5778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-19751ce374ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_643f457a-f199-4c89-9db6-b9fc71ed99c3","handle":"qa-19751ce374ad","displayName":"QA 19751ce374ad","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.674561664Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2bbfad01-44c0-4cf0-942f-5bccf2d66e42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bbfad01-44c0-4cf0-942f-5bccf2d66e42
Content-Type: application/json

--- request body ---
{"handle":"qa-97da8abdeb60","displayName":"QA 97da8abdeb60","password":"****","region":"us"}

--- response: 201 in 48 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bbfad01-44c0-4cf0-942f-5bccf2d66e42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-97da8abdeb60
X-Served-Region: us
Content-Length: 181

{"id":"acc_3383c231-724a-4cbb-8572-9583a9e1ff3b","handle":"qa-97da8abdeb60","displayName":"QA 97da8abdeb60","region":"us","role":"user","createdAt":"2026-12-26T08:47:56.135111379Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f216ca88-050b-445b-b60d-5e0f4838e1ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f216ca88-050b-445b-b60d-5e0f4838e1ca
Content-Type: application/json

--- request body ---
{"handle":"qa-19751ce374ad","password":"****"}

--- response: 200 in 49 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f216ca88-050b-445b-b60d-5e0f4838e1ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_643f457a-f199-4c89-9db6-b9fc71ed99c3"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-3cde361e-3692-40e4-a693-8618307d5a32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cde361e-3692-40e4-a693-8618307d5a32
Content-Type: application/json

--- request body ---
{"handle":"qa-19751ce374ad","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cde361e-3692-40e4-a693-8618307d5a32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_643f457a-f199-4c89-9db6-b9fc71ed99c3"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-26111b57-4eb7-4ae8-87ba-55bddf5cfd45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26111b57-4eb7-4ae8-87ba-55bddf5cfd45
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-26111b57-4eb7-4ae8-87ba-55bddf5cfd45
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
Content-Length: 181

{"id":"acc_643f457a-f199-4c89-9db6-b9fc71ed99c3","handle":"qa-19751ce374ad","displayName":"QA 19751ce374ad","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.674561664Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-97da8abdeb60
correlation: qa-d558292d-1ee9-4fee-bcd3-c32ebc83b0ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d558292d-1ee9-4fee-bcd3-c32ebc83b0ef
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d558292d-1ee9-4fee-bcd3-c32ebc83b0ef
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
Content-Length: 74

{"handle":"qa-97da8abdeb60","displayName":"QA 97da8abdeb60","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-86f52a14-da83-484b-9770-e3f46d1d50ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86f52a14-da83-484b-9770-e3f46d1d50ab
Content-Type: application/json

--- request body ---
{"handle":"qa-97da8abdeb60","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-86f52a14-da83-484b-9770-e3f46d1d50ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3383c231-724a-4cbb-8572-9583a9e1ff3b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cc24a08-6a53-401a-9e41-1f6dafdec57e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cc24a08-6a53-401a-9e41-1f6dafdec57e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cc24a08-6a53-401a-9e41-1f6dafdec57e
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-07e38a52-add7-4074-aeee-27ea379e0308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07e38a52-add7-4074-aeee-27ea379e0308
Content-Type: application/json

--- request body ---
{"handle":"qa-97da8abdeb60","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07e38a52-add7-4074-aeee-27ea379e0308
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07e38a52-add7-4074-aeee-27ea379e0308"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0daeb1a6-592d-4ef6-a080-9345a5bcfcbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0daeb1a6-592d-4ef6-a080-9345a5bcfcbf
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0daeb1a6-592d-4ef6-a080-9345a5bcfcbf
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-81c2d35a-664d-4ebb-a845-eb70eb39669b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81c2d35a-664d-4ebb-a845-eb70eb39669b
Content-Type: application/json

--- request body ---
{"handle":"qa-19751ce374ad","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81c2d35a-664d-4ebb-a845-eb70eb39669b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81c2d35a-664d-4ebb-a845-eb70eb39669b"}
```
