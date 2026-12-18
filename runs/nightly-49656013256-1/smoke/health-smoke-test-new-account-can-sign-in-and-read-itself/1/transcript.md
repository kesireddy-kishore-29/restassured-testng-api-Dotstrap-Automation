# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 333 | `qa-a21ddb48-d0da-4698-be01-1aa58e6e3363` |
| 2 | `POST /v1/auth/token` | 200 | 35 | `qa-5de69e39-1962-49a8-a1f3-8bb38c34aec2` |
| 3 | `GET /v1/accounts/me` | 200 | 36 | `qa-feebe522-5aaa-4cbd-a2d6-e95808036c17` |
| 4 | `GET /v1/accounts/me` | 200 | 14 | `qa-cfb8886c-5e88-497b-9b98-733c5c131543` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-1136e4b8-7233-4455-84a1-9188b1425550` |
| 6 | `POST /v1/auth/token` | 401 | 40 | `qa-12e592be-13c5-42ab-9c13-0a24a4175a89` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a21ddb48-d0da-4698-be01-1aa58e6e3363

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a21ddb48-d0da-4698-be01-1aa58e6e3363
Content-Type: application/json

--- request body ---
{"handle":"qa-9e132502241f","displayName":"QA 9e132502241f","password":"****","region":"eu"}

--- response: 201 in 333 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a21ddb48-d0da-4698-be01-1aa58e6e3363
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-9e132502241f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_877bab7a-1842-425b-8082-0e1b442ff835","handle":"qa-9e132502241f","displayName":"QA 9e132502241f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.415979136Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5de69e39-1962-49a8-a1f3-8bb38c34aec2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5de69e39-1962-49a8-a1f3-8bb38c34aec2
Content-Type: application/json

--- request body ---
{"handle":"qa-9e132502241f","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5de69e39-1962-49a8-a1f3-8bb38c34aec2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_877bab7a-1842-425b-8082-0e1b442ff835"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-feebe522-5aaa-4cbd-a2d6-e95808036c17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-feebe522-5aaa-4cbd-a2d6-e95808036c17
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-feebe522-5aaa-4cbd-a2d6-e95808036c17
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

{"id":"acc_877bab7a-1842-425b-8082-0e1b442ff835","handle":"qa-9e132502241f","displayName":"QA 9e132502241f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.415979136Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-cfb8886c-5e88-497b-9b98-733c5c131543

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb8886c-5e88-497b-9b98-733c5c131543
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfb8886c-5e88-497b-9b98-733c5c131543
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
Content-Length: 181

{"id":"acc_877bab7a-1842-425b-8082-0e1b442ff835","handle":"qa-9e132502241f","displayName":"QA 9e132502241f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.415979136Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1136e4b8-7233-4455-84a1-9188b1425550

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1136e4b8-7233-4455-84a1-9188b1425550
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1136e4b8-7233-4455-84a1-9188b1425550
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-12e592be-13c5-42ab-9c13-0a24a4175a89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12e592be-13c5-42ab-9c13-0a24a4175a89
Content-Type: application/json

--- request body ---
{"handle":"qa-9e132502241f","password":"****"}

--- response: 401 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12e592be-13c5-42ab-9c13-0a24a4175a89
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12e592be-13c5-42ab-9c13-0a24a4175a89"}
```
