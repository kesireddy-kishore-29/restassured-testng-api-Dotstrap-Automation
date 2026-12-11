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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-89a0aa30-e9b4-4e76-858c-6004c7415167` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-23f30af8-1c32-46c1-a845-473e563a18e2` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-fa151f5c-b4e9-45ea-9be8-3750e61bc917` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-ae2b1e38-3381-492c-b9a7-07e026ea63b5` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-a3a0adc2-032c-43f4-85fb-46525ff8cdd3` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-244bd1b6-ad88-4c57-9435-57fd18daedc9` |
| 7 | `POST /v1/auth/token` | 200 | 16 | `qa-87970863-8fb0-483c-a7f2-a06c8e24497a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-8fab517e-e017-4d70-b208-bc40c029137c` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-eff1a02f-33c6-41c2-88b8-ffa7b48b2f3b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-fd971061-eb81-4f77-945d-29d636264e67` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-c16da897-e688-4cec-910e-d4a4ee195f73` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89a0aa30-e9b4-4e76-858c-6004c7415167

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89a0aa30-e9b4-4e76-858c-6004c7415167
Content-Type: application/json

--- request body ---
{"handle":"qa-1c34cc7502ac","displayName":"QA 1c34cc7502ac","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-89a0aa30-e9b4-4e76-858c-6004c7415167
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-1c34cc7502ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_287645ad-9bed-4551-b114-2f5fc41e56be","handle":"qa-1c34cc7502ac","displayName":"QA 1c34cc7502ac","region":"eu","role":"user","createdAt":"2026-12-09T15:03:24.469639481Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-23f30af8-1c32-46c1-a845-473e563a18e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23f30af8-1c32-46c1-a845-473e563a18e2
Content-Type: application/json

--- request body ---
{"handle":"qa-8e3e425bde95","displayName":"QA 8e3e425bde95","password":"****","region":"us"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-23f30af8-1c32-46c1-a845-473e563a18e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-8e3e425bde95
X-Served-Region: us
Content-Length: 181

{"id":"acc_d22f09b9-d426-4790-b945-9a79b3725c91","handle":"qa-8e3e425bde95","displayName":"QA 8e3e425bde95","region":"us","role":"user","createdAt":"2026-12-09T15:03:24.493336685Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa151f5c-b4e9-45ea-9be8-3750e61bc917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa151f5c-b4e9-45ea-9be8-3750e61bc917
Content-Type: application/json

--- request body ---
{"handle":"qa-1c34cc7502ac","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa151f5c-b4e9-45ea-9be8-3750e61bc917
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_287645ad-9bed-4551-b114-2f5fc41e56be"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-8e3e425bde95
correlation: qa-ae2b1e38-3381-492c-b9a7-07e026ea63b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae2b1e38-3381-492c-b9a7-07e026ea63b5
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae2b1e38-3381-492c-b9a7-07e026ea63b5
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

{"handle":"qa-8e3e425bde95","displayName":"QA 8e3e425bde95","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-8e3e425bde95
correlation: qa-a3a0adc2-032c-43f4-85fb-46525ff8cdd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3a0adc2-032c-43f4-85fb-46525ff8cdd3
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3a0adc2-032c-43f4-85fb-46525ff8cdd3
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

{"handle":"qa-8e3e425bde95","displayName":"QA 8e3e425bde95","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-8e3e425bde95
correlation: qa-244bd1b6-ad88-4c57-9435-57fd18daedc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244bd1b6-ad88-4c57-9435-57fd18daedc9
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-244bd1b6-ad88-4c57-9435-57fd18daedc9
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

{"handle":"qa-8e3e425bde95","displayName":"QA 8e3e425bde95","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-87970863-8fb0-483c-a7f2-a06c8e24497a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87970863-8fb0-483c-a7f2-a06c8e24497a
Content-Type: application/json

--- request body ---
{"handle":"qa-8e3e425bde95","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-87970863-8fb0-483c-a7f2-a06c8e24497a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d22f09b9-d426-4790-b945-9a79b3725c91"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fab517e-e017-4d70-b208-bc40c029137c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fab517e-e017-4d70-b208-bc40c029137c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fab517e-e017-4d70-b208-bc40c029137c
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
correlation: qa-eff1a02f-33c6-41c2-88b8-ffa7b48b2f3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eff1a02f-33c6-41c2-88b8-ffa7b48b2f3b
Content-Type: application/json

--- request body ---
{"handle":"qa-8e3e425bde95","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eff1a02f-33c6-41c2-88b8-ffa7b48b2f3b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eff1a02f-33c6-41c2-88b8-ffa7b48b2f3b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd971061-eb81-4f77-945d-29d636264e67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd971061-eb81-4f77-945d-29d636264e67
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd971061-eb81-4f77-945d-29d636264e67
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
correlation: qa-c16da897-e688-4cec-910e-d4a4ee195f73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c16da897-e688-4cec-910e-d4a4ee195f73
Content-Type: application/json

--- request body ---
{"handle":"qa-1c34cc7502ac","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c16da897-e688-4cec-910e-d4a4ee195f73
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c16da897-e688-4cec-910e-d4a4ee195f73"}
```
