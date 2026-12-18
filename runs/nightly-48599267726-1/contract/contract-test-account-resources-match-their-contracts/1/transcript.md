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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-28dc1760-a5d9-4320-9bb9-b86f22bdba8a` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-c1d0b60a-dc4b-4805-8949-40534efc0a9a` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-a98877f9-d53d-422d-bf2f-c413bf2df419` |
| 4 | `POST /v1/auth/token` | 200 | 11 | `qa-9b9b9434-000a-4071-b6c6-69b7c86213d3` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-922cbbb2-c9ca-417c-a375-7702277dcd91` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 17 | `qa-454801e4-aa7a-479d-8f75-0a80b4caea06` |
| 7 | `POST /v1/auth/token` | 200 | 17 | `qa-f4ff3fa6-8a47-4c19-8c13-497ee6edb5a6` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-5b30cb40-38b8-4976-ae88-ca9d9bdd9fa7` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-9042df72-bfca-4c80-9982-d2e7bea644d7` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-32d81bab-a50c-4c86-b595-6a98d8c9cdee` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-68c57105-abb4-44dd-87ea-c440eac21b0d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-28dc1760-a5d9-4320-9bb9-b86f22bdba8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28dc1760-a5d9-4320-9bb9-b86f22bdba8a
Content-Type: application/json

--- request body ---
{"handle":"qa-c5bbd68d326e","displayName":"QA c5bbd68d326e","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-28dc1760-a5d9-4320-9bb9-b86f22bdba8a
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
Location: /v1/accounts/qa-c5bbd68d326e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b2a46a1-4581-4ff2-82dc-93cec8c815d9","handle":"qa-c5bbd68d326e","displayName":"QA c5bbd68d326e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.832291625Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c1d0b60a-dc4b-4805-8949-40534efc0a9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1d0b60a-dc4b-4805-8949-40534efc0a9a
Content-Type: application/json

--- request body ---
{"handle":"qa-c066a743dbfc","displayName":"QA c066a743dbfc","password":"****","region":"us"}

--- response: 201 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1d0b60a-dc4b-4805-8949-40534efc0a9a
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
Location: /v1/accounts/qa-c066a743dbfc
X-Served-Region: us
Content-Length: 181

{"id":"acc_924abae4-5fb5-4b16-b7ae-6eec81dbd05f","handle":"qa-c066a743dbfc","displayName":"QA c066a743dbfc","region":"us","role":"user","createdAt":"2026-12-10T16:58:07.853271335Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a98877f9-d53d-422d-bf2f-c413bf2df419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a98877f9-d53d-422d-bf2f-c413bf2df419
Content-Type: application/json

--- request body ---
{"handle":"qa-c5bbd68d326e","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-a98877f9-d53d-422d-bf2f-c413bf2df419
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b2a46a1-4581-4ff2-82dc-93cec8c815d9"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9b9b9434-000a-4071-b6c6-69b7c86213d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b9b9434-000a-4071-b6c6-69b7c86213d3
Content-Type: application/json

--- request body ---
{"handle":"qa-c5bbd68d326e","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b9b9434-000a-4071-b6c6-69b7c86213d3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b2a46a1-4581-4ff2-82dc-93cec8c815d9"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-922cbbb2-c9ca-417c-a375-7702277dcd91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922cbbb2-c9ca-417c-a375-7702277dcd91
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-922cbbb2-c9ca-417c-a375-7702277dcd91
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

{"id":"acc_8b2a46a1-4581-4ff2-82dc-93cec8c815d9","handle":"qa-c5bbd68d326e","displayName":"QA c5bbd68d326e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.832291625Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-c066a743dbfc
correlation: qa-454801e4-aa7a-479d-8f75-0a80b4caea06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-454801e4-aa7a-479d-8f75-0a80b4caea06
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-454801e4-aa7a-479d-8f75-0a80b4caea06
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

{"handle":"qa-c066a743dbfc","displayName":"QA c066a743dbfc","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f4ff3fa6-8a47-4c19-8c13-497ee6edb5a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ff3fa6-8a47-4c19-8c13-497ee6edb5a6
Content-Type: application/json

--- request body ---
{"handle":"qa-c066a743dbfc","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ff3fa6-8a47-4c19-8c13-497ee6edb5a6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_924abae4-5fb5-4b16-b7ae-6eec81dbd05f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b30cb40-38b8-4976-ae88-ca9d9bdd9fa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b30cb40-38b8-4976-ae88-ca9d9bdd9fa7
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b30cb40-38b8-4976-ae88-ca9d9bdd9fa7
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
correlation: qa-9042df72-bfca-4c80-9982-d2e7bea644d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9042df72-bfca-4c80-9982-d2e7bea644d7
Content-Type: application/json

--- request body ---
{"handle":"qa-c066a743dbfc","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9042df72-bfca-4c80-9982-d2e7bea644d7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9042df72-bfca-4c80-9982-d2e7bea644d7"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32d81bab-a50c-4c86-b595-6a98d8c9cdee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32d81bab-a50c-4c86-b595-6a98d8c9cdee
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32d81bab-a50c-4c86-b595-6a98d8c9cdee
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
correlation: qa-68c57105-abb4-44dd-87ea-c440eac21b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68c57105-abb4-44dd-87ea-c440eac21b0d
Content-Type: application/json

--- request body ---
{"handle":"qa-c5bbd68d326e","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68c57105-abb4-44dd-87ea-c440eac21b0d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68c57105-abb4-44dd-87ea-c440eac21b0d"}
```
