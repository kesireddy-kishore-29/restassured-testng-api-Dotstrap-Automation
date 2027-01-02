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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-b77bd4ce-1cc5-42d0-8083-3fc00c62ee24` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-077a31f8-f8f8-42cc-a61d-1d8ca39aae28` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-99641064-d505-4852-b297-a8ad0e5da5f7` |
| 4 | `POST /v1/auth/token` | 200 | 21 | `qa-770c2e65-7fa6-40d0-a7d6-80be6008dc0e` |
| 5 | `POST /v1/conversations` | 201 | 10 | `qa-a6ef8377-717f-4c22-9c1b-3356fc7eb507` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-cdcb1f92-c801-41ad-81b1-d2f97fb79e1d` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 10 | `qa-9897e05a-c44b-4d18-9ec3-274beba95869` |
| 8 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-b8fa40a4-ce38-40fe-9db4-d4710ecaa390` |
| 9 | `POST /v1/auth/token` | 401 | 41 | `qa-b826d6bb-6a44-46af-99e1-88f993d9d628` |
| 10 | `POST /v1/auth/token` | 200 | 42 | `qa-0391d70d-de01-46de-a71e-02e95542fa79` |
| 11 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-d3e8984d-5c76-40bc-9cfe-595bd52dbf21` |
| 12 | `POST /v1/auth/token` | 401 | 40 | `qa-53a9b291-5ae0-468f-88e2-1a0ec33ac1b7` |
| 13 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-274dc815-74ce-4bcd-846c-f0596fed342b` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-9037616f-d5e7-406f-a508-abd6a1fd49e7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b77bd4ce-1cc5-42d0-8083-3fc00c62ee24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b77bd4ce-1cc5-42d0-8083-3fc00c62ee24
Content-Type: application/json

--- request body ---
{"handle":"qa-b01f08eca21b","displayName":"QA b01f08eca21b","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b77bd4ce-1cc5-42d0-8083-3fc00c62ee24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Location: /v1/accounts/qa-b01f08eca21b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_25d0afbf-51e3-4cad-aa23-79560413f4e2","handle":"qa-b01f08eca21b","displayName":"QA b01f08eca21b","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.542369207Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-077a31f8-f8f8-42cc-a61d-1d8ca39aae28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-077a31f8-f8f8-42cc-a61d-1d8ca39aae28
Content-Type: application/json

--- request body ---
{"handle":"qa-5d7b4f8df45e","displayName":"QA 5d7b4f8df45e","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-077a31f8-f8f8-42cc-a61d-1d8ca39aae28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Location: /v1/accounts/qa-5d7b4f8df45e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb4a426b-7dd4-4afc-88ed-14e092c30f33","handle":"qa-5d7b4f8df45e","displayName":"QA 5d7b4f8df45e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.611671716Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-99641064-d505-4852-b297-a8ad0e5da5f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99641064-d505-4852-b297-a8ad0e5da5f7
Content-Type: application/json

--- request body ---
{"handle":"qa-d28c2f772a60","displayName":"QA d28c2f772a60","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-99641064-d505-4852-b297-a8ad0e5da5f7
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
Location: /v1/accounts/qa-d28c2f772a60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_899d8b95-d0c6-4eab-bcfb-c55b1bf39e29","handle":"qa-d28c2f772a60","displayName":"QA d28c2f772a60","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.669071775Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-770c2e65-7fa6-40d0-a7d6-80be6008dc0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-770c2e65-7fa6-40d0-a7d6-80be6008dc0e
Content-Type: application/json

--- request body ---
{"handle":"qa-b01f08eca21b","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-770c2e65-7fa6-40d0-a7d6-80be6008dc0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_25d0afbf-51e3-4cad-aa23-79560413f4e2"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-a6ef8377-717f-4c22-9c1b-3356fc7eb507

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6ef8377-717f-4c22-9c1b-3356fc7eb507
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5d7b4f8df45e","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6ef8377-717f-4c22-9c1b-3356fc7eb507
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
Location: /v1/conversations/cnv_c7524ba8-ef1e-422e-9ee3-fb22943dbf80
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c7524ba8-ef1e-422e-9ee3-fb22943dbf80","subject":"Error contract","status":"open","region":"eu","participants":["qa-b01f08eca21b","qa-5d7b4f8df45e"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.722908733Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cdcb1f92-c801-41ad-81b1-d2f97fb79e1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdcb1f92-c801-41ad-81b1-d2f97fb79e1d
Content-Type: application/json

--- request body ---
{"handle":"qa-d28c2f772a60","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdcb1f92-c801-41ad-81b1-d2f97fb79e1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_899d8b95-d0c6-4eab-bcfb-c55b1bf39e29"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c7524ba8-ef1e-422e-9ee3-fb22943dbf80/read
correlation: qa-9897e05a-c44b-4d18-9ec3-274beba95869

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9897e05a-c44b-4d18-9ec3-274beba95869
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9897e05a-c44b-4d18-9ec3-274beba95869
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c7524ba8-ef1e-422e-9ee3-fb22943dbf80/read","correlationId":"qa-9897e05a-c44b-4d18-9ec3-274beba95869"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8fa40a4-ce38-40fe-9db4-d4710ecaa390

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8fa40a4-ce38-40fe-9db4-d4710ecaa390
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8fa40a4-ce38-40fe-9db4-d4710ecaa390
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
correlation: qa-b826d6bb-6a44-46af-99e1-88f993d9d628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b826d6bb-6a44-46af-99e1-88f993d9d628
Content-Type: application/json

--- request body ---
{"handle":"qa-d28c2f772a60","password":"****"}

--- response: 401 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b826d6bb-6a44-46af-99e1-88f993d9d628
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b826d6bb-6a44-46af-99e1-88f993d9d628"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0391d70d-de01-46de-a71e-02e95542fa79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0391d70d-de01-46de-a71e-02e95542fa79
Content-Type: application/json

--- request body ---
{"handle":"qa-5d7b4f8df45e","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0391d70d-de01-46de-a71e-02e95542fa79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb4a426b-7dd4-4afc-88ed-14e092c30f33"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3e8984d-5c76-40bc-9cfe-595bd52dbf21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e8984d-5c76-40bc-9cfe-595bd52dbf21
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3e8984d-5c76-40bc-9cfe-595bd52dbf21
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
correlation: qa-53a9b291-5ae0-468f-88e2-1a0ec33ac1b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a9b291-5ae0-468f-88e2-1a0ec33ac1b7
Content-Type: application/json

--- request body ---
{"handle":"qa-5d7b4f8df45e","password":"****"}

--- response: 401 in 40 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53a9b291-5ae0-468f-88e2-1a0ec33ac1b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53a9b291-5ae0-468f-88e2-1a0ec33ac1b7"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-274dc815-74ce-4bcd-846c-f0596fed342b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-274dc815-74ce-4bcd-846c-f0596fed342b
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-274dc815-74ce-4bcd-846c-f0596fed342b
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
correlation: qa-9037616f-d5e7-406f-a508-abd6a1fd49e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9037616f-d5e7-406f-a508-abd6a1fd49e7
Content-Type: application/json

--- request body ---
{"handle":"qa-b01f08eca21b","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9037616f-d5e7-406f-a508-abd6a1fd49e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9037616f-d5e7-406f-a508-abd6a1fd49e7"}
```
