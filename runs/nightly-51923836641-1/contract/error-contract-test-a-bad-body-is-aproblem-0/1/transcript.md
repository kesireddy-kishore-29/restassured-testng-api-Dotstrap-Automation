# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 509 | `qa-a15b1bdc-ec00-411d-b9e9-92608ea6464c` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-ca8c0b4d-449e-4a59-b93d-66667ed39bb2` |
| 3 | `POST /v1/auth/token` | 200 | 67 | `qa-ee471f08-67ee-4e4c-8b44-8b5899295cc7` |
| 4 | `POST /v1/conversations` | 201 | 68 | `qa-60872eef-8170-46df-b577-a64fe48add35` |
| 5 | `POST /v1/auth/token` | 400 | 13 | `qa-34c9682d-48aa-4263-b86a-feef8bf5c3a3` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-5d050307-1c7b-491b-b9c7-c0acbdac6c65` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-748edd5f-6e10-4089-b5be-28e2b83f456f` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-b77201b9-eeb9-46bc-847f-ea8900849f08` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-d854870b-b46c-49c4-91f3-435d76a0d4a3` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-6a607217-76c4-45f8-b384-4df3356a6da9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a15b1bdc-ec00-411d-b9e9-92608ea6464c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a15b1bdc-ec00-411d-b9e9-92608ea6464c
Content-Type: application/json

--- request body ---
{"handle":"qa-6ac31b2a4641","displayName":"QA 6ac31b2a4641","password":"****","region":"eu"}

--- response: 201 in 509 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a15b1bdc-ec00-411d-b9e9-92608ea6464c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-6ac31b2a4641
X-Served-Region: eu
Content-Length: 181

{"id":"acc_351a0ccc-cf55-4f36-8e19-663be1951b17","handle":"qa-6ac31b2a4641","displayName":"QA 6ac31b2a4641","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.701371289Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ca8c0b4d-449e-4a59-b93d-66667ed39bb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca8c0b4d-449e-4a59-b93d-66667ed39bb2
Content-Type: application/json

--- request body ---
{"handle":"qa-2539dba1d2ae","displayName":"QA 2539dba1d2ae","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca8c0b4d-449e-4a59-b93d-66667ed39bb2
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
Location: /v1/accounts/qa-2539dba1d2ae
X-Served-Region: eu
Content-Length: 181

{"id":"acc_297de9b7-eb14-4088-b6a6-b9b12a7ccac0","handle":"qa-2539dba1d2ae","displayName":"QA 2539dba1d2ae","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.197717723Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ee471f08-67ee-4e4c-8b44-8b5899295cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee471f08-67ee-4e4c-8b44-8b5899295cc7
Content-Type: application/json

--- request body ---
{"handle":"qa-6ac31b2a4641","password":"****"}

--- response: 200 in 67 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee471f08-67ee-4e4c-8b44-8b5899295cc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_351a0ccc-cf55-4f36-8e19-663be1951b17"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-60872eef-8170-46df-b577-a64fe48add35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60872eef-8170-46df-b577-a64fe48add35
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2539dba1d2ae","subject":"Error contract","message":"Hi"}

--- response: 201 in 68 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-60872eef-8170-46df-b577-a64fe48add35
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
Location: /v1/conversations/cnv_07e6c913-651e-49fd-9c7d-80892494e0f3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_07e6c913-651e-49fd-9c7d-80892494e0f3","subject":"Error contract","status":"open","region":"eu","participants":["qa-6ac31b2a4641","qa-2539dba1d2ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.473195999Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-34c9682d-48aa-4263-b86a-feef8bf5c3a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c9682d-48aa-4263-b86a-feef8bf5c3a3
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34c9682d-48aa-4263-b86a-feef8bf5c3a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-34c9682d-48aa-4263-b86a-feef8bf5c3a3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5d050307-1c7b-491b-b9c7-c0acbdac6c65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d050307-1c7b-491b-b9c7-c0acbdac6c65
Content-Type: application/json

--- request body ---
{"handle":"qa-2539dba1d2ae","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d050307-1c7b-491b-b9c7-c0acbdac6c65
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_297de9b7-eb14-4088-b6a6-b9b12a7ccac0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-748edd5f-6e10-4089-b5be-28e2b83f456f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-748edd5f-6e10-4089-b5be-28e2b83f456f
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-748edd5f-6e10-4089-b5be-28e2b83f456f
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
correlation: qa-b77201b9-eeb9-46bc-847f-ea8900849f08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b77201b9-eeb9-46bc-847f-ea8900849f08
Content-Type: application/json

--- request body ---
{"handle":"qa-2539dba1d2ae","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b77201b9-eeb9-46bc-847f-ea8900849f08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b77201b9-eeb9-46bc-847f-ea8900849f08"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d854870b-b46c-49c4-91f3-435d76a0d4a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d854870b-b46c-49c4-91f3-435d76a0d4a3
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d854870b-b46c-49c4-91f3-435d76a0d4a3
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
correlation: qa-6a607217-76c4-45f8-b384-4df3356a6da9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a607217-76c4-45f8-b384-4df3356a6da9
Content-Type: application/json

--- request body ---
{"handle":"qa-6ac31b2a4641","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a607217-76c4-45f8-b384-4df3356a6da9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a607217-76c4-45f8-b384-4df3356a6da9"}
```
