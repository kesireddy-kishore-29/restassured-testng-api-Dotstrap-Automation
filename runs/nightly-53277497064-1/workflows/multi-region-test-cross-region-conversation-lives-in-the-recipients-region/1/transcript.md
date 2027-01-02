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
| 1 | `POST /v1/accounts` | 201 | 526 | `qa-0da6907d-991c-400c-abba-2e564f4e6a1f` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-dc95e02a-6a4d-443d-8108-cac1741b99d2` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-43b927a3-599a-4a77-bccc-a03efb376165` |
| 4 | `POST /v1/conversations` | 201 | 88 | `qa-0644fe79-305b-4227-9147-2a750af15118` |
| 5 | `GET /v1/conversations/{id}` | 200 | 29 | `qa-18a30582-3546-49bb-9888-12c0a6b6924c` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-64cfded5-101b-4dfa-8ff2-a74bd70a82f3` |
| 7 | `GET /v1/conversations/{id}` | 200 | 27 | `qa-73ad153a-6085-4b1c-ae4c-21153129c758` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-07f5689f-01eb-44d9-85e1-f9dd0375e64f` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-70cbf83c-50e3-4473-9e3e-0cb244c5b8b8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-1afa5d9a-184b-44b1-82ee-e11df408d79e` |
| 11 | `POST /v1/auth/token` | 401 | 17 | `qa-9f7945b6-3892-4174-b01b-e512037743de` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0da6907d-991c-400c-abba-2e564f4e6a1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0da6907d-991c-400c-abba-2e564f4e6a1f
Content-Type: application/json

--- request body ---
{"handle":"qa-a888a164f92a","displayName":"QA a888a164f92a","password":"****","region":"in"}

--- response: 201 in 526 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0da6907d-991c-400c-abba-2e564f4e6a1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-a888a164f92a
X-Served-Region: in
Content-Length: 181

{"id":"acc_286bc434-1b74-4b93-8674-41335770e854","handle":"qa-a888a164f92a","displayName":"QA a888a164f92a","region":"in","role":"user","createdAt":"2027-01-02T09:19:41.162242217Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dc95e02a-6a4d-443d-8108-cac1741b99d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc95e02a-6a4d-443d-8108-cac1741b99d2
Content-Type: application/json

--- request body ---
{"handle":"qa-1e9c43dbeced","displayName":"QA 1e9c43dbeced","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc95e02a-6a4d-443d-8108-cac1741b99d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-1e9c43dbeced
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7aa1efc-feed-4c44-b255-4cee1ec7dc13","handle":"qa-1e9c43dbeced","displayName":"QA 1e9c43dbeced","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.595007643Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-43b927a3-599a-4a77-bccc-a03efb376165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43b927a3-599a-4a77-bccc-a03efb376165
Content-Type: application/json

--- request body ---
{"handle":"qa-a888a164f92a","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-43b927a3-599a-4a77-bccc-a03efb376165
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_286bc434-1b74-4b93-8674-41335770e854"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0644fe79-305b-4227-9147-2a750af15118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0644fe79-305b-4227-9147-2a750af15118
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1e9c43dbeced","subject":"Across regions","message":"Namaste"}

--- response: 201 in 88 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0644fe79-305b-4227-9147-2a750af15118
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
Location: /v1/conversations/cnv_16596c7b-1dc3-4b07-97ef-c87e519c8cca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_16596c7b-1dc3-4b07-97ef-c87e519c8cca","subject":"Across regions","status":"open","region":"eu","participants":["qa-a888a164f92a","qa-1e9c43dbeced"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:41.803300183Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_16596c7b-1dc3-4b07-97ef-c87e519c8cca
correlation: qa-18a30582-3546-49bb-9888-12c0a6b6924c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18a30582-3546-49bb-9888-12c0a6b6924c
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-18a30582-3546-49bb-9888-12c0a6b6924c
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

{"id":"cnv_16596c7b-1dc3-4b07-97ef-c87e519c8cca","subject":"Across regions","status":"open","region":"eu","participants":["qa-a888a164f92a","qa-1e9c43dbeced"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:41.803300183Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-64cfded5-101b-4dfa-8ff2-a74bd70a82f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64cfded5-101b-4dfa-8ff2-a74bd70a82f3
Content-Type: application/json

--- request body ---
{"handle":"qa-1e9c43dbeced","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-64cfded5-101b-4dfa-8ff2-a74bd70a82f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7aa1efc-feed-4c44-b255-4cee1ec7dc13"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_16596c7b-1dc3-4b07-97ef-c87e519c8cca
correlation: qa-73ad153a-6085-4b1c-ae4c-21153129c758

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73ad153a-6085-4b1c-ae4c-21153129c758
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-73ad153a-6085-4b1c-ae4c-21153129c758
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

{"id":"cnv_16596c7b-1dc3-4b07-97ef-c87e519c8cca","subject":"Across regions","status":"open","region":"eu","participants":["qa-a888a164f92a","qa-1e9c43dbeced"],"messageCount":1,"unreadCount":1,"createdAt":"2027-01-02T09:19:41.803300183Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07f5689f-01eb-44d9-85e1-f9dd0375e64f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f5689f-01eb-44d9-85e1-f9dd0375e64f
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07f5689f-01eb-44d9-85e1-f9dd0375e64f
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
correlation: qa-70cbf83c-50e3-4473-9e3e-0cb244c5b8b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70cbf83c-50e3-4473-9e3e-0cb244c5b8b8
Content-Type: application/json

--- request body ---
{"handle":"qa-1e9c43dbeced","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70cbf83c-50e3-4473-9e3e-0cb244c5b8b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70cbf83c-50e3-4473-9e3e-0cb244c5b8b8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1afa5d9a-184b-44b1-82ee-e11df408d79e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1afa5d9a-184b-44b1-82ee-e11df408d79e
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1afa5d9a-184b-44b1-82ee-e11df408d79e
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
correlation: qa-9f7945b6-3892-4174-b01b-e512037743de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f7945b6-3892-4174-b01b-e512037743de
Content-Type: application/json

--- request body ---
{"handle":"qa-a888a164f92a","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f7945b6-3892-4174-b01b-e512037743de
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f7945b6-3892-4174-b01b-e512037743de"}
```
