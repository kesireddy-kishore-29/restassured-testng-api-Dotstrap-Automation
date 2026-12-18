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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c800add5-8c27-4fcb-b426-acce32a7c2e5` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-beb83dc6-0fb8-4fdc-84b9-3033f5d1b3d7` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-fa97206b-8fda-410b-83df-c72caf785650` |
| 4 | `POST /v1/auth/token` | 200 | 8 | `qa-72f8d920-0ac1-4685-b2c7-42c3207bbf7e` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-a5307518-6393-425b-8778-9cb6d5a08c29` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-e14de145-bd9e-48af-b751-286d0092b4dc` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-234c48ae-4ee6-4d6d-b35a-2868069088e9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-9d528f8a-97f6-4ac6-85d2-4b5e2220357a` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-17b0557b-9eef-43ca-b435-bcddc9b70d32` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b0c746b2-bdd3-4ed8-bcda-0449535e2b6e` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-d8543215-e999-483f-8ef0-764c7b64476f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c800add5-8c27-4fcb-b426-acce32a7c2e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c800add5-8c27-4fcb-b426-acce32a7c2e5
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7a0184c250","displayName":"QA ec7a0184c250","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-c800add5-8c27-4fcb-b426-acce32a7c2e5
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
Location: /v1/accounts/qa-ec7a0184c250
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe1dcb0f-1e5b-493d-af14-c02fd313ebfc","handle":"qa-ec7a0184c250","displayName":"QA ec7a0184c250","region":"eu","role":"user","createdAt":"2026-12-12T17:00:06.360449470Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-beb83dc6-0fb8-4fdc-84b9-3033f5d1b3d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beb83dc6-0fb8-4fdc-84b9-3033f5d1b3d7
Content-Type: application/json

--- request body ---
{"handle":"qa-481b790c64e9","displayName":"QA 481b790c64e9","password":"****","region":"us"}

--- response: 201 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-beb83dc6-0fb8-4fdc-84b9-3033f5d1b3d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-481b790c64e9
X-Served-Region: us
Content-Length: 181

{"id":"acc_a2b919f1-15e8-4d23-bd9a-5b8b1cc2744f","handle":"qa-481b790c64e9","displayName":"QA 481b790c64e9","region":"us","role":"user","createdAt":"2026-12-12T17:00:06.389413999Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa97206b-8fda-410b-83df-c72caf785650

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa97206b-8fda-410b-83df-c72caf785650
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7a0184c250","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa97206b-8fda-410b-83df-c72caf785650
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe1dcb0f-1e5b-493d-af14-c02fd313ebfc"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-72f8d920-0ac1-4685-b2c7-42c3207bbf7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f8d920-0ac1-4685-b2c7-42c3207bbf7e
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7a0184c250","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f8d920-0ac1-4685-b2c7-42c3207bbf7e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe1dcb0f-1e5b-493d-af14-c02fd313ebfc"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5307518-6393-425b-8778-9cb6d5a08c29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5307518-6393-425b-8778-9cb6d5a08c29
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5307518-6393-425b-8778-9cb6d5a08c29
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

{"id":"acc_fe1dcb0f-1e5b-493d-af14-c02fd313ebfc","handle":"qa-ec7a0184c250","displayName":"QA ec7a0184c250","region":"eu","role":"user","createdAt":"2026-12-12T17:00:06.360449470Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-481b790c64e9
correlation: qa-e14de145-bd9e-48af-b751-286d0092b4dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e14de145-bd9e-48af-b751-286d0092b4dc
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-e14de145-bd9e-48af-b751-286d0092b4dc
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

{"handle":"qa-481b790c64e9","displayName":"QA 481b790c64e9","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-234c48ae-4ee6-4d6d-b35a-2868069088e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-234c48ae-4ee6-4d6d-b35a-2868069088e9
Content-Type: application/json

--- request body ---
{"handle":"qa-481b790c64e9","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-234c48ae-4ee6-4d6d-b35a-2868069088e9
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2b919f1-15e8-4d23-bd9a-5b8b1cc2744f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d528f8a-97f6-4ac6-85d2-4b5e2220357a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d528f8a-97f6-4ac6-85d2-4b5e2220357a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d528f8a-97f6-4ac6-85d2-4b5e2220357a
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
correlation: qa-17b0557b-9eef-43ca-b435-bcddc9b70d32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17b0557b-9eef-43ca-b435-bcddc9b70d32
Content-Type: application/json

--- request body ---
{"handle":"qa-481b790c64e9","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17b0557b-9eef-43ca-b435-bcddc9b70d32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17b0557b-9eef-43ca-b435-bcddc9b70d32"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0c746b2-bdd3-4ed8-bcda-0449535e2b6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0c746b2-bdd3-4ed8-bcda-0449535e2b6e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0c746b2-bdd3-4ed8-bcda-0449535e2b6e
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
correlation: qa-d8543215-e999-483f-8ef0-764c7b64476f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8543215-e999-483f-8ef0-764c7b64476f
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7a0184c250","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8543215-e999-483f-8ef0-764c7b64476f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d8543215-e999-483f-8ef0-764c7b64476f"}
```
