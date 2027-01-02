# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 407 | `qa-401bada9-0f7f-434e-96a9-40a8158aca2a` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-fc497ea8-3262-455a-81ae-a7e6157868f6` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-941bb147-a434-43fc-87f7-b5af06d58533` |
| 4 | `POST /v1/conversations` | 201 | 90 | `qa-5dbf9ea3-adfd-41b2-abef-09eec4feaa10` |
| 5 | `GET /v1/conversations/{id}` | 200 | 26 | `qa-a66fa782-e101-456b-9e68-92aaf968c9f1` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-6135e080-0cf2-423c-a42e-74f513518f24` |
| 7 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-b01f7bdc-d22c-4c43-a262-a50bce9db04b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-930fdb68-4687-4c28-b912-247fcc9d6ea8` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-8d42640b-e691-42ff-b8a4-80058944ec2b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-00f61625-4ed8-4707-98c0-f4ca881f8e72` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-aceda230-e5d9-4bc5-898f-a9bf99c8ede6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-401bada9-0f7f-434e-96a9-40a8158aca2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-401bada9-0f7f-434e-96a9-40a8158aca2a
Content-Type: application/json

--- request body ---
{"handle":"qa-586f8a42fdb3","displayName":"QA 586f8a42fdb3","password":"****","region":"in"}

--- response: 201 in 407 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-401bada9-0f7f-434e-96a9-40a8158aca2a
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
Location: /v1/accounts/qa-586f8a42fdb3
X-Served-Region: in
Content-Length: 181

{"id":"acc_a5d31c5f-6c85-467a-8238-0f769bf13500","handle":"qa-586f8a42fdb3","displayName":"QA 586f8a42fdb3","region":"in","role":"user","createdAt":"2026-12-27T08:59:06.128877170Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fc497ea8-3262-455a-81ae-a7e6157868f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc497ea8-3262-455a-81ae-a7e6157868f6
Content-Type: application/json

--- request body ---
{"handle":"qa-68de87270207","displayName":"QA 68de87270207","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc497ea8-3262-455a-81ae-a7e6157868f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-68de87270207
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4cdad996-225d-44f6-9ac4-0ebef787d89f","handle":"qa-68de87270207","displayName":"QA 68de87270207","region":"eu","role":"user","createdAt":"2026-12-27T08:59:06.533617458Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-941bb147-a434-43fc-87f7-b5af06d58533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-941bb147-a434-43fc-87f7-b5af06d58533
Content-Type: application/json

--- request body ---
{"handle":"qa-586f8a42fdb3","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-941bb147-a434-43fc-87f7-b5af06d58533
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5d31c5f-6c85-467a-8238-0f769bf13500"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5dbf9ea3-adfd-41b2-abef-09eec4feaa10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dbf9ea3-adfd-41b2-abef-09eec4feaa10
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-68de87270207","subject":"Across regions","message":"Namaste"}

--- response: 201 in 90 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dbf9ea3-adfd-41b2-abef-09eec4feaa10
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
X-Served-Region: in
Location: /v1/conversations/cnv_56265ac5-5919-4126-a8e2-1ab5bb0f340e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_56265ac5-5919-4126-a8e2-1ab5bb0f340e","subject":"Across regions","status":"open","region":"eu","participants":["qa-586f8a42fdb3","qa-68de87270207"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:06.701454849Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_56265ac5-5919-4126-a8e2-1ab5bb0f340e
correlation: qa-a66fa782-e101-456b-9e68-92aaf968c9f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a66fa782-e101-456b-9e68-92aaf968c9f1
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-a66fa782-e101-456b-9e68-92aaf968c9f1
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_56265ac5-5919-4126-a8e2-1ab5bb0f340e","subject":"Across regions","status":"open","region":"eu","participants":["qa-586f8a42fdb3","qa-68de87270207"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:06.701454849Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6135e080-0cf2-423c-a42e-74f513518f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6135e080-0cf2-423c-a42e-74f513518f24
Content-Type: application/json

--- request body ---
{"handle":"qa-68de87270207","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-6135e080-0cf2-423c-a42e-74f513518f24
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4cdad996-225d-44f6-9ac4-0ebef787d89f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_56265ac5-5919-4126-a8e2-1ab5bb0f340e
correlation: qa-b01f7bdc-d22c-4c43-a262-a50bce9db04b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b01f7bdc-d22c-4c43-a262-a50bce9db04b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-b01f7bdc-d22c-4c43-a262-a50bce9db04b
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_56265ac5-5919-4126-a8e2-1ab5bb0f340e","subject":"Across regions","status":"open","region":"eu","participants":["qa-586f8a42fdb3","qa-68de87270207"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-27T08:59:06.701454849Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-930fdb68-4687-4c28-b912-247fcc9d6ea8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-930fdb68-4687-4c28-b912-247fcc9d6ea8
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-930fdb68-4687-4c28-b912-247fcc9d6ea8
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
correlation: qa-8d42640b-e691-42ff-b8a4-80058944ec2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d42640b-e691-42ff-b8a4-80058944ec2b
Content-Type: application/json

--- request body ---
{"handle":"qa-68de87270207","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d42640b-e691-42ff-b8a4-80058944ec2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d42640b-e691-42ff-b8a4-80058944ec2b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-00f61625-4ed8-4707-98c0-f4ca881f8e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00f61625-4ed8-4707-98c0-f4ca881f8e72
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-00f61625-4ed8-4707-98c0-f4ca881f8e72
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-aceda230-e5d9-4bc5-898f-a9bf99c8ede6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aceda230-e5d9-4bc5-898f-a9bf99c8ede6
Content-Type: application/json

--- request body ---
{"handle":"qa-586f8a42fdb3","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aceda230-e5d9-4bc5-898f-a9bf99c8ede6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aceda230-e5d9-4bc5-898f-a9bf99c8ede6"}
```
