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
| 1 | `POST /v1/accounts` | 201 | 593 | `qa-bdf4adf2-054b-4487-a68e-1ad5a0e6afa7` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-3e38054f-c194-44b6-b6de-efbefef25dd1` |
| 3 | `POST /v1/accounts` | 201 | 70 | `qa-17773c57-70db-4ff2-bb9a-bcf583c7e49a` |
| 4 | `POST /v1/auth/token` | 200 | 46 | `qa-b908471a-a617-4e83-b2ec-49e640815250` |
| 5 | `POST /v1/conversations` | 201 | 71 | `qa-1f6c6302-0585-4745-8f26-d8c52141c98e` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-3355f118-4788-4231-8811-28526561d571` |
| 7 | `GET /v1/conversations/{id}` | 403 | 40 | `qa-9aeb7888-838f-4442-80a8-78c27dfa02ec` |
| 8 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-6ab52ae9-ce58-4ae2-b290-7fb2a312d591` |
| 9 | `POST /v1/auth/token` | 401 | 40 | `qa-712c07e1-0411-4eb6-85a5-2d5ead8a5144` |
| 10 | `POST /v1/auth/token` | 200 | 62 | `qa-1dd1ded4-4ee7-48b2-9180-24c7d421c845` |
| 11 | `DELETE /v1/accounts/me` | 204 | 51 | `qa-391e6a81-d960-4c53-8ab0-f18776058c9e` |
| 12 | `POST /v1/auth/token` | 401 | 31 | `qa-58847cd7-4a75-474c-96c7-ee7affb63501` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-0ccbd6bb-9276-4247-8858-d9709e1a914d` |
| 14 | `POST /v1/auth/token` | 401 | 29 | `qa-620cdf32-e01b-4403-9f16-883140d63e96` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bdf4adf2-054b-4487-a68e-1ad5a0e6afa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdf4adf2-054b-4487-a68e-1ad5a0e6afa7
Content-Type: application/json

--- request body ---
{"handle":"qa-b6b037dfdece","displayName":"QA b6b037dfdece","password":"****","region":"eu"}

--- response: 201 in 593 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdf4adf2-054b-4487-a68e-1ad5a0e6afa7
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
Location: /v1/accounts/qa-b6b037dfdece
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c2b04b53-291c-4e6e-bc3d-2c11e5e14bbe","handle":"qa-b6b037dfdece","displayName":"QA b6b037dfdece","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.604289169Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e38054f-c194-44b6-b6de-efbefef25dd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e38054f-c194-44b6-b6de-efbefef25dd1
Content-Type: application/json

--- request body ---
{"handle":"qa-f66a2c34834e","displayName":"QA f66a2c34834e","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e38054f-c194-44b6-b6de-efbefef25dd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-f66a2c34834e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b2222e9-7012-4a51-b91c-e016c623e515","handle":"qa-f66a2c34834e","displayName":"QA f66a2c34834e","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.001502901Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-17773c57-70db-4ff2-bb9a-bcf583c7e49a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17773c57-70db-4ff2-bb9a-bcf583c7e49a
Content-Type: application/json

--- request body ---
{"handle":"qa-25b798f9677c","displayName":"QA 25b798f9677c","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-17773c57-70db-4ff2-bb9a-bcf583c7e49a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-25b798f9677c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8f4d7c1-eac6-4485-8453-e7c9e02d3663","handle":"qa-25b798f9677c","displayName":"QA 25b798f9677c","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.116293905Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b908471a-a617-4e83-b2ec-49e640815250

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b908471a-a617-4e83-b2ec-49e640815250
Content-Type: application/json

--- request body ---
{"handle":"qa-b6b037dfdece","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b908471a-a617-4e83-b2ec-49e640815250
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2b04b53-291c-4e6e-bc3d-2c11e5e14bbe"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1f6c6302-0585-4745-8f26-d8c52141c98e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f6c6302-0585-4745-8f26-d8c52141c98e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f66a2c34834e","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f6c6302-0585-4745-8f26-d8c52141c98e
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
Location: /v1/conversations/cnv_0e4a72cb-7757-4025-ae80-029081764732
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0e4a72cb-7757-4025-ae80-029081764732","subject":"Error contract","status":"open","region":"eu","participants":["qa-b6b037dfdece","qa-f66a2c34834e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.307632919Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3355f118-4788-4231-8811-28526561d571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3355f118-4788-4231-8811-28526561d571
Content-Type: application/json

--- request body ---
{"handle":"qa-25b798f9677c","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3355f118-4788-4231-8811-28526561d571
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8f4d7c1-eac6-4485-8453-e7c9e02d3663"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0e4a72cb-7757-4025-ae80-029081764732
correlation: qa-9aeb7888-838f-4442-80a8-78c27dfa02ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aeb7888-838f-4442-80a8-78c27dfa02ec
Content-Type: application/json

--- response: 403 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9aeb7888-838f-4442-80a8-78c27dfa02ec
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_0e4a72cb-7757-4025-ae80-029081764732","correlationId":"qa-9aeb7888-838f-4442-80a8-78c27dfa02ec"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ab52ae9-ce58-4ae2-b290-7fb2a312d591

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ab52ae9-ce58-4ae2-b290-7fb2a312d591
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ab52ae9-ce58-4ae2-b290-7fb2a312d591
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
correlation: qa-712c07e1-0411-4eb6-85a5-2d5ead8a5144

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-712c07e1-0411-4eb6-85a5-2d5ead8a5144
Content-Type: application/json

--- request body ---
{"handle":"qa-25b798f9677c","password":"****"}

--- response: 401 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-712c07e1-0411-4eb6-85a5-2d5ead8a5144
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-712c07e1-0411-4eb6-85a5-2d5ead8a5144"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-1dd1ded4-4ee7-48b2-9180-24c7d421c845

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd1ded4-4ee7-48b2-9180-24c7d421c845
Content-Type: application/json

--- request body ---
{"handle":"qa-f66a2c34834e","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dd1ded4-4ee7-48b2-9180-24c7d421c845
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b2222e9-7012-4a51-b91c-e016c623e515"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-391e6a81-d960-4c53-8ab0-f18776058c9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-391e6a81-d960-4c53-8ab0-f18776058c9e
Content-Type: application/json

--- response: 204 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-391e6a81-d960-4c53-8ab0-f18776058c9e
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
correlation: qa-58847cd7-4a75-474c-96c7-ee7affb63501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58847cd7-4a75-474c-96c7-ee7affb63501
Content-Type: application/json

--- request body ---
{"handle":"qa-f66a2c34834e","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58847cd7-4a75-474c-96c7-ee7affb63501
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58847cd7-4a75-474c-96c7-ee7affb63501"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ccbd6bb-9276-4247-8858-d9709e1a914d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ccbd6bb-9276-4247-8858-d9709e1a914d
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ccbd6bb-9276-4247-8858-d9709e1a914d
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-620cdf32-e01b-4403-9f16-883140d63e96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-620cdf32-e01b-4403-9f16-883140d63e96
Content-Type: application/json

--- request body ---
{"handle":"qa-b6b037dfdece","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-620cdf32-e01b-4403-9f16-883140d63e96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-620cdf32-e01b-4403-9f16-883140d63e96"}
```
