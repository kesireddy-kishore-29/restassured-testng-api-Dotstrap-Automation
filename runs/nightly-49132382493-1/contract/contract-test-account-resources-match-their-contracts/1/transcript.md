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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-bbc4afea-1bb7-4390-a29a-1f22712db92a` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-603ce8fb-6d1c-4d0c-b673-fa6556c06b8a` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-d6cc90e7-a188-4e97-af1d-af9fc9a6b83f` |
| 4 | `POST /v1/auth/token` | 200 | 14 | `qa-959cf85a-21fe-49d8-b9ad-3b45bb1c84a8` |
| 5 | `GET /v1/accounts/me` | 200 | 4 | `qa-f199378d-cdeb-4c2a-9346-aa22b5c20ede` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 7 | `qa-abf92daa-df57-4b1b-8910-f4e7cee13624` |
| 7 | `POST /v1/auth/token` | 200 | 8 | `qa-e65189fe-f104-42db-80d2-7023668d1ba9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-45d409d9-b882-4a35-b71a-89b0cb3a06ab` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-fc5376ac-48b4-4509-b3f7-e19029759722` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ff8f5da7-c0d4-4dd0-940c-2600f2c37eda` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-67a2fffb-ee17-4bbd-86df-0327b19033d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bbc4afea-1bb7-4390-a29a-1f22712db92a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbc4afea-1bb7-4390-a29a-1f22712db92a
Content-Type: application/json

--- request body ---
{"handle":"qa-b042c46a6e32","displayName":"QA b042c46a6e32","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbc4afea-1bb7-4390-a29a-1f22712db92a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-b042c46a6e32
X-Served-Region: eu
Content-Length: 181

{"id":"acc_490c5476-8d9e-43e3-ba44-8a9954c4dace","handle":"qa-b042c46a6e32","displayName":"QA b042c46a6e32","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.450685270Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-603ce8fb-6d1c-4d0c-b673-fa6556c06b8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-603ce8fb-6d1c-4d0c-b673-fa6556c06b8a
Content-Type: application/json

--- request body ---
{"handle":"qa-a5532b363015","displayName":"QA a5532b363015","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-603ce8fb-6d1c-4d0c-b673-fa6556c06b8a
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
Location: /v1/accounts/qa-a5532b363015
X-Served-Region: us
Content-Length: 181

{"id":"acc_26c6b463-a9b0-4ddc-81f4-fb83a84a9a8c","handle":"qa-a5532b363015","displayName":"QA a5532b363015","region":"us","role":"user","createdAt":"2026-12-13T16:11:31.487978873Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d6cc90e7-a188-4e97-af1d-af9fc9a6b83f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6cc90e7-a188-4e97-af1d-af9fc9a6b83f
Content-Type: application/json

--- request body ---
{"handle":"qa-b042c46a6e32","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6cc90e7-a188-4e97-af1d-af9fc9a6b83f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_490c5476-8d9e-43e3-ba44-8a9954c4dace"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-959cf85a-21fe-49d8-b9ad-3b45bb1c84a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-959cf85a-21fe-49d8-b9ad-3b45bb1c84a8
Content-Type: application/json

--- request body ---
{"handle":"qa-b042c46a6e32","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-959cf85a-21fe-49d8-b9ad-3b45bb1c84a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_490c5476-8d9e-43e3-ba44-8a9954c4dace"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f199378d-cdeb-4c2a-9346-aa22b5c20ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f199378d-cdeb-4c2a-9346-aa22b5c20ede
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-f199378d-cdeb-4c2a-9346-aa22b5c20ede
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

{"id":"acc_490c5476-8d9e-43e3-ba44-8a9954c4dace","handle":"qa-b042c46a6e32","displayName":"QA b042c46a6e32","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.450685270Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-a5532b363015
correlation: qa-abf92daa-df57-4b1b-8910-f4e7cee13624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abf92daa-df57-4b1b-8910-f4e7cee13624
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-abf92daa-df57-4b1b-8910-f4e7cee13624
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

{"handle":"qa-a5532b363015","displayName":"QA a5532b363015","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e65189fe-f104-42db-80d2-7023668d1ba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e65189fe-f104-42db-80d2-7023668d1ba9
Content-Type: application/json

--- request body ---
{"handle":"qa-a5532b363015","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e65189fe-f104-42db-80d2-7023668d1ba9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26c6b463-a9b0-4ddc-81f4-fb83a84a9a8c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45d409d9-b882-4a35-b71a-89b0cb3a06ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45d409d9-b882-4a35-b71a-89b0cb3a06ab
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45d409d9-b882-4a35-b71a-89b0cb3a06ab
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
correlation: qa-fc5376ac-48b4-4509-b3f7-e19029759722

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc5376ac-48b4-4509-b3f7-e19029759722
Content-Type: application/json

--- request body ---
{"handle":"qa-a5532b363015","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc5376ac-48b4-4509-b3f7-e19029759722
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc5376ac-48b4-4509-b3f7-e19029759722"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff8f5da7-c0d4-4dd0-940c-2600f2c37eda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff8f5da7-c0d4-4dd0-940c-2600f2c37eda
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff8f5da7-c0d4-4dd0-940c-2600f2c37eda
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
correlation: qa-67a2fffb-ee17-4bbd-86df-0327b19033d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67a2fffb-ee17-4bbd-86df-0327b19033d0
Content-Type: application/json

--- request body ---
{"handle":"qa-b042c46a6e32","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67a2fffb-ee17-4bbd-86df-0327b19033d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67a2fffb-ee17-4bbd-86df-0327b19033d0"}
```
