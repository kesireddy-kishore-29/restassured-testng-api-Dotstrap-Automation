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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-054d7557-ad96-4e04-bae9-fd992cc14b7b` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-6f7970f8-3acb-4ee8-af46-b610c76c73fb` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-de3cc4e0-fdba-4bf0-b1c5-16ecf4d29b00` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-baeab1bb-2161-4c07-94fd-96d5b3fc729a` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-832642ff-6ae7-4436-8e5c-63d8f8eb47eb` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-ccba4b15-c912-47fb-a5fb-0a10d1c8401f` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-95c33aa5-6a44-4d78-bb9f-c37afbc44dcb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-a36e7b54-ca13-4eec-92dc-8def6cbb2d80` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-f47fec72-cf16-4589-9e2f-48c8febe65e7` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6a7ff6bb-24c8-47a0-a68d-49ec069e19a5` |
| 11 | `POST /v1/auth/token` | 401 | 24 | `qa-b6fe967b-5f13-4c86-9fee-01d590e80f59` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-054d7557-ad96-4e04-bae9-fd992cc14b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-054d7557-ad96-4e04-bae9-fd992cc14b7b
Content-Type: application/json

--- request body ---
{"handle":"qa-825cbc0e6eb2","displayName":"QA 825cbc0e6eb2","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-054d7557-ad96-4e04-bae9-fd992cc14b7b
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
Location: /v1/accounts/qa-825cbc0e6eb2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97a7d9b1-d6ca-4511-b3a4-1ffa50c149b3","handle":"qa-825cbc0e6eb2","displayName":"QA 825cbc0e6eb2","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.975854701Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6f7970f8-3acb-4ee8-af46-b610c76c73fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f7970f8-3acb-4ee8-af46-b610c76c73fb
Content-Type: application/json

--- request body ---
{"handle":"qa-442f58c9ceec","displayName":"QA 442f58c9ceec","password":"****","region":"us"}

--- response: 201 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f7970f8-3acb-4ee8-af46-b610c76c73fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-442f58c9ceec
X-Served-Region: us
Content-Length: 181

{"id":"acc_0a7caa0b-85e9-46be-8de3-8d48d29a19b3","handle":"qa-442f58c9ceec","displayName":"QA 442f58c9ceec","region":"us","role":"user","createdAt":"2026-12-31T09:35:26.996722707Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de3cc4e0-fdba-4bf0-b1c5-16ecf4d29b00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de3cc4e0-fdba-4bf0-b1c5-16ecf4d29b00
Content-Type: application/json

--- request body ---
{"handle":"qa-825cbc0e6eb2","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-de3cc4e0-fdba-4bf0-b1c5-16ecf4d29b00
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97a7d9b1-d6ca-4511-b3a4-1ffa50c149b3"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-442f58c9ceec
correlation: qa-baeab1bb-2161-4c07-94fd-96d5b3fc729a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baeab1bb-2161-4c07-94fd-96d5b3fc729a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-baeab1bb-2161-4c07-94fd-96d5b3fc729a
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

{"handle":"qa-442f58c9ceec","displayName":"QA 442f58c9ceec","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-442f58c9ceec
correlation: qa-832642ff-6ae7-4436-8e5c-63d8f8eb47eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-832642ff-6ae7-4436-8e5c-63d8f8eb47eb
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-832642ff-6ae7-4436-8e5c-63d8f8eb47eb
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

{"handle":"qa-442f58c9ceec","displayName":"QA 442f58c9ceec","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-442f58c9ceec
correlation: qa-ccba4b15-c912-47fb-a5fb-0a10d1c8401f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccba4b15-c912-47fb-a5fb-0a10d1c8401f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccba4b15-c912-47fb-a5fb-0a10d1c8401f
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

{"handle":"qa-442f58c9ceec","displayName":"QA 442f58c9ceec","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-95c33aa5-6a44-4d78-bb9f-c37afbc44dcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95c33aa5-6a44-4d78-bb9f-c37afbc44dcb
Content-Type: application/json

--- request body ---
{"handle":"qa-442f58c9ceec","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-95c33aa5-6a44-4d78-bb9f-c37afbc44dcb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a7caa0b-85e9-46be-8de3-8d48d29a19b3"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a36e7b54-ca13-4eec-92dc-8def6cbb2d80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a36e7b54-ca13-4eec-92dc-8def6cbb2d80
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a36e7b54-ca13-4eec-92dc-8def6cbb2d80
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
correlation: qa-f47fec72-cf16-4589-9e2f-48c8febe65e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f47fec72-cf16-4589-9e2f-48c8febe65e7
Content-Type: application/json

--- request body ---
{"handle":"qa-442f58c9ceec","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f47fec72-cf16-4589-9e2f-48c8febe65e7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f47fec72-cf16-4589-9e2f-48c8febe65e7"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a7ff6bb-24c8-47a0-a68d-49ec069e19a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a7ff6bb-24c8-47a0-a68d-49ec069e19a5
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a7ff6bb-24c8-47a0-a68d-49ec069e19a5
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
correlation: qa-b6fe967b-5f13-4c86-9fee-01d590e80f59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6fe967b-5f13-4c86-9fee-01d590e80f59
Content-Type: application/json

--- request body ---
{"handle":"qa-825cbc0e6eb2","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6fe967b-5f13-4c86-9fee-01d590e80f59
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b6fe967b-5f13-4c86-9fee-01d590e80f59"}
```
