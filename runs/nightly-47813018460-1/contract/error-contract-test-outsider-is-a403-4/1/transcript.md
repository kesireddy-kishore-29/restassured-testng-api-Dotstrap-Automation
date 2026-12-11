# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-421fd6b1-f571-4a37-874c-bfe34bb76db1` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-2b4c29b7-722e-48ac-99e8-7f34d2360e15` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-c18598f1-b707-4c48-8271-a6b39fc10146` |
| 4 | `POST /v1/auth/token` | 200 | 40 | `qa-a565a133-76e3-492a-bc82-7c8557804848` |
| 5 | `POST /v1/conversations` | 201 | 35 | `qa-c28fe34c-a628-461e-b7cf-0af52e2fd86a` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-d5f22f91-84ff-488a-bf7e-d324f76fa91c` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 33 | `qa-5a7335bf-70b7-47ef-9227-ec0e74438a6c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-dfd21d70-e4a3-4d8b-af9e-75c8e604c507` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-a6dea434-2f72-42aa-831d-8cf297c9a0b5` |
| 10 | `POST /v1/auth/token` | 200 | 36 | `qa-995fc631-216c-4e61-8d0b-2d8de6339841` |
| 11 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-df64a4c7-d320-48df-8eb4-ed3dbffed5ef` |
| 12 | `POST /v1/auth/token` | 401 | 14 | `qa-d6168a02-0f9b-40e4-b36e-f12fb994b031` |
| 13 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-67b69dce-ca7b-4620-87ee-47bebcb98db2` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-95dd49b5-67d7-4353-a4cf-45ecb3a24287` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-421fd6b1-f571-4a37-874c-bfe34bb76db1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-421fd6b1-f571-4a37-874c-bfe34bb76db1
Content-Type: application/json

--- request body ---
{"handle":"qa-263a1daabb86","displayName":"QA 263a1daabb86","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-421fd6b1-f571-4a37-874c-bfe34bb76db1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 7
Location: /v1/accounts/qa-263a1daabb86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb68b538-ae30-45a4-93f6-3b103d32aa77","handle":"qa-263a1daabb86","displayName":"QA 263a1daabb86","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.120774998Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b4c29b7-722e-48ac-99e8-7f34d2360e15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b4c29b7-722e-48ac-99e8-7f34d2360e15
Content-Type: application/json

--- request body ---
{"handle":"qa-a42f8a7a0e5c","displayName":"QA a42f8a7a0e5c","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b4c29b7-722e-48ac-99e8-7f34d2360e15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 7
Location: /v1/accounts/qa-a42f8a7a0e5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9a38bd6-342a-4325-8f89-e0cf4ca444c1","handle":"qa-a42f8a7a0e5c","displayName":"QA a42f8a7a0e5c","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.174766895Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c18598f1-b707-4c48-8271-a6b39fc10146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c18598f1-b707-4c48-8271-a6b39fc10146
Content-Type: application/json

--- request body ---
{"handle":"qa-e35b0cda4427","displayName":"QA e35b0cda4427","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c18598f1-b707-4c48-8271-a6b39fc10146
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Location: /v1/accounts/qa-e35b0cda4427
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37b8a3a9-808d-4ec4-92f8-281bff9020a2","handle":"qa-e35b0cda4427","displayName":"QA e35b0cda4427","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.230607825Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a565a133-76e3-492a-bc82-7c8557804848

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a565a133-76e3-492a-bc82-7c8557804848
Content-Type: application/json

--- request body ---
{"handle":"qa-263a1daabb86","password":"****"}

--- response: 200 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a565a133-76e3-492a-bc82-7c8557804848
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb68b538-ae30-45a4-93f6-3b103d32aa77"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c28fe34c-a628-461e-b7cf-0af52e2fd86a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c28fe34c-a628-461e-b7cf-0af52e2fd86a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a42f8a7a0e5c","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c28fe34c-a628-461e-b7cf-0af52e2fd86a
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
Location: /v1/conversations/cnv_a84a7b22-eb2f-43ad-abf2-12e0bdd6ff38
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a84a7b22-eb2f-43ad-abf2-12e0bdd6ff38","subject":"Error contract","status":"open","region":"eu","participants":["qa-263a1daabb86","qa-a42f8a7a0e5c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.363740086Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d5f22f91-84ff-488a-bf7e-d324f76fa91c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5f22f91-84ff-488a-bf7e-d324f76fa91c
Content-Type: application/json

--- request body ---
{"handle":"qa-e35b0cda4427","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5f22f91-84ff-488a-bf7e-d324f76fa91c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37b8a3a9-808d-4ec4-92f8-281bff9020a2"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a84a7b22-eb2f-43ad-abf2-12e0bdd6ff38/close
correlation: qa-5a7335bf-70b7-47ef-9227-ec0e74438a6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a7335bf-70b7-47ef-9227-ec0e74438a6c
Content-Type: application/json

--- response: 403 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a7335bf-70b7-47ef-9227-ec0e74438a6c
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a84a7b22-eb2f-43ad-abf2-12e0bdd6ff38/close","correlationId":"qa-5a7335bf-70b7-47ef-9227-ec0e74438a6c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dfd21d70-e4a3-4d8b-af9e-75c8e604c507

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfd21d70-e4a3-4d8b-af9e-75c8e604c507
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dfd21d70-e4a3-4d8b-af9e-75c8e604c507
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a6dea434-2f72-42aa-831d-8cf297c9a0b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6dea434-2f72-42aa-831d-8cf297c9a0b5
Content-Type: application/json

--- request body ---
{"handle":"qa-e35b0cda4427","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6dea434-2f72-42aa-831d-8cf297c9a0b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6dea434-2f72-42aa-831d-8cf297c9a0b5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-995fc631-216c-4e61-8d0b-2d8de6339841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-995fc631-216c-4e61-8d0b-2d8de6339841
Content-Type: application/json

--- request body ---
{"handle":"qa-a42f8a7a0e5c","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-995fc631-216c-4e61-8d0b-2d8de6339841
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9a38bd6-342a-4325-8f89-e0cf4ca444c1"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df64a4c7-d320-48df-8eb4-ed3dbffed5ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df64a4c7-d320-48df-8eb4-ed3dbffed5ef
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df64a4c7-d320-48df-8eb4-ed3dbffed5ef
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d6168a02-0f9b-40e4-b36e-f12fb994b031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6168a02-0f9b-40e4-b36e-f12fb994b031
Content-Type: application/json

--- request body ---
{"handle":"qa-a42f8a7a0e5c","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6168a02-0f9b-40e4-b36e-f12fb994b031
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6168a02-0f9b-40e4-b36e-f12fb994b031"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67b69dce-ca7b-4620-87ee-47bebcb98db2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67b69dce-ca7b-4620-87ee-47bebcb98db2
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67b69dce-ca7b-4620-87ee-47bebcb98db2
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-95dd49b5-67d7-4353-a4cf-45ecb3a24287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95dd49b5-67d7-4353-a4cf-45ecb3a24287
Content-Type: application/json

--- request body ---
{"handle":"qa-263a1daabb86","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95dd49b5-67d7-4353-a4cf-45ecb3a24287
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95dd49b5-67d7-4353-a4cf-45ecb3a24287"}
```
