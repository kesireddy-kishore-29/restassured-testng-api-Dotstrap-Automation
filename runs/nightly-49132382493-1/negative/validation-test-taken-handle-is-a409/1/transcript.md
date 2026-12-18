# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 351 | `qa-57273a57-b78d-4543-b161-7624b9864c49` |
| 2 | `POST /v1/accounts` | 409 | 14 | `qa-5a52747a-25a2-44d2-9494-c04d2bf2eb96` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-506aa863-f162-495d-9c9e-065bb5e26685` |
| 4 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-9ecbe570-7386-402d-97a1-5d7e87e963b4` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-928ffd4d-8633-42b5-bc06-8d946414c4d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57273a57-b78d-4543-b161-7624b9864c49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57273a57-b78d-4543-b161-7624b9864c49
Content-Type: application/json

--- request body ---
{"handle":"qa-fc64e7f3b200","displayName":"QA fc64e7f3b200","password":"****","region":"eu"}

--- response: 201 in 351 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-57273a57-b78d-4543-b161-7624b9864c49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-fc64e7f3b200
X-Served-Region: eu
Content-Length: 181

{"id":"acc_59a0fc7c-576d-4671-8da9-96e96842b88c","handle":"qa-fc64e7f3b200","displayName":"QA fc64e7f3b200","region":"eu","role":"user","createdAt":"2026-12-13T16:11:32.962031874Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5a52747a-25a2-44d2-9494-c04d2bf2eb96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a52747a-25a2-44d2-9494-c04d2bf2eb96
Content-Type: application/json

--- request body ---
{"handle":"qa-fc64e7f3b200","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a52747a-25a2-44d2-9494-c04d2bf2eb96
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
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-fc64e7f3b200' is in use.","instance":"/v1/accounts","correlationId":"qa-5a52747a-25a2-44d2-9494-c04d2bf2eb96"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-506aa863-f162-495d-9c9e-065bb5e26685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-506aa863-f162-495d-9c9e-065bb5e26685
Content-Type: application/json

--- request body ---
{"handle":"qa-fc64e7f3b200","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-506aa863-f162-495d-9c9e-065bb5e26685
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_59a0fc7c-576d-4671-8da9-96e96842b88c"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ecbe570-7386-402d-97a1-5d7e87e963b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ecbe570-7386-402d-97a1-5d7e87e963b4
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ecbe570-7386-402d-97a1-5d7e87e963b4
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-928ffd4d-8633-42b5-bc06-8d946414c4d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-928ffd4d-8633-42b5-bc06-8d946414c4d3
Content-Type: application/json

--- request body ---
{"handle":"qa-fc64e7f3b200","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-928ffd4d-8633-42b5-bc06-8d946414c4d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-928ffd4d-8633-42b5-bc06-8d946414c4d3"}
```
