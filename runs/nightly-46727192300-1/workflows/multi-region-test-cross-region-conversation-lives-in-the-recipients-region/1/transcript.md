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
| 1 | `POST /v1/accounts` | 201 | 344 | `qa-d45eb928-23e5-48c5-a665-c8d39534243d` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-de4a9536-9960-428f-90ec-2c6fc36d9906` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-bced71c8-e3f8-40a8-9303-d0600319f79b` |
| 4 | `POST /v1/conversations` | 201 | 90 | `qa-b3009d60-9f2b-4e5a-8ad8-092dfcc7aa7c` |
| 5 | `GET /v1/conversations/{id}` | 200 | 39 | `qa-c81edd7e-db75-43f8-a9e7-6b3f81f6cae4` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-f31ae3f3-51a8-41ef-bcb8-84f1d5e2745a` |
| 7 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-42b74e40-703e-441f-bd0f-efa1eb96dab9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1fa8b7e6-4b6f-4852-81db-106d6464df48` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-684b770b-34f9-4080-9078-5328d44b7f30` |
| 10 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-6f49f8d0-e223-4d65-986a-ae041736a9dd` |
| 11 | `POST /v1/auth/token` | 401 | 17 | `qa-13e8dd26-96bd-41ee-add8-0c4d783ca778` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d45eb928-23e5-48c5-a665-c8d39534243d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d45eb928-23e5-48c5-a665-c8d39534243d
Content-Type: application/json

--- request body ---
{"handle":"qa-a111c47c8be8","displayName":"QA a111c47c8be8","password":"****","region":"in"}

--- response: 201 in 344 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d45eb928-23e5-48c5-a665-c8d39534243d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-a111c47c8be8
X-Served-Region: in
Content-Length: 181

{"id":"acc_3642a6a2-46e6-4410-96c1-4342c3f34636","handle":"qa-a111c47c8be8","displayName":"QA a111c47c8be8","region":"in","role":"user","createdAt":"2026-12-01T19:31:32.571785370Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-de4a9536-9960-428f-90ec-2c6fc36d9906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de4a9536-9960-428f-90ec-2c6fc36d9906
Content-Type: application/json

--- request body ---
{"handle":"qa-b802c2dfa3c6","displayName":"QA b802c2dfa3c6","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-de4a9536-9960-428f-90ec-2c6fc36d9906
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
Location: /v1/accounts/qa-b802c2dfa3c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_663c412c-8305-4cad-b934-67b2d8318926","handle":"qa-b802c2dfa3c6","displayName":"QA b802c2dfa3c6","region":"eu","role":"user","createdAt":"2026-12-01T19:31:32.961991826Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bced71c8-e3f8-40a8-9303-d0600319f79b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bced71c8-e3f8-40a8-9303-d0600319f79b
Content-Type: application/json

--- request body ---
{"handle":"qa-a111c47c8be8","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bced71c8-e3f8-40a8-9303-d0600319f79b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3642a6a2-46e6-4410-96c1-4342c3f34636"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b3009d60-9f2b-4e5a-8ad8-092dfcc7aa7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3009d60-9f2b-4e5a-8ad8-092dfcc7aa7c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b802c2dfa3c6","subject":"Across regions","message":"Namaste"}

--- response: 201 in 90 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3009d60-9f2b-4e5a-8ad8-092dfcc7aa7c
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
Location: /v1/conversations/cnv_46cc9ee4-83bb-44fd-a447-ace62e865f59
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_46cc9ee4-83bb-44fd-a447-ace62e865f59","subject":"Across regions","status":"open","region":"eu","participants":["qa-a111c47c8be8","qa-b802c2dfa3c6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:33.127875713Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_46cc9ee4-83bb-44fd-a447-ace62e865f59
correlation: qa-c81edd7e-db75-43f8-a9e7-6b3f81f6cae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c81edd7e-db75-43f8-a9e7-6b3f81f6cae4
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c81edd7e-db75-43f8-a9e7-6b3f81f6cae4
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

{"id":"cnv_46cc9ee4-83bb-44fd-a447-ace62e865f59","subject":"Across regions","status":"open","region":"eu","participants":["qa-a111c47c8be8","qa-b802c2dfa3c6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:33.127875713Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f31ae3f3-51a8-41ef-bcb8-84f1d5e2745a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f31ae3f3-51a8-41ef-bcb8-84f1d5e2745a
Content-Type: application/json

--- request body ---
{"handle":"qa-b802c2dfa3c6","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f31ae3f3-51a8-41ef-bcb8-84f1d5e2745a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_663c412c-8305-4cad-b934-67b2d8318926"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_46cc9ee4-83bb-44fd-a447-ace62e865f59
correlation: qa-42b74e40-703e-441f-bd0f-efa1eb96dab9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42b74e40-703e-441f-bd0f-efa1eb96dab9
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-42b74e40-703e-441f-bd0f-efa1eb96dab9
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

{"id":"cnv_46cc9ee4-83bb-44fd-a447-ace62e865f59","subject":"Across regions","status":"open","region":"eu","participants":["qa-a111c47c8be8","qa-b802c2dfa3c6"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-01T19:31:33.127875713Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1fa8b7e6-4b6f-4852-81db-106d6464df48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fa8b7e6-4b6f-4852-81db-106d6464df48
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1fa8b7e6-4b6f-4852-81db-106d6464df48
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
correlation: qa-684b770b-34f9-4080-9078-5328d44b7f30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-684b770b-34f9-4080-9078-5328d44b7f30
Content-Type: application/json

--- request body ---
{"handle":"qa-b802c2dfa3c6","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-684b770b-34f9-4080-9078-5328d44b7f30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-684b770b-34f9-4080-9078-5328d44b7f30"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f49f8d0-e223-4d65-986a-ae041736a9dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f49f8d0-e223-4d65-986a-ae041736a9dd
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6f49f8d0-e223-4d65-986a-ae041736a9dd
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
correlation: qa-13e8dd26-96bd-41ee-add8-0c4d783ca778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e8dd26-96bd-41ee-add8-0c4d783ca778
Content-Type: application/json

--- request body ---
{"handle":"qa-a111c47c8be8","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13e8dd26-96bd-41ee-add8-0c4d783ca778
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13e8dd26-96bd-41ee-add8-0c4d783ca778"}
```
