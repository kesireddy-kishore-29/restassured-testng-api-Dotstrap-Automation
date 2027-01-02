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
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-fd0182ac-66ae-4d51-8b49-a8758a5acbff` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-6e13a7a9-8bdc-4a7f-91e1-f06c71c7e906` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-8e594e67-da4b-4348-a1ca-b7cb33130100` |
| 4 | `POST /v1/auth/token` | 200 | 8 | `qa-a8df3a4a-4d5a-4734-81f8-396aa7571e65` |
| 5 | `POST /v1/conversations` | 201 | 17 | `qa-cd253fc3-488a-4d1b-b729-9577cff25932` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-a0ef45ac-d3ac-4241-b14a-81c47b815580` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 10 | `qa-c0eb1325-2744-4948-abd3-8d4f62c4cabb` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-38fb4ed6-2f14-4ce1-aa20-3de18b036958` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-fe87eea9-ee1b-4e5c-9622-1d6735ebb221` |
| 10 | `POST /v1/auth/token` | 200 | 43 | `qa-417e3612-0514-4410-ba67-c1a58f273792` |
| 11 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-5897f0ae-b764-4aa3-a4bd-3dd466b6d9b4` |
| 12 | `POST /v1/auth/token` | 401 | 18 | `qa-8f2b8c5b-d28b-4422-951b-1a4aeeee2060` |
| 13 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c7d3350e-b3b6-4116-bfa9-c1d6b914d542` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-117edc8e-a420-4e94-9da0-6306fffa5951` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fd0182ac-66ae-4d51-8b49-a8758a5acbff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd0182ac-66ae-4d51-8b49-a8758a5acbff
Content-Type: application/json

--- request body ---
{"handle":"qa-273bc3864307","displayName":"QA 273bc3864307","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd0182ac-66ae-4d51-8b49-a8758a5acbff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-273bc3864307
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0648b3f7-1b4d-4239-8c0f-d2c9f2781510","handle":"qa-273bc3864307","displayName":"QA 273bc3864307","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.975048960Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6e13a7a9-8bdc-4a7f-91e1-f06c71c7e906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e13a7a9-8bdc-4a7f-91e1-f06c71c7e906
Content-Type: application/json

--- request body ---
{"handle":"qa-cafba64e2880","displayName":"QA cafba64e2880","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e13a7a9-8bdc-4a7f-91e1-f06c71c7e906
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Location: /v1/accounts/qa-cafba64e2880
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0060d08-10b3-46e7-9872-45ba79b49444","handle":"qa-cafba64e2880","displayName":"QA cafba64e2880","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.006567067Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-8e594e67-da4b-4348-a1ca-b7cb33130100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e594e67-da4b-4348-a1ca-b7cb33130100
Content-Type: application/json

--- request body ---
{"handle":"qa-92be1926ed58","displayName":"QA 92be1926ed58","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e594e67-da4b-4348-a1ca-b7cb33130100
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-92be1926ed58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_386b43c3-14f9-435c-adef-bacae5c3c020","handle":"qa-92be1926ed58","displayName":"QA 92be1926ed58","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.055031287Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a8df3a4a-4d5a-4734-81f8-396aa7571e65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8df3a4a-4d5a-4734-81f8-396aa7571e65
Content-Type: application/json

--- request body ---
{"handle":"qa-273bc3864307","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8df3a4a-4d5a-4734-81f8-396aa7571e65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0648b3f7-1b4d-4239-8c0f-d2c9f2781510"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-cd253fc3-488a-4d1b-b729-9577cff25932

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd253fc3-488a-4d1b-b729-9577cff25932
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cafba64e2880","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd253fc3-488a-4d1b-b729-9577cff25932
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
Location: /v1/conversations/cnv_d79d4015-922a-43c5-9dbe-f3a250b7dd2b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d79d4015-922a-43c5-9dbe-f3a250b7dd2b","subject":"Error contract","status":"open","region":"eu","participants":["qa-273bc3864307","qa-cafba64e2880"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.091594134Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a0ef45ac-d3ac-4241-b14a-81c47b815580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0ef45ac-d3ac-4241-b14a-81c47b815580
Content-Type: application/json

--- request body ---
{"handle":"qa-92be1926ed58","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0ef45ac-d3ac-4241-b14a-81c47b815580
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_386b43c3-14f9-435c-adef-bacae5c3c020"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d79d4015-922a-43c5-9dbe-f3a250b7dd2b/close
correlation: qa-c0eb1325-2744-4948-abd3-8d4f62c4cabb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0eb1325-2744-4948-abd3-8d4f62c4cabb
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0eb1325-2744-4948-abd3-8d4f62c4cabb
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d79d4015-922a-43c5-9dbe-f3a250b7dd2b/close","correlationId":"qa-c0eb1325-2744-4948-abd3-8d4f62c4cabb"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38fb4ed6-2f14-4ce1-aa20-3de18b036958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38fb4ed6-2f14-4ce1-aa20-3de18b036958
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38fb4ed6-2f14-4ce1-aa20-3de18b036958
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
correlation: qa-fe87eea9-ee1b-4e5c-9622-1d6735ebb221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe87eea9-ee1b-4e5c-9622-1d6735ebb221
Content-Type: application/json

--- request body ---
{"handle":"qa-92be1926ed58","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe87eea9-ee1b-4e5c-9622-1d6735ebb221
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe87eea9-ee1b-4e5c-9622-1d6735ebb221"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-417e3612-0514-4410-ba67-c1a58f273792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-417e3612-0514-4410-ba67-c1a58f273792
Content-Type: application/json

--- request body ---
{"handle":"qa-cafba64e2880","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-417e3612-0514-4410-ba67-c1a58f273792
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0060d08-10b3-46e7-9872-45ba79b49444"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5897f0ae-b764-4aa3-a4bd-3dd466b6d9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5897f0ae-b764-4aa3-a4bd-3dd466b6d9b4
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5897f0ae-b764-4aa3-a4bd-3dd466b6d9b4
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
correlation: qa-8f2b8c5b-d28b-4422-951b-1a4aeeee2060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f2b8c5b-d28b-4422-951b-1a4aeeee2060
Content-Type: application/json

--- request body ---
{"handle":"qa-cafba64e2880","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f2b8c5b-d28b-4422-951b-1a4aeeee2060
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f2b8c5b-d28b-4422-951b-1a4aeeee2060"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7d3350e-b3b6-4116-bfa9-c1d6b914d542

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7d3350e-b3b6-4116-bfa9-c1d6b914d542
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7d3350e-b3b6-4116-bfa9-c1d6b914d542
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
correlation: qa-117edc8e-a420-4e94-9da0-6306fffa5951

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-117edc8e-a420-4e94-9da0-6306fffa5951
Content-Type: application/json

--- request body ---
{"handle":"qa-273bc3864307","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-117edc8e-a420-4e94-9da0-6306fffa5951
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-117edc8e-a420-4e94-9da0-6306fffa5951"}
```
