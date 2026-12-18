# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-f2ecb5a9-33fe-4ad7-94b0-16570499c6b9` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-db745940-32d0-4b3a-8873-ea4e8b51045c` |
| 3 | `POST /v1/accounts` | 201 | 22 | `qa-269ac862-44fa-411b-975c-c75012ca8ace` |
| 4 | `POST /v1/auth/token` | 200 | 75 | `qa-54905612-9e06-4c02-b51b-de1540fb2add` |
| 5 | `POST /v1/conversations` | 201 | 10 | `qa-042f9886-54b2-40e4-8de8-0fac5e05c231` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-39196257-2d24-4dfc-94d5-b0d0ae134a62` |
| 7 | `GET /v1/conversations/{id}` | 403 | 10 | `qa-b2ceb8e9-3b73-48b8-b928-8338bd37c9e5` |
| 8 | `DELETE /v1/accounts/me` | 204 | 51 | `qa-17a1bf3b-75cc-4af9-a03a-5f90dec748ad` |
| 9 | `POST /v1/auth/token` | 401 | 33 | `qa-3dde1dc3-f47d-4fb8-b87e-a8ac42d7e994` |
| 10 | `POST /v1/auth/token` | 200 | 16 | `qa-bca57586-51ad-4d8d-bfe1-1fd60644ce87` |
| 11 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-6ba05681-55f5-4cd2-b6ec-c56070433559` |
| 12 | `POST /v1/auth/token` | 401 | 16 | `qa-0eaa7977-b94b-4f7e-aece-04cc77f84a5c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2edef974-3c23-4432-bb87-37d6c3d8bbf4` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-a8ce4d33-ad0b-4545-a762-b1227433e542` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f2ecb5a9-33fe-4ad7-94b0-16570499c6b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2ecb5a9-33fe-4ad7-94b0-16570499c6b9
Content-Type: application/json

--- request body ---
{"handle":"qa-6b1ebc11b65e","displayName":"QA 6b1ebc11b65e","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2ecb5a9-33fe-4ad7-94b0-16570499c6b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Location: /v1/accounts/qa-6b1ebc11b65e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b4081e9-aaae-460d-9322-b228abe86e3e","handle":"qa-6b1ebc11b65e","displayName":"QA 6b1ebc11b65e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.995962411Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-db745940-32d0-4b3a-8873-ea4e8b51045c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db745940-32d0-4b3a-8873-ea4e8b51045c
Content-Type: application/json

--- request body ---
{"handle":"qa-2a1e2ed7a9af","displayName":"QA 2a1e2ed7a9af","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-db745940-32d0-4b3a-8873-ea4e8b51045c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 10
Location: /v1/accounts/qa-2a1e2ed7a9af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3f22c2e-241a-42db-a6e7-186970d2ef0e","handle":"qa-2a1e2ed7a9af","displayName":"QA 2a1e2ed7a9af","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.040800902Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-269ac862-44fa-411b-975c-c75012ca8ace

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-269ac862-44fa-411b-975c-c75012ca8ace
Content-Type: application/json

--- request body ---
{"handle":"qa-10611eb977a2","displayName":"QA 10611eb977a2","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-269ac862-44fa-411b-975c-c75012ca8ace
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 10
Location: /v1/accounts/qa-10611eb977a2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_088124e7-61a9-4858-8d0f-a09d379918fd","handle":"qa-10611eb977a2","displayName":"QA 10611eb977a2","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.075407242Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-54905612-9e06-4c02-b51b-de1540fb2add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54905612-9e06-4c02-b51b-de1540fb2add
Content-Type: application/json

--- request body ---
{"handle":"qa-6b1ebc11b65e","password":"****"}

--- response: 200 in 75 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-54905612-9e06-4c02-b51b-de1540fb2add
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b4081e9-aaae-460d-9322-b228abe86e3e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-042f9886-54b2-40e4-8de8-0fac5e05c231

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-042f9886-54b2-40e4-8de8-0fac5e05c231
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2a1e2ed7a9af","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-042f9886-54b2-40e4-8de8-0fac5e05c231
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
Location: /v1/conversations/cnv_bcc07e8f-f8f8-40b7-96dc-99f9cf5b919f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bcc07e8f-f8f8-40b7-96dc-99f9cf5b919f","subject":"Error contract","status":"open","region":"eu","participants":["qa-6b1ebc11b65e","qa-2a1e2ed7a9af"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.178258752Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-39196257-2d24-4dfc-94d5-b0d0ae134a62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39196257-2d24-4dfc-94d5-b0d0ae134a62
Content-Type: application/json

--- request body ---
{"handle":"qa-10611eb977a2","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-39196257-2d24-4dfc-94d5-b0d0ae134a62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_088124e7-61a9-4858-8d0f-a09d379918fd"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_bcc07e8f-f8f8-40b7-96dc-99f9cf5b919f
correlation: qa-b2ceb8e9-3b73-48b8-b928-8338bd37c9e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2ceb8e9-3b73-48b8-b928-8338bd37c9e5
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2ceb8e9-3b73-48b8-b928-8338bd37c9e5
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_bcc07e8f-f8f8-40b7-96dc-99f9cf5b919f","correlationId":"qa-b2ceb8e9-3b73-48b8-b928-8338bd37c9e5"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17a1bf3b-75cc-4af9-a03a-5f90dec748ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17a1bf3b-75cc-4af9-a03a-5f90dec748ad
Content-Type: application/json

--- response: 204 in 51 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17a1bf3b-75cc-4af9-a03a-5f90dec748ad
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
correlation: qa-3dde1dc3-f47d-4fb8-b87e-a8ac42d7e994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dde1dc3-f47d-4fb8-b87e-a8ac42d7e994
Content-Type: application/json

--- request body ---
{"handle":"qa-10611eb977a2","password":"****"}

--- response: 401 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dde1dc3-f47d-4fb8-b87e-a8ac42d7e994
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3dde1dc3-f47d-4fb8-b87e-a8ac42d7e994"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bca57586-51ad-4d8d-bfe1-1fd60644ce87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bca57586-51ad-4d8d-bfe1-1fd60644ce87
Content-Type: application/json

--- request body ---
{"handle":"qa-2a1e2ed7a9af","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bca57586-51ad-4d8d-bfe1-1fd60644ce87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3f22c2e-241a-42db-a6e7-186970d2ef0e"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ba05681-55f5-4cd2-b6ec-c56070433559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ba05681-55f5-4cd2-b6ec-c56070433559
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ba05681-55f5-4cd2-b6ec-c56070433559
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
correlation: qa-0eaa7977-b94b-4f7e-aece-04cc77f84a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eaa7977-b94b-4f7e-aece-04cc77f84a5c
Content-Type: application/json

--- request body ---
{"handle":"qa-2a1e2ed7a9af","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0eaa7977-b94b-4f7e-aece-04cc77f84a5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0eaa7977-b94b-4f7e-aece-04cc77f84a5c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2edef974-3c23-4432-bb87-37d6c3d8bbf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2edef974-3c23-4432-bb87-37d6c3d8bbf4
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2edef974-3c23-4432-bb87-37d6c3d8bbf4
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
correlation: qa-a8ce4d33-ad0b-4545-a762-b1227433e542

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8ce4d33-ad0b-4545-a762-b1227433e542
Content-Type: application/json

--- request body ---
{"handle":"qa-6b1ebc11b65e","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8ce4d33-ad0b-4545-a762-b1227433e542
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8ce4d33-ad0b-4545-a762-b1227433e542"}
```
