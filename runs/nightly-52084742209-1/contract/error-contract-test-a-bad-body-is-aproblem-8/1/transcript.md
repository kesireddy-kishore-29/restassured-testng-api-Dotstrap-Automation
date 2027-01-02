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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-bcdda704-fb56-44fc-9cb2-569e9052c3fb` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-b6342e05-c412-4e71-8a47-e6f6b1029fc5` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-435b4929-3052-4e9a-8ad7-6d240196c716` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-35740e22-2034-4fce-b8f7-c364bb396398` |
| 5 | `PATCH /v1/accounts/me` | 422 | 15 | `qa-8a52039b-b6e6-4a18-9683-14e48f59f578` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-f055a5e7-4af5-4a51-a6a0-d0dc9951326e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-38a4820e-e035-4266-ba46-0e1a4f710dd3` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-c985c357-b43c-44de-b0ba-9656c3c70957` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-7ea8800b-0b66-4515-a21a-fa705171963c` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-063a3676-ae58-46ce-a852-0163d90960e4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bcdda704-fb56-44fc-9cb2-569e9052c3fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcdda704-fb56-44fc-9cb2-569e9052c3fb
Content-Type: application/json

--- request body ---
{"handle":"qa-7d9a091139a1","displayName":"QA 7d9a091139a1","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcdda704-fb56-44fc-9cb2-569e9052c3fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 9
Location: /v1/accounts/qa-7d9a091139a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_519ce5ff-1e1f-49e7-bf4c-c26832b15ca0","handle":"qa-7d9a091139a1","displayName":"QA 7d9a091139a1","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.821434821Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b6342e05-c412-4e71-8a47-e6f6b1029fc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6342e05-c412-4e71-8a47-e6f6b1029fc5
Content-Type: application/json

--- request body ---
{"handle":"qa-14053c591e95","displayName":"QA 14053c591e95","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6342e05-c412-4e71-8a47-e6f6b1029fc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 9
Location: /v1/accounts/qa-14053c591e95
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1042e35-3796-424e-b653-96efd82482b7","handle":"qa-14053c591e95","displayName":"QA 14053c591e95","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.878409433Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-435b4929-3052-4e9a-8ad7-6d240196c716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435b4929-3052-4e9a-8ad7-6d240196c716
Content-Type: application/json

--- request body ---
{"handle":"qa-7d9a091139a1","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-435b4929-3052-4e9a-8ad7-6d240196c716
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_519ce5ff-1e1f-49e7-bf4c-c26832b15ca0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-35740e22-2034-4fce-b8f7-c364bb396398

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35740e22-2034-4fce-b8f7-c364bb396398
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-14053c591e95","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-35740e22-2034-4fce-b8f7-c364bb396398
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
Location: /v1/conversations/cnv_d1f06435-e7e6-4e68-93bc-1a6c47932c0e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1f06435-e7e6-4e68-93bc-1a6c47932c0e","subject":"Error contract","status":"open","region":"eu","participants":["qa-7d9a091139a1","qa-14053c591e95"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.970604304Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-8a52039b-b6e6-4a18-9683-14e48f59f578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a52039b-b6e6-4a18-9683-14e48f59f578
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a52039b-b6e6-4a18-9683-14e48f59f578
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-8a52039b-b6e6-4a18-9683-14e48f59f578","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f055a5e7-4af5-4a51-a6a0-d0dc9951326e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f055a5e7-4af5-4a51-a6a0-d0dc9951326e
Content-Type: application/json

--- request body ---
{"handle":"qa-14053c591e95","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f055a5e7-4af5-4a51-a6a0-d0dc9951326e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1042e35-3796-424e-b653-96efd82482b7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38a4820e-e035-4266-ba46-0e1a4f710dd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38a4820e-e035-4266-ba46-0e1a4f710dd3
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38a4820e-e035-4266-ba46-0e1a4f710dd3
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
correlation: qa-c985c357-b43c-44de-b0ba-9656c3c70957

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c985c357-b43c-44de-b0ba-9656c3c70957
Content-Type: application/json

--- request body ---
{"handle":"qa-14053c591e95","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c985c357-b43c-44de-b0ba-9656c3c70957
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c985c357-b43c-44de-b0ba-9656c3c70957"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ea8800b-0b66-4515-a21a-fa705171963c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ea8800b-0b66-4515-a21a-fa705171963c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ea8800b-0b66-4515-a21a-fa705171963c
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
correlation: qa-063a3676-ae58-46ce-a852-0163d90960e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063a3676-ae58-46ce-a852-0163d90960e4
Content-Type: application/json

--- request body ---
{"handle":"qa-7d9a091139a1","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-063a3676-ae58-46ce-a852-0163d90960e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-063a3676-ae58-46ce-a852-0163d90960e4"}
```
