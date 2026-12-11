# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-de18e62c-4483-482c-bd86-8fbef5ab35bc` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-076dd7a2-a37b-4bdc-9260-cbf56be8b515` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-8bc69a38-c0e4-4f76-954d-7036c4f84281` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-2faf1afa-fbd0-4c16-9aa2-dff7fa066dd9` |
| 5 | `POST /v1/accounts` | 415 | 19 | `qa-b971f7a8-57db-4643-a780-be308174211b` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-79d048f8-d70d-41e1-8a5e-f1a6786c3dd6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ebcf00d5-274c-4b4d-9e0f-13188ae6328f` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-f64cc91e-9e1a-4448-b640-14631a321797` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-21cc62b4-5f86-4f36-a53a-028b1b830537` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-22df36ad-ff8e-4012-b135-d2418ac543bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-de18e62c-4483-482c-bd86-8fbef5ab35bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de18e62c-4483-482c-bd86-8fbef5ab35bc
Content-Type: application/json

--- request body ---
{"handle":"qa-366f557d8737","displayName":"QA 366f557d8737","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-de18e62c-4483-482c-bd86-8fbef5ab35bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-366f557d8737
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e93c05ef-ff98-4166-9ca4-1a8d52caeb01","handle":"qa-366f557d8737","displayName":"QA 366f557d8737","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.239058535Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-076dd7a2-a37b-4bdc-9260-cbf56be8b515

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076dd7a2-a37b-4bdc-9260-cbf56be8b515
Content-Type: application/json

--- request body ---
{"handle":"qa-7181948a729b","displayName":"QA 7181948a729b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-076dd7a2-a37b-4bdc-9260-cbf56be8b515
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Location: /v1/accounts/qa-7181948a729b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f3bb715-6972-48b6-8d7c-c9dcd2d4fdc1","handle":"qa-7181948a729b","displayName":"QA 7181948a729b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.284603035Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8bc69a38-c0e4-4f76-954d-7036c4f84281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bc69a38-c0e4-4f76-954d-7036c4f84281
Content-Type: application/json

--- request body ---
{"handle":"qa-366f557d8737","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bc69a38-c0e4-4f76-954d-7036c4f84281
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e93c05ef-ff98-4166-9ca4-1a8d52caeb01"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2faf1afa-fbd0-4c16-9aa2-dff7fa066dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2faf1afa-fbd0-4c16-9aa2-dff7fa066dd9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7181948a729b","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2faf1afa-fbd0-4c16-9aa2-dff7fa066dd9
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
Location: /v1/conversations/cnv_bd0548b2-8cf0-4f51-8175-a5191c083da1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd0548b2-8cf0-4f51-8175-a5191c083da1","subject":"Error contract","status":"open","region":"eu","participants":["qa-366f557d8737","qa-7181948a729b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.424460110Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b971f7a8-57db-4643-a780-be308174211b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b971f7a8-57db-4643-a780-be308174211b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b971f7a8-57db-4643-a780-be308174211b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-b971f7a8-57db-4643-a780-be308174211b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-79d048f8-d70d-41e1-8a5e-f1a6786c3dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d048f8-d70d-41e1-8a5e-f1a6786c3dd6
Content-Type: application/json

--- request body ---
{"handle":"qa-7181948a729b","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-79d048f8-d70d-41e1-8a5e-f1a6786c3dd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f3bb715-6972-48b6-8d7c-c9dcd2d4fdc1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ebcf00d5-274c-4b4d-9e0f-13188ae6328f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebcf00d5-274c-4b4d-9e0f-13188ae6328f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ebcf00d5-274c-4b4d-9e0f-13188ae6328f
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-f64cc91e-9e1a-4448-b640-14631a321797

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f64cc91e-9e1a-4448-b640-14631a321797
Content-Type: application/json

--- request body ---
{"handle":"qa-7181948a729b","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f64cc91e-9e1a-4448-b640-14631a321797
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f64cc91e-9e1a-4448-b640-14631a321797"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21cc62b4-5f86-4f36-a53a-028b1b830537

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21cc62b4-5f86-4f36-a53a-028b1b830537
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21cc62b4-5f86-4f36-a53a-028b1b830537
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-22df36ad-ff8e-4012-b135-d2418ac543bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22df36ad-ff8e-4012-b135-d2418ac543bb
Content-Type: application/json

--- request body ---
{"handle":"qa-366f557d8737","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22df36ad-ff8e-4012-b135-d2418ac543bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22df36ad-ff8e-4012-b135-d2418ac543bb"}
```
