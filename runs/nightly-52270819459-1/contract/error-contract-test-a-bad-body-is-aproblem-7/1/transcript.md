# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-afac3f13-1de0-4bdd-8c8c-fab3966d172e` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-670db5e6-ad8b-4d80-9ee4-cc1431c4af4f` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-02910b1c-fac4-4ae0-9c0e-8490f5644f9d` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-c798ac5f-b8fb-48fd-987f-f9945556d393` |
| 5 | `PATCH /v1/accounts/me` | 415 | 13 | `qa-b789cc04-5964-4225-be5f-03bed200ed22` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-325e9fb0-44f0-4dad-9bdb-85bf2f195e9a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-511173bd-e20a-45e3-9285-754b10ca645c` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-61661985-1675-4654-9d5a-67555a7722e8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-1ca96def-7348-429f-9b9b-43f20d0cd04c` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-f61faeca-b3b5-4a6d-b81a-d515cc012be4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-afac3f13-1de0-4bdd-8c8c-fab3966d172e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afac3f13-1de0-4bdd-8c8c-fab3966d172e
Content-Type: application/json

--- request body ---
{"handle":"qa-d304593bff05","displayName":"QA d304593bff05","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-afac3f13-1de0-4bdd-8c8c-fab3966d172e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Location: /v1/accounts/qa-d304593bff05
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd587ad0-c7fb-41d3-8343-26e8c095328a","handle":"qa-d304593bff05","displayName":"QA d304593bff05","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.883265287Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-670db5e6-ad8b-4d80-9ee4-cc1431c4af4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-670db5e6-ad8b-4d80-9ee4-cc1431c4af4f
Content-Type: application/json

--- request body ---
{"handle":"qa-162691a99699","displayName":"QA 162691a99699","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-670db5e6-ad8b-4d80-9ee4-cc1431c4af4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Location: /v1/accounts/qa-162691a99699
X-Served-Region: eu
Content-Length: 181

{"id":"acc_530dc177-71d7-4498-9a80-a2101187266f","handle":"qa-162691a99699","displayName":"QA 162691a99699","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.943169449Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-02910b1c-fac4-4ae0-9c0e-8490f5644f9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02910b1c-fac4-4ae0-9c0e-8490f5644f9d
Content-Type: application/json

--- request body ---
{"handle":"qa-d304593bff05","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-02910b1c-fac4-4ae0-9c0e-8490f5644f9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd587ad0-c7fb-41d3-8343-26e8c095328a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c798ac5f-b8fb-48fd-987f-f9945556d393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c798ac5f-b8fb-48fd-987f-f9945556d393
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-162691a99699","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c798ac5f-b8fb-48fd-987f-f9945556d393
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
Location: /v1/conversations/cnv_70c51fe9-a541-48e2-aad1-4e3c4d9d080c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_70c51fe9-a541-48e2-aad1-4e3c4d9d080c","subject":"Error contract","status":"open","region":"eu","participants":["qa-d304593bff05","qa-162691a99699"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.064052771Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-b789cc04-5964-4225-be5f-03bed200ed22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b789cc04-5964-4225-be5f-03bed200ed22
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b789cc04-5964-4225-be5f-03bed200ed22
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-b789cc04-5964-4225-be5f-03bed200ed22"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-325e9fb0-44f0-4dad-9bdb-85bf2f195e9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-325e9fb0-44f0-4dad-9bdb-85bf2f195e9a
Content-Type: application/json

--- request body ---
{"handle":"qa-162691a99699","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-325e9fb0-44f0-4dad-9bdb-85bf2f195e9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_530dc177-71d7-4498-9a80-a2101187266f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-511173bd-e20a-45e3-9285-754b10ca645c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-511173bd-e20a-45e3-9285-754b10ca645c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-511173bd-e20a-45e3-9285-754b10ca645c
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
correlation: qa-61661985-1675-4654-9d5a-67555a7722e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61661985-1675-4654-9d5a-67555a7722e8
Content-Type: application/json

--- request body ---
{"handle":"qa-162691a99699","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61661985-1675-4654-9d5a-67555a7722e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-61661985-1675-4654-9d5a-67555a7722e8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ca96def-7348-429f-9b9b-43f20d0cd04c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ca96def-7348-429f-9b9b-43f20d0cd04c
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ca96def-7348-429f-9b9b-43f20d0cd04c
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
correlation: qa-f61faeca-b3b5-4a6d-b81a-d515cc012be4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f61faeca-b3b5-4a6d-b81a-d515cc012be4
Content-Type: application/json

--- request body ---
{"handle":"qa-d304593bff05","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f61faeca-b3b5-4a6d-b81a-d515cc012be4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f61faeca-b3b5-4a6d-b81a-d515cc012be4"}
```
