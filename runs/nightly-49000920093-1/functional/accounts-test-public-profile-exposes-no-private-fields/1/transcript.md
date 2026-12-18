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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-c9f75228-42b7-4c4d-ab62-86b8c187d59c` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-6662aeef-231a-47c5-97a7-da5338408613` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-77c3b65c-47a4-48fe-bb42-ed5ceece6e13` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 17 | `qa-3801e7b4-0d33-48ea-a328-7c133d049b0c` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-a217b797-e717-4851-b297-1f0dbf6054ac` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-537d4615-bcbf-4332-9aff-48c82cac3fbf` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-0bc23ab8-90ce-4938-a352-5dade17e86eb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-7b39b89e-eaaf-444d-adfa-a98ec326a45b` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-4769a2a5-cf4b-4f7c-b681-a7e568c38559` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c91e5f6c-e228-42ea-a559-9c507633142f` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-28632017-dcd2-438e-9ef3-b6efe34fcc0a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9f75228-42b7-4c4d-ab62-86b8c187d59c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9f75228-42b7-4c4d-ab62-86b8c187d59c
Content-Type: application/json

--- request body ---
{"handle":"qa-a6f5b51d7cc8","displayName":"QA a6f5b51d7cc8","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9f75228-42b7-4c4d-ab62-86b8c187d59c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-a6f5b51d7cc8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21d70a62-7925-46c9-b528-9d7fe56c862d","handle":"qa-a6f5b51d7cc8","displayName":"QA a6f5b51d7cc8","region":"eu","role":"user","createdAt":"2026-12-12T17:00:15.376952403Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6662aeef-231a-47c5-97a7-da5338408613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6662aeef-231a-47c5-97a7-da5338408613
Content-Type: application/json

--- request body ---
{"handle":"qa-931b7ef1130f","displayName":"QA 931b7ef1130f","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6662aeef-231a-47c5-97a7-da5338408613
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-931b7ef1130f
X-Served-Region: us
Content-Length: 181

{"id":"acc_9f275680-4c6d-40d9-b489-18b5c2dc6987","handle":"qa-931b7ef1130f","displayName":"QA 931b7ef1130f","region":"us","role":"user","createdAt":"2026-12-12T17:00:15.405490684Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-77c3b65c-47a4-48fe-bb42-ed5ceece6e13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77c3b65c-47a4-48fe-bb42-ed5ceece6e13
Content-Type: application/json

--- request body ---
{"handle":"qa-a6f5b51d7cc8","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-77c3b65c-47a4-48fe-bb42-ed5ceece6e13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21d70a62-7925-46c9-b528-9d7fe56c862d"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-931b7ef1130f
correlation: qa-3801e7b4-0d33-48ea-a328-7c133d049b0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3801e7b4-0d33-48ea-a328-7c133d049b0c
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3801e7b4-0d33-48ea-a328-7c133d049b0c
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

{"handle":"qa-931b7ef1130f","displayName":"QA 931b7ef1130f","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-931b7ef1130f
correlation: qa-a217b797-e717-4851-b297-1f0dbf6054ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a217b797-e717-4851-b297-1f0dbf6054ac
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a217b797-e717-4851-b297-1f0dbf6054ac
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

{"handle":"qa-931b7ef1130f","displayName":"QA 931b7ef1130f","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-931b7ef1130f
correlation: qa-537d4615-bcbf-4332-9aff-48c82cac3fbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-537d4615-bcbf-4332-9aff-48c82cac3fbf
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-537d4615-bcbf-4332-9aff-48c82cac3fbf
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

{"handle":"qa-931b7ef1130f","displayName":"QA 931b7ef1130f","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-0bc23ab8-90ce-4938-a352-5dade17e86eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bc23ab8-90ce-4938-a352-5dade17e86eb
Content-Type: application/json

--- request body ---
{"handle":"qa-931b7ef1130f","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bc23ab8-90ce-4938-a352-5dade17e86eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f275680-4c6d-40d9-b489-18b5c2dc6987"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b39b89e-eaaf-444d-adfa-a98ec326a45b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b39b89e-eaaf-444d-adfa-a98ec326a45b
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b39b89e-eaaf-444d-adfa-a98ec326a45b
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
correlation: qa-4769a2a5-cf4b-4f7c-b681-a7e568c38559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4769a2a5-cf4b-4f7c-b681-a7e568c38559
Content-Type: application/json

--- request body ---
{"handle":"qa-931b7ef1130f","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4769a2a5-cf4b-4f7c-b681-a7e568c38559
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4769a2a5-cf4b-4f7c-b681-a7e568c38559"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c91e5f6c-e228-42ea-a559-9c507633142f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c91e5f6c-e228-42ea-a559-9c507633142f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c91e5f6c-e228-42ea-a559-9c507633142f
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
correlation: qa-28632017-dcd2-438e-9ef3-b6efe34fcc0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28632017-dcd2-438e-9ef3-b6efe34fcc0a
Content-Type: application/json

--- request body ---
{"handle":"qa-a6f5b51d7cc8","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28632017-dcd2-438e-9ef3-b6efe34fcc0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28632017-dcd2-438e-9ef3-b6efe34fcc0a"}
```
