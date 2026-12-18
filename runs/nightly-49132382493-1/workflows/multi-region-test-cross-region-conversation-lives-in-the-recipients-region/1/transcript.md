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
| 1 | `POST /v1/accounts` | 201 | 414 | `qa-f8ef9bb3-22dd-4dd6-8b2f-e17465a097db` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-30188437-d8cc-4b34-a751-4664a4e257df` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-9843e0d4-93f0-4a19-8d39-ca8828ab4de7` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-4cc6ad28-1a13-4fc8-9e3a-56334bdce0a1` |
| 5 | `GET /v1/conversations/{id}` | 200 | 21 | `qa-c7b5c687-524d-4ada-89ba-5e263fd13340` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-7868f642-02d3-452a-aeed-0f93a2a950ae` |
| 7 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-a5f0d58d-96ae-4b2f-b690-6fc100ad1f31` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b1202877-7d0c-4ea4-9d3c-47517e287b4c` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-0016b338-f975-469b-9a4c-1c29d0df39f4` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-48305d52-500e-4cd1-bfba-ba1f02e4e877` |
| 11 | `POST /v1/auth/token` | 401 | 16 | `qa-7dfb4646-2695-4cf1-879e-e7ae20fcf53e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f8ef9bb3-22dd-4dd6-8b2f-e17465a097db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8ef9bb3-22dd-4dd6-8b2f-e17465a097db
Content-Type: application/json

--- request body ---
{"handle":"qa-5c672f1928b5","displayName":"QA 5c672f1928b5","password":"****","region":"in"}

--- response: 201 in 414 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8ef9bb3-22dd-4dd6-8b2f-e17465a097db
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
Location: /v1/accounts/qa-5c672f1928b5
X-Served-Region: in
Content-Length: 181

{"id":"acc_8592d779-5810-477d-a397-6458ce17ee36","handle":"qa-5c672f1928b5","displayName":"QA 5c672f1928b5","region":"in","role":"user","createdAt":"2026-12-13T16:11:30.016278822Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-30188437-d8cc-4b34-a751-4664a4e257df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30188437-d8cc-4b34-a751-4664a4e257df
Content-Type: application/json

--- request body ---
{"handle":"qa-4c09076d422e","displayName":"QA 4c09076d422e","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-30188437-d8cc-4b34-a751-4664a4e257df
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
Location: /v1/accounts/qa-4c09076d422e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f630c21-c7c3-495d-ad0e-9ecf045da081","handle":"qa-4c09076d422e","displayName":"QA 4c09076d422e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.333902398Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9843e0d4-93f0-4a19-8d39-ca8828ab4de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9843e0d4-93f0-4a19-8d39-ca8828ab4de7
Content-Type: application/json

--- request body ---
{"handle":"qa-5c672f1928b5","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9843e0d4-93f0-4a19-8d39-ca8828ab4de7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8592d779-5810-477d-a397-6458ce17ee36"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4cc6ad28-1a13-4fc8-9e3a-56334bdce0a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cc6ad28-1a13-4fc8-9e3a-56334bdce0a1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4c09076d422e","subject":"Across regions","message":"Namaste"}

--- response: 201 in 70 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cc6ad28-1a13-4fc8-9e3a-56334bdce0a1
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
Location: /v1/conversations/cnv_58035d41-727e-498f-8246-9494ccb16f4f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_58035d41-727e-498f-8246-9494ccb16f4f","subject":"Across regions","status":"open","region":"eu","participants":["qa-5c672f1928b5","qa-4c09076d422e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:30.457895761Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_58035d41-727e-498f-8246-9494ccb16f4f
correlation: qa-c7b5c687-524d-4ada-89ba-5e263fd13340

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7b5c687-524d-4ada-89ba-5e263fd13340
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7b5c687-524d-4ada-89ba-5e263fd13340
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

{"id":"cnv_58035d41-727e-498f-8246-9494ccb16f4f","subject":"Across regions","status":"open","region":"eu","participants":["qa-5c672f1928b5","qa-4c09076d422e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:30.457895761Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7868f642-02d3-452a-aeed-0f93a2a950ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7868f642-02d3-452a-aeed-0f93a2a950ae
Content-Type: application/json

--- request body ---
{"handle":"qa-4c09076d422e","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-7868f642-02d3-452a-aeed-0f93a2a950ae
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f630c21-c7c3-495d-ad0e-9ecf045da081"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_58035d41-727e-498f-8246-9494ccb16f4f
correlation: qa-a5f0d58d-96ae-4b2f-b690-6fc100ad1f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5f0d58d-96ae-4b2f-b690-6fc100ad1f31
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5f0d58d-96ae-4b2f-b690-6fc100ad1f31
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

{"id":"cnv_58035d41-727e-498f-8246-9494ccb16f4f","subject":"Across regions","status":"open","region":"eu","participants":["qa-5c672f1928b5","qa-4c09076d422e"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-13T16:11:30.457895761Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1202877-7d0c-4ea4-9d3c-47517e287b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1202877-7d0c-4ea4-9d3c-47517e287b4c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1202877-7d0c-4ea4-9d3c-47517e287b4c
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
correlation: qa-0016b338-f975-469b-9a4c-1c29d0df39f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0016b338-f975-469b-9a4c-1c29d0df39f4
Content-Type: application/json

--- request body ---
{"handle":"qa-4c09076d422e","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0016b338-f975-469b-9a4c-1c29d0df39f4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0016b338-f975-469b-9a4c-1c29d0df39f4"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48305d52-500e-4cd1-bfba-ba1f02e4e877

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48305d52-500e-4cd1-bfba-ba1f02e4e877
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48305d52-500e-4cd1-bfba-ba1f02e4e877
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
correlation: qa-7dfb4646-2695-4cf1-879e-e7ae20fcf53e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dfb4646-2695-4cf1-879e-e7ae20fcf53e
Content-Type: application/json

--- request body ---
{"handle":"qa-5c672f1928b5","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7dfb4646-2695-4cf1-879e-e7ae20fcf53e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7dfb4646-2695-4cf1-879e-e7ae20fcf53e"}
```
