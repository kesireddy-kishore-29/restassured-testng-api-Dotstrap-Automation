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
| 1 | `POST /v1/accounts` | 201 | 305 | `qa-81b72540-0325-42f0-b15a-285fe6fb696f` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-9efd76b3-5fb8-41bb-8537-5314853a83d3` |
| 3 | `GET /v1/accounts/me` | 200 | 31 | `qa-f3bb50c5-e8c4-43ea-9732-608f2de0e564` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-df3e63c8-49e3-4a94-ac91-4551d6d6d48d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-c2a6e63b-5106-44eb-9f10-bbcc2f64efd8` |
| 6 | `POST /v1/auth/token` | 401 | 24 | `qa-9c9aeecf-bdf8-491b-aca0-c45000378c86` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-81b72540-0325-42f0-b15a-285fe6fb696f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b72540-0325-42f0-b15a-285fe6fb696f
Content-Type: application/json

--- request body ---
{"handle":"qa-9a91e70c96b2","displayName":"QA 9a91e70c96b2","password":"****","region":"eu"}

--- response: 201 in 305 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-81b72540-0325-42f0-b15a-285fe6fb696f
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
Location: /v1/accounts/qa-9a91e70c96b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0a5849f-d435-4b06-a228-5a1583e774bf","handle":"qa-9a91e70c96b2","displayName":"QA 9a91e70c96b2","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.492130015Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9efd76b3-5fb8-41bb-8537-5314853a83d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9efd76b3-5fb8-41bb-8537-5314853a83d3
Content-Type: application/json

--- request body ---
{"handle":"qa-9a91e70c96b2","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-9efd76b3-5fb8-41bb-8537-5314853a83d3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0a5849f-d435-4b06-a228-5a1583e774bf"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3bb50c5-e8c4-43ea-9732-608f2de0e564

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3bb50c5-e8c4-43ea-9732-608f2de0e564
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3bb50c5-e8c4-43ea-9732-608f2de0e564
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

{"id":"acc_e0a5849f-d435-4b06-a228-5a1583e774bf","handle":"qa-9a91e70c96b2","displayName":"QA 9a91e70c96b2","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.492130015Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-df3e63c8-49e3-4a94-ac91-4551d6d6d48d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df3e63c8-49e3-4a94-ac91-4551d6d6d48d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-df3e63c8-49e3-4a94-ac91-4551d6d6d48d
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

{"id":"acc_e0a5849f-d435-4b06-a228-5a1583e774bf","handle":"qa-9a91e70c96b2","displayName":"QA 9a91e70c96b2","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.492130015Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2a6e63b-5106-44eb-9f10-bbcc2f64efd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2a6e63b-5106-44eb-9f10-bbcc2f64efd8
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2a6e63b-5106-44eb-9f10-bbcc2f64efd8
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
correlation: qa-9c9aeecf-bdf8-491b-aca0-c45000378c86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c9aeecf-bdf8-491b-aca0-c45000378c86
Content-Type: application/json

--- request body ---
{"handle":"qa-9a91e70c96b2","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c9aeecf-bdf8-491b-aca0-c45000378c86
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c9aeecf-bdf8-491b-aca0-c45000378c86"}
```
