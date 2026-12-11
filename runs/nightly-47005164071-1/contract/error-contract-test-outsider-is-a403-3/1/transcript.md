# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-6b6da500-4ccb-466b-94f3-0460adee13a7` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-42cf72da-cbe4-4c14-a72c-5805666ddf94` |
| 3 | `POST /v1/accounts` | 201 | 10 | `qa-f776a011-7e25-4650-8cf5-144e79ce8c86` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-fb053084-35eb-46c9-b061-302f14b35424` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-09c389b7-d764-45d1-9d88-46ecdb24a78b` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-4bcc3128-f11f-4b19-9b0a-d940f037f41e` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 11 | `qa-f3300a66-63b2-45cd-8706-d65c38a4c03f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 41 | `qa-081bad43-0288-4252-bdc7-f0ea9947c5ae` |
| 9 | `POST /v1/auth/token` | 401 | 16 | `qa-14a568d8-c169-4ad0-bd6d-d02f7a61193e` |
| 10 | `POST /v1/auth/token` | 200 | 42 | `qa-94e8e27a-1700-4ccb-a467-eb2a4b2d11d7` |
| 11 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-50f2ce32-4cd6-4cda-a058-1fdccb16ac23` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-2c1c03ee-7370-4788-afc4-13a9cced5ae3` |
| 13 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-8bf52100-96eb-488f-a0a2-8b4dfd00a470` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-28cd2d60-72e6-417e-9bed-c6eadb715f01` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6b6da500-4ccb-466b-94f3-0460adee13a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b6da500-4ccb-466b-94f3-0460adee13a7
Content-Type: application/json

--- request body ---
{"handle":"qa-aa57f3cb3c75","displayName":"QA aa57f3cb3c75","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b6da500-4ccb-466b-94f3-0460adee13a7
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
Location: /v1/accounts/qa-aa57f3cb3c75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_109e190e-7954-46a4-ae17-111432640131","handle":"qa-aa57f3cb3c75","displayName":"QA aa57f3cb3c75","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.056230798Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-42cf72da-cbe4-4c14-a72c-5805666ddf94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42cf72da-cbe4-4c14-a72c-5805666ddf94
Content-Type: application/json

--- request body ---
{"handle":"qa-ca7731db2944","displayName":"QA ca7731db2944","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-42cf72da-cbe4-4c14-a72c-5805666ddf94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-ca7731db2944
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff0ca3ad-4fed-471b-949f-373dc9e072de","handle":"qa-ca7731db2944","displayName":"QA ca7731db2944","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.090069778Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f776a011-7e25-4650-8cf5-144e79ce8c86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f776a011-7e25-4650-8cf5-144e79ce8c86
Content-Type: application/json

--- request body ---
{"handle":"qa-69d3bd87d3f8","displayName":"QA 69d3bd87d3f8","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-f776a011-7e25-4650-8cf5-144e79ce8c86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Location: /v1/accounts/qa-69d3bd87d3f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63c7f775-7d82-490e-87fd-629f7c9b72e7","handle":"qa-69d3bd87d3f8","displayName":"QA 69d3bd87d3f8","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.112188265Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-fb053084-35eb-46c9-b061-302f14b35424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb053084-35eb-46c9-b061-302f14b35424
Content-Type: application/json

--- request body ---
{"handle":"qa-aa57f3cb3c75","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb053084-35eb-46c9-b061-302f14b35424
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_109e190e-7954-46a4-ae17-111432640131"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-09c389b7-d764-45d1-9d88-46ecdb24a78b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c389b7-d764-45d1-9d88-46ecdb24a78b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ca7731db2944","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-09c389b7-d764-45d1-9d88-46ecdb24a78b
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
Location: /v1/conversations/cnv_33528438-74cc-4e12-898c-58f5d0bc1e79
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_33528438-74cc-4e12-898c-58f5d0bc1e79","subject":"Error contract","status":"open","region":"eu","participants":["qa-aa57f3cb3c75","qa-ca7731db2944"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.176802584Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4bcc3128-f11f-4b19-9b0a-d940f037f41e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bcc3128-f11f-4b19-9b0a-d940f037f41e
Content-Type: application/json

--- request body ---
{"handle":"qa-69d3bd87d3f8","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bcc3128-f11f-4b19-9b0a-d940f037f41e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63c7f775-7d82-490e-87fd-629f7c9b72e7"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_33528438-74cc-4e12-898c-58f5d0bc1e79/read
correlation: qa-f3300a66-63b2-45cd-8706-d65c38a4c03f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3300a66-63b2-45cd-8706-d65c38a4c03f
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3300a66-63b2-45cd-8706-d65c38a4c03f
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_33528438-74cc-4e12-898c-58f5d0bc1e79/read","correlationId":"qa-f3300a66-63b2-45cd-8706-d65c38a4c03f"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-081bad43-0288-4252-bdc7-f0ea9947c5ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-081bad43-0288-4252-bdc7-f0ea9947c5ae
Content-Type: application/json

--- response: 204 in 41 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-081bad43-0288-4252-bdc7-f0ea9947c5ae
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
correlation: qa-14a568d8-c169-4ad0-bd6d-d02f7a61193e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a568d8-c169-4ad0-bd6d-d02f7a61193e
Content-Type: application/json

--- request body ---
{"handle":"qa-69d3bd87d3f8","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14a568d8-c169-4ad0-bd6d-d02f7a61193e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14a568d8-c169-4ad0-bd6d-d02f7a61193e"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-94e8e27a-1700-4ccb-a467-eb2a4b2d11d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94e8e27a-1700-4ccb-a467-eb2a4b2d11d7
Content-Type: application/json

--- request body ---
{"handle":"qa-ca7731db2944","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-94e8e27a-1700-4ccb-a467-eb2a4b2d11d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff0ca3ad-4fed-471b-949f-373dc9e072de"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50f2ce32-4cd6-4cda-a058-1fdccb16ac23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50f2ce32-4cd6-4cda-a058-1fdccb16ac23
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50f2ce32-4cd6-4cda-a058-1fdccb16ac23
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
correlation: qa-2c1c03ee-7370-4788-afc4-13a9cced5ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c1c03ee-7370-4788-afc4-13a9cced5ae3
Content-Type: application/json

--- request body ---
{"handle":"qa-ca7731db2944","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c1c03ee-7370-4788-afc4-13a9cced5ae3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2c1c03ee-7370-4788-afc4-13a9cced5ae3"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8bf52100-96eb-488f-a0a2-8b4dfd00a470

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf52100-96eb-488f-a0a2-8b4dfd00a470
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8bf52100-96eb-488f-a0a2-8b4dfd00a470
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
correlation: qa-28cd2d60-72e6-417e-9bed-c6eadb715f01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28cd2d60-72e6-417e-9bed-c6eadb715f01
Content-Type: application/json

--- request body ---
{"handle":"qa-aa57f3cb3c75","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28cd2d60-72e6-417e-9bed-c6eadb715f01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28cd2d60-72e6-417e-9bed-c6eadb715f01"}
```
