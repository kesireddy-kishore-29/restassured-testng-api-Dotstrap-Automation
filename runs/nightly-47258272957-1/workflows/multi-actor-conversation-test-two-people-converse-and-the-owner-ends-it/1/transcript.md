# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 353 | `qa-510ebe9e-2055-4146-87fd-4ce2136aff44` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-2e34e50e-7adc-48ba-920a-396ed279b8cf` |
| 3 | `POST /v1/accounts` | 201 | 34 | `qa-9d0d02c3-3950-4fee-94d7-95f4f60a83a3` |
| 4 | `POST /v1/auth/token` | 200 | 28 | `qa-821d6890-d7a6-4a36-a22c-424ef947e576` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-3ad95062-1ed4-4461-9932-bae0fae75d54` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-8b6ffe2d-9323-44f0-9279-b6011e490628` |
| 7 | `GET /v1/conversations` | 200 | 32 | `qa-849ecf33-bc44-4895-9cb0-81d4d0f09a19` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 34 | `qa-78d67212-7a11-478a-95e9-26f93abd9fe3` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 15 | `qa-9a79eb7c-b30b-43e9-8af7-59d1f877d39d` |
| 10 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-51532806-debe-490e-81b9-83504ea29135` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-3d78a40b-6990-4ae2-906d-1e15d2c89748` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-1f0cae0b-0e03-4df9-92c6-211cd1ca8363` |
| 13 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-a8136372-6999-4cd5-95e3-a391635e4a8b` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-ed46c1c2-85b2-4108-987d-eb18814ce971` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-f483b209-d9b7-4e5c-ad36-261f2c4d8c72` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-7a53b037-65ea-47fe-9b1b-501a374685e9` |
| 17 | `POST /v1/auth/token` | 200 | 7 | `qa-6bdbc780-8f2e-49af-907d-b046aa8fd298` |
| 18 | `GET /v1/conversations/{id}` | 403 | 31 | `qa-d2678b82-b758-4e18-b70b-94351ad73891` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-9d5e4ee1-d42b-4b8d-a374-4c10f6b2f0a8` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-eef56b56-3f96-440e-8d37-5e765f0551dd` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-d80eef0a-dcce-4c9b-86ad-7a50db950e1b` |
| 22 | `GET /v1/credits/balance` | 200 | 6 | `qa-42eb0500-da81-435c-b1f4-e3bd37fb98e4` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-fa2f09b4-e130-48b4-8b1b-3f42a645a0be` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-28dab220-01e6-487f-b305-d04bb121ae47` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-c4ad1860-3cf2-4d3c-881b-d6cee8dd855a` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-7c656d07-34de-43b7-b135-e6f15bca6994` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-0cbd4984-36cc-4dcc-8514-9174107941fc` |
| 28 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-5f7453f9-e49e-4ab4-ad2e-29906586d21f` |
| 29 | `POST /v1/auth/token` | 401 | 4 | `qa-ce558e6e-c324-4a58-9b26-d71aa71fce23` |
| 30 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9286506b-2fde-4038-a9ea-151ecd00ffa2` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-8af0f479-36c2-4d55-888e-4ae0a407da67` |
| 32 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-18ba29aa-aa81-496c-a207-15b65d0d68a5` |
| 33 | `POST /v1/auth/token` | 401 | 4 | `qa-a0283f88-c391-48d9-9b70-9627e957edd6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-510ebe9e-2055-4146-87fd-4ce2136aff44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-510ebe9e-2055-4146-87fd-4ce2136aff44
Content-Type: application/json

--- request body ---
{"handle":"qa-7b3c044599ce","displayName":"QA 7b3c044599ce","password":"****","region":"eu"}

--- response: 201 in 353 ms ---
Date: Fri, 04 Dec 2026 03:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-510ebe9e-2055-4146-87fd-4ce2136aff44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-7b3c044599ce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2343c1a-d26e-42ff-8c4e-45565786571e","handle":"qa-7b3c044599ce","displayName":"QA 7b3c044599ce","region":"eu","role":"user","createdAt":"2026-12-04T03:19:43.027166874Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e34e50e-7adc-48ba-920a-396ed279b8cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e34e50e-7adc-48ba-920a-396ed279b8cf
Content-Type: application/json

--- request body ---
{"handle":"qa-58c7e7ad70cd","displayName":"QA 58c7e7ad70cd","password":"****","region":"us"}

--- response: 201 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e34e50e-7adc-48ba-920a-396ed279b8cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-58c7e7ad70cd
X-Served-Region: us
Content-Length: 181

{"id":"acc_2209b764-6e6c-4011-850e-71fc4f5fcecd","handle":"qa-58c7e7ad70cd","displayName":"QA 58c7e7ad70cd","region":"us","role":"user","createdAt":"2026-12-04T03:19:43.369161673Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9d0d02c3-3950-4fee-94d7-95f4f60a83a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d0d02c3-3950-4fee-94d7-95f4f60a83a3
Content-Type: application/json

--- request body ---
{"handle":"qa-24aff53520ba","displayName":"QA 24aff53520ba","password":"****","region":"in"}

--- response: 201 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d0d02c3-3950-4fee-94d7-95f4f60a83a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-24aff53520ba
X-Served-Region: in
Content-Length: 181

{"id":"acc_e381aaba-bbe4-4120-abce-2da4151b6234","handle":"qa-24aff53520ba","displayName":"QA 24aff53520ba","region":"in","role":"user","createdAt":"2026-12-04T03:19:43.433785950Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-821d6890-d7a6-4a36-a22c-424ef947e576

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-821d6890-d7a6-4a36-a22c-424ef947e576
Content-Type: application/json

--- request body ---
{"handle":"qa-7b3c044599ce","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-821d6890-d7a6-4a36-a22c-424ef947e576
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2343c1a-d26e-42ff-8c4e-45565786571e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3ad95062-1ed4-4461-9932-bae0fae75d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ad95062-1ed4-4461-9932-bae0fae75d54
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-58c7e7ad70cd","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ad95062-1ed4-4461-9932-bae0fae75d54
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
Location: /v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559
X-Data-Region: us
Content-Length: 238

{"id":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7b3c044599ce","qa-58c7e7ad70cd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:43.542701436Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8b6ffe2d-9323-44f0-9279-b6011e490628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b6ffe2d-9323-44f0-9279-b6011e490628
Content-Type: application/json

--- request body ---
{"handle":"qa-58c7e7ad70cd","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b6ffe2d-9323-44f0-9279-b6011e490628
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2209b764-6e6c-4011-850e-71fc4f5fcecd"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-849ecf33-bc44-4895-9cb0-81d4d0f09a19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-849ecf33-bc44-4895-9cb0-81d4d0f09a19
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-849ecf33-bc44-4895-9cb0-81d4d0f09a19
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
X-Served-Region: us
Content-Length: 260

{"items":[{"id":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7b3c044599ce","qa-58c7e7ad70cd"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-04T03:19:43.542701436Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-78d67212-7a11-478a-95e9-26f93abd9fe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78d67212-7a11-478a-95e9-26f93abd9fe3
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-78d67212-7a11-478a-95e9-26f93abd9fe3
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
X-Served-Region: us
Content-Length: 234

{"items":[{"id":"msg_e8323dec-3c14-4b85-abc3-3649c820f41c","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-7b3c044599ce","body":"Hi Ben, got a minute?","createdAt":"2026-12-04T03:19:43.542718681Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/read
correlation: qa-9a79eb7c-b30b-43e9-8af7-59d1f877d39d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a79eb7c-b30b-43e9-8af7-59d1f877d39d
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a79eb7c-b30b-43e9-8af7-59d1f877d39d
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
X-Served-Region: us
Content-Length: 77

{"conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559
correlation: qa-51532806-debe-490e-81b9-83504ea29135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51532806-debe-490e-81b9-83504ea29135
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-51532806-debe-490e-81b9-83504ea29135
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7b3c044599ce","qa-58c7e7ad70cd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:43.542701436Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-3d78a40b-6990-4ae2-906d-1e15d2c89748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d78a40b-6990-4ae2-906d-1e15d2c89748
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d78a40b-6990-4ae2-906d-1e15d2c89748
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 206

{"id":"msg_38c602e9-934e-45f4-9526-686b61125b07","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-58c7e7ad70cd","body":"Sure, now works","createdAt":"2026-12-04T03:19:44.078840163Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-1f0cae0b-0e03-4df9-92c6-211cd1ca8363

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f0cae0b-0e03-4df9-92c6-211cd1ca8363
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f0cae0b-0e03-4df9-92c6-211cd1ca8363
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 202

{"id":"msg_cb9598cb-3f1b-4842-806a-04a4e396e178","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-58c7e7ad70cd","body":"Calling you","createdAt":"2026-12-04T03:19:44.121629356Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559
correlation: qa-a8136372-6999-4cd5-95e3-a391635e4a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8136372-6999-4cd5-95e3-a391635e4a8b
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8136372-6999-4cd5-95e3-a391635e4a8b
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7b3c044599ce","qa-58c7e7ad70cd"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-04T03:19:43.542701436Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-ed46c1c2-85b2-4108-987d-eb18814ce971

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed46c1c2-85b2-4108-987d-eb18814ce971
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed46c1c2-85b2-4108-987d-eb18814ce971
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
X-Served-Region: eu
Content-Length: 644

{"items":[{"id":"msg_e8323dec-3c14-4b85-abc3-3649c820f41c","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-7b3c044599ce","body":"Hi Ben, got a minute?","createdAt":"2026-12-04T03:19:43.542718681Z"},{"id":"msg_38c602e9-934e-45f4-9526-686b61125b07","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-58c7e7ad70cd","body":"Sure, now works","createdAt":"2026-12-04T03:19:44.078840163Z"},{"id":"msg_cb9598cb-3f1b-4842-806a-04a4e396e178","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-58c7e7ad70cd","body":"Calling you","createdAt":"2026-12-04T03:19:44.121629356Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-f483b209-d9b7-4e5c-ad36-261f2c4d8c72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f483b209-d9b7-4e5c-ad36-261f2c4d8c72
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f483b209-d9b7-4e5c-ad36-261f2c4d8c72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_d2343c1a-d26e-42ff-8c4e-45565786571e"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-7a53b037-65ea-47fe-9b1b-501a374685e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a53b037-65ea-47fe-9b1b-501a374685e9
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a53b037-65ea-47fe-9b1b-501a374685e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_2209b764-6e6c-4011-850e-71fc4f5fcecd"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-6bdbc780-8f2e-49af-907d-b046aa8fd298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bdbc780-8f2e-49af-907d-b046aa8fd298
Content-Type: application/json

--- request body ---
{"handle":"qa-24aff53520ba","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bdbc780-8f2e-49af-907d-b046aa8fd298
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e381aaba-bbe4-4120-abce-2da4151b6234"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559
correlation: qa-d2678b82-b758-4e18-b70b-94351ad73891

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2678b82-b758-4e18-b70b-94351ad73891
Content-Type: application/json

--- response: 403 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2678b82-b758-4e18-b70b-94351ad73891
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","correlationId":"qa-d2678b82-b758-4e18-b70b-94351ad73891"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-9d5e4ee1-d42b-4b8d-a374-4c10f6b2f0a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d5e4ee1-d42b-4b8d-a374-4c10f6b2f0a8
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d5e4ee1-d42b-4b8d-a374-4c10f6b2f0a8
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages","correlationId":"qa-9d5e4ee1-d42b-4b8d-a374-4c10f6b2f0a8"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-eef56b56-3f96-440e-8d37-5e765f0551dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef56b56-3f96-440e-8d37-5e765f0551dd
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eef56b56-3f96-440e-8d37-5e765f0551dd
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages","correlationId":"qa-eef56b56-3f96-440e-8d37-5e765f0551dd"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-d80eef0a-dcce-4c9b-86ad-7a50db950e1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d80eef0a-dcce-4c9b-86ad-7a50db950e1b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d80eef0a-dcce-4c9b-86ad-7a50db950e1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-42eb0500-da81-435c-b1f4-e3bd37fb98e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42eb0500-da81-435c-b1f4-e3bd37fb98e4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-42eb0500-da81-435c-b1f4-e3bd37fb98e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_e381aaba-bbe4-4120-abce-2da4151b6234"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/close
correlation: qa-fa2f09b4-e130-48b4-8b1b-3f42a645a0be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa2f09b4-e130-48b4-8b1b-3f42a645a0be
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa2f09b4-e130-48b4-8b1b-3f42a645a0be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-7b3c044599ce","qa-58c7e7ad70cd"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-04T03:19:43.542701436Z","closedAt":"2026-12-04T03:19:44.520579332Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/close
correlation: qa-28dab220-01e6-487f-b305-d04bb121ae47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28dab220-01e6-487f-b305-d04bb121ae47
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-28dab220-01e6-487f-b305-d04bb121ae47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-7b3c044599ce","qa-58c7e7ad70cd"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-04T03:19:43.542701436Z","closedAt":"2026-12-04T03:19:44.520579332Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-c4ad1860-3cf2-4d3c-881b-d6cee8dd855a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4ad1860-3cf2-4d3c-881b-d6cee8dd855a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4ad1860-3cf2-4d3c-881b-d6cee8dd855a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_e8323dec-3c14-4b85-abc3-3649c820f41c","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-7b3c044599ce","body":"Hi Ben, got a minute?","createdAt":"2026-12-04T03:19:43.542718681Z"},{"id":"msg_38c602e9-934e-45f4-9526-686b61125b07","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-58c7e7ad70cd","body":"Sure, now works","createdAt":"2026-12-04T03:19:44.078840163Z"},{"id":"msg_cb9598cb-3f1b-4842-806a-04a4e396e178","conversationId":"cnv_e32f54db-0604-4344-bfc7-c9f2b1885559","sender":"qa-58c7e7ad70cd","body":"Calling you","createdAt":"2026-12-04T03:19:44.121629356Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages
correlation: qa-7c656d07-34de-43b7-b135-e6f15bca6994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c656d07-34de-43b7-b135-e6f15bca6994
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c656d07-34de-43b7-b135-e6f15bca6994
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_e32f54db-0604-4344-bfc7-c9f2b1885559/messages","correlationId":"qa-7c656d07-34de-43b7-b135-e6f15bca6994"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-0cbd4984-36cc-4dcc-8514-9174107941fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cbd4984-36cc-4dcc-8514-9174107941fc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cbd4984-36cc-4dcc-8514-9174107941fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_2209b764-6e6c-4011-850e-71fc4f5fcecd"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f7453f9-e49e-4ab4-ad2e-29906586d21f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f7453f9-e49e-4ab4-ad2e-29906586d21f
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f7453f9-e49e-4ab4-ad2e-29906586d21f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-ce558e6e-c324-4a58-9b26-d71aa71fce23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce558e6e-c324-4a58-9b26-d71aa71fce23
Content-Type: application/json

--- request body ---
{"handle":"qa-24aff53520ba","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce558e6e-c324-4a58-9b26-d71aa71fce23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce558e6e-c324-4a58-9b26-d71aa71fce23"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9286506b-2fde-4038-a9ea-151ecd00ffa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9286506b-2fde-4038-a9ea-151ecd00ffa2
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9286506b-2fde-4038-a9ea-151ecd00ffa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-8af0f479-36c2-4d55-888e-4ae0a407da67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8af0f479-36c2-4d55-888e-4ae0a407da67
Content-Type: application/json

--- request body ---
{"handle":"qa-58c7e7ad70cd","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8af0f479-36c2-4d55-888e-4ae0a407da67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8af0f479-36c2-4d55-888e-4ae0a407da67"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-18ba29aa-aa81-496c-a207-15b65d0d68a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18ba29aa-aa81-496c-a207-15b65d0d68a5
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-18ba29aa-aa81-496c-a207-15b65d0d68a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-a0283f88-c391-48d9-9b70-9627e957edd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0283f88-c391-48d9-9b70-9627e957edd6
Content-Type: application/json

--- request body ---
{"handle":"qa-7b3c044599ce","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0283f88-c391-48d9-9b70-9627e957edd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0283f88-c391-48d9-9b70-9627e957edd6"}
```
