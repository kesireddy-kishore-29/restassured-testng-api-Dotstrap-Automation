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
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-e49fa7c8-71ef-4be9-9fbd-550923f204c9` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-317ec930-2cc8-4013-96b2-5c99622f3dbd` |
| 3 | `POST /v1/accounts` | 201 | 38 | `qa-eee3dd80-2b2a-45d9-a456-6e8bdd6a0222` |
| 4 | `POST /v1/auth/token` | 200 | 23 | `qa-e0a11c3e-da9f-4d30-a639-9a23750f9364` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-0877e02e-5097-41d2-8e8a-dc3ba438d04e` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-dbc9f2ca-5d2c-4a86-a21c-0a920806a578` |
| 7 | `GET /v1/conversations/{id}` | 403 | 16 | `qa-68e2b6d9-8f87-4080-93b1-fa9cd092c29e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-567fa7af-b8e9-4f84-ae22-e0dd66cd894d` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-83bf0383-68d3-419e-b50a-1218e9277ebe` |
| 10 | `POST /v1/auth/token` | 200 | 64 | `qa-2103098b-2bb1-4e21-ae1a-cbbc4bcb1126` |
| 11 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-0c15f18c-3969-47cd-9072-e4d32108d714` |
| 12 | `POST /v1/auth/token` | 401 | 38 | `qa-434449ad-384e-4f8a-a596-e42ae966c777` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6b23d6ff-3681-409a-bf2e-629be0522b5c` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-5b137d58-f4b0-42b8-a68b-b404e7c79e94` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e49fa7c8-71ef-4be9-9fbd-550923f204c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e49fa7c8-71ef-4be9-9fbd-550923f204c9
Content-Type: application/json

--- request body ---
{"handle":"qa-6146664a9f67","displayName":"QA 6146664a9f67","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e49fa7c8-71ef-4be9-9fbd-550923f204c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Location: /v1/accounts/qa-6146664a9f67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_05471697-9922-42da-bf99-d700fd370456","handle":"qa-6146664a9f67","displayName":"QA 6146664a9f67","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.554001370Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-317ec930-2cc8-4013-96b2-5c99622f3dbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-317ec930-2cc8-4013-96b2-5c99622f3dbd
Content-Type: application/json

--- request body ---
{"handle":"qa-9054b357102f","displayName":"QA 9054b357102f","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-317ec930-2cc8-4013-96b2-5c99622f3dbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Location: /v1/accounts/qa-9054b357102f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb46f71b-b1ab-4c75-a85d-7091a638ced1","handle":"qa-9054b357102f","displayName":"QA 9054b357102f","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.603333202Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-eee3dd80-2b2a-45d9-a456-6e8bdd6a0222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eee3dd80-2b2a-45d9-a456-6e8bdd6a0222
Content-Type: application/json

--- request body ---
{"handle":"qa-51037e85da4e","displayName":"QA 51037e85da4e","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-eee3dd80-2b2a-45d9-a456-6e8bdd6a0222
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
Location: /v1/accounts/qa-51037e85da4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_282f499e-3a25-415e-b149-e8ba5d66a7e1","handle":"qa-51037e85da4e","displayName":"QA 51037e85da4e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.666527277Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e0a11c3e-da9f-4d30-a639-9a23750f9364

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0a11c3e-da9f-4d30-a639-9a23750f9364
Content-Type: application/json

--- request body ---
{"handle":"qa-6146664a9f67","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0a11c3e-da9f-4d30-a639-9a23750f9364
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_05471697-9922-42da-bf99-d700fd370456"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0877e02e-5097-41d2-8e8a-dc3ba438d04e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0877e02e-5097-41d2-8e8a-dc3ba438d04e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9054b357102f","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0877e02e-5097-41d2-8e8a-dc3ba438d04e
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
Location: /v1/conversations/cnv_c4a6e949-39ae-4e27-bb6c-5af3bd74ffc7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c4a6e949-39ae-4e27-bb6c-5af3bd74ffc7","subject":"Error contract","status":"open","region":"eu","participants":["qa-6146664a9f67","qa-9054b357102f"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.733575879Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dbc9f2ca-5d2c-4a86-a21c-0a920806a578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbc9f2ca-5d2c-4a86-a21c-0a920806a578
Content-Type: application/json

--- request body ---
{"handle":"qa-51037e85da4e","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbc9f2ca-5d2c-4a86-a21c-0a920806a578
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_282f499e-3a25-415e-b149-e8ba5d66a7e1"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_c4a6e949-39ae-4e27-bb6c-5af3bd74ffc7
correlation: qa-68e2b6d9-8f87-4080-93b1-fa9cd092c29e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e2b6d9-8f87-4080-93b1-fa9cd092c29e
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68e2b6d9-8f87-4080-93b1-fa9cd092c29e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c4a6e949-39ae-4e27-bb6c-5af3bd74ffc7","correlationId":"qa-68e2b6d9-8f87-4080-93b1-fa9cd092c29e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-567fa7af-b8e9-4f84-ae22-e0dd66cd894d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-567fa7af-b8e9-4f84-ae22-e0dd66cd894d
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-567fa7af-b8e9-4f84-ae22-e0dd66cd894d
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
correlation: qa-83bf0383-68d3-419e-b50a-1218e9277ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83bf0383-68d3-419e-b50a-1218e9277ebe
Content-Type: application/json

--- request body ---
{"handle":"qa-51037e85da4e","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83bf0383-68d3-419e-b50a-1218e9277ebe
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-83bf0383-68d3-419e-b50a-1218e9277ebe"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2103098b-2bb1-4e21-ae1a-cbbc4bcb1126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2103098b-2bb1-4e21-ae1a-cbbc4bcb1126
Content-Type: application/json

--- request body ---
{"handle":"qa-9054b357102f","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2103098b-2bb1-4e21-ae1a-cbbc4bcb1126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb46f71b-b1ab-4c75-a85d-7091a638ced1"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c15f18c-3969-47cd-9072-e4d32108d714

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c15f18c-3969-47cd-9072-e4d32108d714
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c15f18c-3969-47cd-9072-e4d32108d714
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
correlation: qa-434449ad-384e-4f8a-a596-e42ae966c777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-434449ad-384e-4f8a-a596-e42ae966c777
Content-Type: application/json

--- request body ---
{"handle":"qa-9054b357102f","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-434449ad-384e-4f8a-a596-e42ae966c777
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-434449ad-384e-4f8a-a596-e42ae966c777"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b23d6ff-3681-409a-bf2e-629be0522b5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b23d6ff-3681-409a-bf2e-629be0522b5c
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b23d6ff-3681-409a-bf2e-629be0522b5c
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
correlation: qa-5b137d58-f4b0-42b8-a68b-b404e7c79e94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b137d58-f4b0-42b8-a68b-b404e7c79e94
Content-Type: application/json

--- request body ---
{"handle":"qa-6146664a9f67","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b137d58-f4b0-42b8-a68b-b404e7c79e94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b137d58-f4b0-42b8-a68b-b404e7c79e94"}
```
