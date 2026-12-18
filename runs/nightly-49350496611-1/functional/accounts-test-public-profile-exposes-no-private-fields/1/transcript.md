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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-1875bab4-1b54-4fca-b775-ecd5badd977a` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-53a67ab5-172d-4e92-bcfa-457573a34fd7` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-d43406e0-97e4-4249-9f2d-9b71d80ccd0b` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-907bda82-a194-4f29-ae31-f0bb52c00d11` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-0339daaa-bd52-4b55-87ab-9a7fca1705af` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-4f1b4e86-8e42-4c7e-880f-dba417dd70c8` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-b8fdddaf-5571-4f6f-8251-b8e7526889ed` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-02c1caa2-23c1-4066-ac77-406333dbabeb` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-72a9ea5c-73d6-4af7-ac55-666c9002a5fa` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-2b4c0c0c-f3bb-4989-afb4-7a2aff6551b4` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-88ad35af-ff32-4f0f-95c7-4fc4a4de4098` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1875bab4-1b54-4fca-b775-ecd5badd977a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1875bab4-1b54-4fca-b775-ecd5badd977a
Content-Type: application/json

--- request body ---
{"handle":"qa-c18bc5ec696e","displayName":"QA c18bc5ec696e","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-1875bab4-1b54-4fca-b775-ecd5badd977a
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
Location: /v1/accounts/qa-c18bc5ec696e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd71cb74-d562-4ead-8fb4-a8954b720260","handle":"qa-c18bc5ec696e","displayName":"QA c18bc5ec696e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:27.948828634Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53a67ab5-172d-4e92-bcfa-457573a34fd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a67ab5-172d-4e92-bcfa-457573a34fd7
Content-Type: application/json

--- request body ---
{"handle":"qa-683d921fec21","displayName":"QA 683d921fec21","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-53a67ab5-172d-4e92-bcfa-457573a34fd7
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
Location: /v1/accounts/qa-683d921fec21
X-Served-Region: us
Content-Length: 181

{"id":"acc_e6e4d43a-7acd-4bff-aab8-3e017d8b3be5","handle":"qa-683d921fec21","displayName":"QA 683d921fec21","region":"us","role":"user","createdAt":"2026-12-14T17:40:27.981154968Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d43406e0-97e4-4249-9f2d-9b71d80ccd0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d43406e0-97e4-4249-9f2d-9b71d80ccd0b
Content-Type: application/json

--- request body ---
{"handle":"qa-c18bc5ec696e","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d43406e0-97e4-4249-9f2d-9b71d80ccd0b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd71cb74-d562-4ead-8fb4-a8954b720260"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-683d921fec21
correlation: qa-907bda82-a194-4f29-ae31-f0bb52c00d11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-907bda82-a194-4f29-ae31-f0bb52c00d11
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-907bda82-a194-4f29-ae31-f0bb52c00d11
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

{"handle":"qa-683d921fec21","displayName":"QA 683d921fec21","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-683d921fec21
correlation: qa-0339daaa-bd52-4b55-87ab-9a7fca1705af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0339daaa-bd52-4b55-87ab-9a7fca1705af
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0339daaa-bd52-4b55-87ab-9a7fca1705af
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

{"handle":"qa-683d921fec21","displayName":"QA 683d921fec21","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-683d921fec21
correlation: qa-4f1b4e86-8e42-4c7e-880f-dba417dd70c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f1b4e86-8e42-4c7e-880f-dba417dd70c8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f1b4e86-8e42-4c7e-880f-dba417dd70c8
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

{"handle":"qa-683d921fec21","displayName":"QA 683d921fec21","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b8fdddaf-5571-4f6f-8251-b8e7526889ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8fdddaf-5571-4f6f-8251-b8e7526889ed
Content-Type: application/json

--- request body ---
{"handle":"qa-683d921fec21","password":"****"}

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8fdddaf-5571-4f6f-8251-b8e7526889ed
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6e4d43a-7acd-4bff-aab8-3e017d8b3be5"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02c1caa2-23c1-4066-ac77-406333dbabeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02c1caa2-23c1-4066-ac77-406333dbabeb
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02c1caa2-23c1-4066-ac77-406333dbabeb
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
correlation: qa-72a9ea5c-73d6-4af7-ac55-666c9002a5fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72a9ea5c-73d6-4af7-ac55-666c9002a5fa
Content-Type: application/json

--- request body ---
{"handle":"qa-683d921fec21","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72a9ea5c-73d6-4af7-ac55-666c9002a5fa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72a9ea5c-73d6-4af7-ac55-666c9002a5fa"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b4c0c0c-f3bb-4989-afb4-7a2aff6551b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b4c0c0c-f3bb-4989-afb4-7a2aff6551b4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b4c0c0c-f3bb-4989-afb4-7a2aff6551b4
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
correlation: qa-88ad35af-ff32-4f0f-95c7-4fc4a4de4098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ad35af-ff32-4f0f-95c7-4fc4a4de4098
Content-Type: application/json

--- request body ---
{"handle":"qa-c18bc5ec696e","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88ad35af-ff32-4f0f-95c7-4fc4a4de4098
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88ad35af-ff32-4f0f-95c7-4fc4a4de4098"}
```
