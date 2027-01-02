# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 435 | `qa-b6be38f9-af68-4fa3-8ccd-71c82c6c3e2c` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-f57689f2-e1f7-4b73-88b8-0ca9bd907623` |
| 3 | `POST /v1/auth/token` | 200 | 57 | `qa-8919de6f-612b-4007-8b96-3ca8efdd7b47` |
| 4 | `POST /v1/conversations` | 201 | 75 | `qa-35f463a8-54a5-4390-a6d6-eb9e715992c6` |
| 5 | `GET /v1/accounts/me` | 503 | 19 | `qa-13493a81-5c92-43d4-8b3f-2162f0afc9b3` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-c6460863-4273-4c29-b0ef-4df980d4fcd4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-91cff0cf-ba03-4ff5-9fc9-eec7bda4f6a9` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-2921e151-ecc7-44f9-99a2-ebc54d6e17b1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-34a2a1f8-d082-4b71-9621-105ed89b3137` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-8890f601-f2ca-4e90-87bc-1c5059961d5d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6be38f9-af68-4fa3-8ccd-71c82c6c3e2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6be38f9-af68-4fa3-8ccd-71c82c6c3e2c
Content-Type: application/json

--- request body ---
{"handle":"qa-efe091560fa8","displayName":"QA efe091560fa8","password":"****","region":"eu"}

--- response: 201 in 435 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6be38f9-af68-4fa3-8ccd-71c82c6c3e2c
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
Location: /v1/accounts/qa-efe091560fa8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4958da06-9f79-482f-b035-034e191019be","handle":"qa-efe091560fa8","displayName":"QA efe091560fa8","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.786747317Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f57689f2-e1f7-4b73-88b8-0ca9bd907623

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f57689f2-e1f7-4b73-88b8-0ca9bd907623
Content-Type: application/json

--- request body ---
{"handle":"qa-bc2efb7f87fe","displayName":"QA bc2efb7f87fe","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f57689f2-e1f7-4b73-88b8-0ca9bd907623
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-bc2efb7f87fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_accdd799-5f8c-4265-b334-48833fff297b","handle":"qa-bc2efb7f87fe","displayName":"QA bc2efb7f87fe","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.144435651Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8919de6f-612b-4007-8b96-3ca8efdd7b47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8919de6f-612b-4007-8b96-3ca8efdd7b47
Content-Type: application/json

--- request body ---
{"handle":"qa-efe091560fa8","password":"****"}

--- response: 200 in 57 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-8919de6f-612b-4007-8b96-3ca8efdd7b47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4958da06-9f79-482f-b035-034e191019be"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-35f463a8-54a5-4390-a6d6-eb9e715992c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35f463a8-54a5-4390-a6d6-eb9e715992c6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bc2efb7f87fe","subject":"Error contract","message":"Hi"}

--- response: 201 in 75 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-35f463a8-54a5-4390-a6d6-eb9e715992c6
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
Location: /v1/conversations/cnv_b9f8c691-7126-429d-a344-c0e2cafb9df7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b9f8c691-7126-429d-a344-c0e2cafb9df7","subject":"Error contract","status":"open","region":"eu","participants":["qa-efe091560fa8","qa-bc2efb7f87fe"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.334105439Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-13493a81-5c92-43d4-8b3f-2162f0afc9b3

--- request headers ---
Accept: application/json
X-Fault-Key: 2f5e2a9e-81dd-444f-9d99-a3655057499a
X-Fault: unavailable-once
X-Correlation-Id: qa-13493a81-5c92-43d4-8b3f-2162f0afc9b3
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13493a81-5c92-43d4-8b3f-2162f0afc9b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-13493a81-5c92-43d4-8b3f-2162f0afc9b3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c6460863-4273-4c29-b0ef-4df980d4fcd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6460863-4273-4c29-b0ef-4df980d4fcd4
Content-Type: application/json

--- request body ---
{"handle":"qa-bc2efb7f87fe","password":"****"}

--- response: 200 in 43 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6460863-4273-4c29-b0ef-4df980d4fcd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_accdd799-5f8c-4265-b334-48833fff297b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91cff0cf-ba03-4ff5-9fc9-eec7bda4f6a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91cff0cf-ba03-4ff5-9fc9-eec7bda4f6a9
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91cff0cf-ba03-4ff5-9fc9-eec7bda4f6a9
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
correlation: qa-2921e151-ecc7-44f9-99a2-ebc54d6e17b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2921e151-ecc7-44f9-99a2-ebc54d6e17b1
Content-Type: application/json

--- request body ---
{"handle":"qa-bc2efb7f87fe","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2921e151-ecc7-44f9-99a2-ebc54d6e17b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2921e151-ecc7-44f9-99a2-ebc54d6e17b1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-34a2a1f8-d082-4b71-9621-105ed89b3137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34a2a1f8-d082-4b71-9621-105ed89b3137
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-34a2a1f8-d082-4b71-9621-105ed89b3137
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8890f601-f2ca-4e90-87bc-1c5059961d5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8890f601-f2ca-4e90-87bc-1c5059961d5d
Content-Type: application/json

--- request body ---
{"handle":"qa-efe091560fa8","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8890f601-f2ca-4e90-87bc-1c5059961d5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8890f601-f2ca-4e90-87bc-1c5059961d5d"}
```
