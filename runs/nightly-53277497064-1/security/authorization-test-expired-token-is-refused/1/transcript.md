# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-c7919c4c-f3b1-4372-a4f6-faae96c107d4` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-d88efb79-c8f0-44fe-b853-d690a77fb260` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-ef09224e-1752-40d1-8ee9-8994d513fd87` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-08c54f94-0d06-49cb-9e9a-e8123597732a` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-78bd2c99-daf2-45b6-b952-c2733d1269b9` |
| 6 | `GET /v1/accounts/me` | 401 | 8 | `qa-ce18cc8d-e246-425e-b3ef-4eb33faf4eff` |
| 7 | `GET /v1/accounts/me` | 401 | 8 | `qa-ceab9628-5f9f-44cd-81c3-9c9ebb56e96f` |
| 8 | `POST /v1/auth/token` | 200 | 18 | `qa-18b3e99a-f16c-4b84-b791-278d94aea628` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-a93a4e3a-2fac-49e9-aa97-1149c1c32570` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-96bb39e9-2a19-47de-9b86-7d70251a390c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7919c4c-f3b1-4372-a4f6-faae96c107d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7919c4c-f3b1-4372-a4f6-faae96c107d4
Content-Type: application/json

--- request body ---
{"handle":"qa-15dc75084213","displayName":"QA 15dc75084213","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7919c4c-f3b1-4372-a4f6-faae96c107d4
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
Location: /v1/accounts/qa-15dc75084213
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e664f800-2cb7-43e5-98c6-aa766cab7986","handle":"qa-15dc75084213","displayName":"QA 15dc75084213","region":"eu","role":"user","createdAt":"2027-01-02T09:19:43.255279706Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d88efb79-c8f0-44fe-b853-d690a77fb260

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d88efb79-c8f0-44fe-b853-d690a77fb260
Content-Type: application/json

--- request body ---
{"handle":"qa-15dc75084213","password":"****","ttlSeconds":1}

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d88efb79-c8f0-44fe-b853-d690a77fb260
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
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_e664f800-2cb7-43e5-98c6-aa766cab7986"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef09224e-1752-40d1-8ee9-8994d513fd87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef09224e-1752-40d1-8ee9-8994d513fd87
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef09224e-1752-40d1-8ee9-8994d513fd87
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

{"id":"acc_e664f800-2cb7-43e5-98c6-aa766cab7986","handle":"qa-15dc75084213","displayName":"QA 15dc75084213","region":"eu","role":"user","createdAt":"2027-01-02T09:19:43.255279706Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-08c54f94-0d06-49cb-9e9a-e8123597732a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08c54f94-0d06-49cb-9e9a-e8123597732a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-08c54f94-0d06-49cb-9e9a-e8123597732a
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

{"id":"acc_e664f800-2cb7-43e5-98c6-aa766cab7986","handle":"qa-15dc75084213","displayName":"QA 15dc75084213","region":"eu","role":"user","createdAt":"2027-01-02T09:19:43.255279706Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-78bd2c99-daf2-45b6-b952-c2733d1269b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78bd2c99-daf2-45b6-b952-c2733d1269b9
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-78bd2c99-daf2-45b6-b952-c2733d1269b9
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
Content-Length: 181

{"id":"acc_e664f800-2cb7-43e5-98c6-aa766cab7986","handle":"qa-15dc75084213","displayName":"QA 15dc75084213","region":"eu","role":"user","createdAt":"2027-01-02T09:19:43.255279706Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce18cc8d-e246-425e-b3ef-4eb33faf4eff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce18cc8d-e246-425e-b3ef-4eb33faf4eff
Content-Type: application/json

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce18cc8d-e246-425e-b3ef-4eb33faf4eff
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
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-ce18cc8d-e246-425e-b3ef-4eb33faf4eff"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-ceab9628-5f9f-44cd-81c3-9c9ebb56e96f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceab9628-5f9f-44cd-81c3-9c9ebb56e96f
Content-Type: application/json

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceab9628-5f9f-44cd-81c3-9c9ebb56e96f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-ceab9628-5f9f-44cd-81c3-9c9ebb56e96f"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-18b3e99a-f16c-4b84-b791-278d94aea628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18b3e99a-f16c-4b84-b791-278d94aea628
Content-Type: application/json

--- request body ---
{"handle":"qa-15dc75084213","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-18b3e99a-f16c-4b84-b791-278d94aea628
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e664f800-2cb7-43e5-98c6-aa766cab7986"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a93a4e3a-2fac-49e9-aa97-1149c1c32570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a93a4e3a-2fac-49e9-aa97-1149c1c32570
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a93a4e3a-2fac-49e9-aa97-1149c1c32570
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-96bb39e9-2a19-47de-9b86-7d70251a390c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96bb39e9-2a19-47de-9b86-7d70251a390c
Content-Type: application/json

--- request body ---
{"handle":"qa-15dc75084213","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96bb39e9-2a19-47de-9b86-7d70251a390c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96bb39e9-2a19-47de-9b86-7d70251a390c"}
```
