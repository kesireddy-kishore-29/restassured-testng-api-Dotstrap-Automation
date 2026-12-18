# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 546 | `qa-979199e6-21b7-40e8-84c4-80709475bf69` |
| 2 | `POST /v1/accounts` | 201 | 103 | `qa-3e409f26-fff0-4613-a3dc-edc28524cd1c` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-726dc254-4c39-4a51-b73d-1d48da2adefe` |
| 4 | `POST /v1/conversations` | 201 | 58 | `qa-9d783bee-e14f-44c5-8fd4-b711b2a281f7` |
| 5 | `POST /v1/auth/token` | 415 | 48 | `qa-264a3568-99c0-4a16-ac41-585ed1bb58ce` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-09ced30a-98f2-4089-a5af-855e25e408f7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f6d19035-1e09-402b-a13e-d4bc24768c32` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-10580abe-a532-42c9-8830-e975a465cca6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-73fd1a77-9fc1-47ee-a0b6-f1184ecf361f` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-fec10c92-4239-46d8-bcab-23cc78a3e14b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-979199e6-21b7-40e8-84c4-80709475bf69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-979199e6-21b7-40e8-84c4-80709475bf69
Content-Type: application/json

--- request body ---
{"handle":"qa-4734e09260c7","displayName":"QA 4734e09260c7","password":"****","region":"eu"}

--- response: 201 in 546 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-979199e6-21b7-40e8-84c4-80709475bf69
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
Location: /v1/accounts/qa-4734e09260c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47d903a4-2401-4ca5-b2b1-8eb37c95af55","handle":"qa-4734e09260c7","displayName":"QA 4734e09260c7","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.099818758Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e409f26-fff0-4613-a3dc-edc28524cd1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e409f26-fff0-4613-a3dc-edc28524cd1c
Content-Type: application/json

--- request body ---
{"handle":"qa-3165f638bd54","displayName":"QA 3165f638bd54","password":"****","region":"eu"}

--- response: 201 in 103 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e409f26-fff0-4613-a3dc-edc28524cd1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-3165f638bd54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8eb9eb6e-d3ed-4c3a-bbcd-8cac9fd9cf97","handle":"qa-3165f638bd54","displayName":"QA 3165f638bd54","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.840845183Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-726dc254-4c39-4a51-b73d-1d48da2adefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-726dc254-4c39-4a51-b73d-1d48da2adefe
Content-Type: application/json

--- request body ---
{"handle":"qa-4734e09260c7","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-726dc254-4c39-4a51-b73d-1d48da2adefe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47d903a4-2401-4ca5-b2b1-8eb37c95af55"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9d783bee-e14f-44c5-8fd4-b711b2a281f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d783bee-e14f-44c5-8fd4-b711b2a281f7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3165f638bd54","subject":"Error contract","message":"Hi"}

--- response: 201 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d783bee-e14f-44c5-8fd4-b711b2a281f7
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
Location: /v1/conversations/cnv_527ffee5-877b-48a2-88ef-6f856933b57f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_527ffee5-877b-48a2-88ef-6f856933b57f","subject":"Error contract","status":"open","region":"eu","participants":["qa-4734e09260c7","qa-3165f638bd54"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.045255936Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-264a3568-99c0-4a16-ac41-585ed1bb58ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-264a3568-99c0-4a16-ac41-585ed1bb58ce
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-264a3568-99c0-4a16-ac41-585ed1bb58ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-264a3568-99c0-4a16-ac41-585ed1bb58ce"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-09ced30a-98f2-4089-a5af-855e25e408f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09ced30a-98f2-4089-a5af-855e25e408f7
Content-Type: application/json

--- request body ---
{"handle":"qa-3165f638bd54","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-09ced30a-98f2-4089-a5af-855e25e408f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8eb9eb6e-d3ed-4c3a-bbcd-8cac9fd9cf97"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6d19035-1e09-402b-a13e-d4bc24768c32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6d19035-1e09-402b-a13e-d4bc24768c32
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6d19035-1e09-402b-a13e-d4bc24768c32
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
correlation: qa-10580abe-a532-42c9-8830-e975a465cca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10580abe-a532-42c9-8830-e975a465cca6
Content-Type: application/json

--- request body ---
{"handle":"qa-3165f638bd54","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10580abe-a532-42c9-8830-e975a465cca6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-10580abe-a532-42c9-8830-e975a465cca6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73fd1a77-9fc1-47ee-a0b6-f1184ecf361f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fd1a77-9fc1-47ee-a0b6-f1184ecf361f
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73fd1a77-9fc1-47ee-a0b6-f1184ecf361f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fec10c92-4239-46d8-bcab-23cc78a3e14b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fec10c92-4239-46d8-bcab-23cc78a3e14b
Content-Type: application/json

--- request body ---
{"handle":"qa-4734e09260c7","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fec10c92-4239-46d8-bcab-23cc78a3e14b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fec10c92-4239-46d8-bcab-23cc78a3e14b"}
```
