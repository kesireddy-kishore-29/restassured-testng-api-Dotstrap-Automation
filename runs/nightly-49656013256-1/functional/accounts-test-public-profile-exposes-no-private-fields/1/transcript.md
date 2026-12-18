# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 359 | `qa-e2ebab31-d4ad-49c6-aad3-759b0ef834f8` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-accddab7-84a9-43c9-a4f7-1316805d8802` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-dd099080-b7e9-46aa-bb62-ccb540e6f8ba` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 40 | `qa-23940047-1201-46b1-aa9c-e70c8e8994a4` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 16 | `qa-1739405c-18ba-4d34-9ac5-e496a35c98ca` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-c8b15bd5-1410-40ae-9823-4aa0a34d4248` |
| 7 | `POST /v1/auth/token` | 200 | 10 | `qa-3d9c8803-f6a3-453b-b190-a642cb13eb22` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-55617ff4-c24d-4433-a8ed-d1cdcb3a287f` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-df268a99-98f6-44d5-bb7e-15bdcdea552f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-924976fa-173c-4d42-8531-f69aa422abb6` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-0aaf5df2-cf56-4839-8e9d-24439215a44d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e2ebab31-d4ad-49c6-aad3-759b0ef834f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2ebab31-d4ad-49c6-aad3-759b0ef834f8
Content-Type: application/json

--- request body ---
{"handle":"qa-5ef19171812e","displayName":"QA 5ef19171812e","password":"****","region":"eu"}

--- response: 201 in 359 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2ebab31-d4ad-49c6-aad3-759b0ef834f8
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
Location: /v1/accounts/qa-5ef19171812e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf918ade-ea29-4088-90f9-56a7c3087c5b","handle":"qa-5ef19171812e","displayName":"QA 5ef19171812e","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.486432733Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-accddab7-84a9-43c9-a4f7-1316805d8802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-accddab7-84a9-43c9-a4f7-1316805d8802
Content-Type: application/json

--- request body ---
{"handle":"qa-00512534be02","displayName":"QA 00512534be02","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-accddab7-84a9-43c9-a4f7-1316805d8802
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-00512534be02
X-Served-Region: us
Content-Length: 181

{"id":"acc_deac0ed9-e116-4aff-84e8-4f9e77d0e6f8","handle":"qa-00512534be02","displayName":"QA 00512534be02","region":"us","role":"user","createdAt":"2026-12-15T21:50:32.794486958Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dd099080-b7e9-46aa-bb62-ccb540e6f8ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd099080-b7e9-46aa-bb62-ccb540e6f8ba
Content-Type: application/json

--- request body ---
{"handle":"qa-5ef19171812e","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd099080-b7e9-46aa-bb62-ccb540e6f8ba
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf918ade-ea29-4088-90f9-56a7c3087c5b"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-00512534be02
correlation: qa-23940047-1201-46b1-aa9c-e70c8e8994a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23940047-1201-46b1-aa9c-e70c8e8994a4
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-23940047-1201-46b1-aa9c-e70c8e8994a4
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
Content-Length: 74

{"handle":"qa-00512534be02","displayName":"QA 00512534be02","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-00512534be02
correlation: qa-1739405c-18ba-4d34-9ac5-e496a35c98ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1739405c-18ba-4d34-9ac5-e496a35c98ca
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-1739405c-18ba-4d34-9ac5-e496a35c98ca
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

{"handle":"qa-00512534be02","displayName":"QA 00512534be02","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-00512534be02
correlation: qa-c8b15bd5-1410-40ae-9823-4aa0a34d4248

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8b15bd5-1410-40ae-9823-4aa0a34d4248
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8b15bd5-1410-40ae-9823-4aa0a34d4248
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
Content-Length: 74

{"handle":"qa-00512534be02","displayName":"QA 00512534be02","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-3d9c8803-f6a3-453b-b190-a642cb13eb22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9c8803-f6a3-453b-b190-a642cb13eb22
Content-Type: application/json

--- request body ---
{"handle":"qa-00512534be02","password":"****"}

--- response: 200 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d9c8803-f6a3-453b-b190-a642cb13eb22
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_deac0ed9-e116-4aff-84e8-4f9e77d0e6f8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55617ff4-c24d-4433-a8ed-d1cdcb3a287f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55617ff4-c24d-4433-a8ed-d1cdcb3a287f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55617ff4-c24d-4433-a8ed-d1cdcb3a287f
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
correlation: qa-df268a99-98f6-44d5-bb7e-15bdcdea552f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df268a99-98f6-44d5-bb7e-15bdcdea552f
Content-Type: application/json

--- request body ---
{"handle":"qa-00512534be02","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df268a99-98f6-44d5-bb7e-15bdcdea552f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df268a99-98f6-44d5-bb7e-15bdcdea552f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-924976fa-173c-4d42-8531-f69aa422abb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-924976fa-173c-4d42-8531-f69aa422abb6
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-924976fa-173c-4d42-8531-f69aa422abb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-0aaf5df2-cf56-4839-8e9d-24439215a44d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aaf5df2-cf56-4839-8e9d-24439215a44d
Content-Type: application/json

--- request body ---
{"handle":"qa-5ef19171812e","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0aaf5df2-cf56-4839-8e9d-24439215a44d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0aaf5df2-cf56-4839-8e9d-24439215a44d"}
```
