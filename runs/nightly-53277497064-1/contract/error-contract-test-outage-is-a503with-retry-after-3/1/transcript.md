# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 470 | `qa-9e0e3dba-495e-42dc-a3b3-57a0d0d20af1` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-41c6171b-2405-4190-a462-25a32a1ab09a` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-c81d7d20-7dfe-4005-8d52-7f58804c20dd` |
| 4 | `POST /v1/conversations` | 201 | 77 | `qa-445543b8-af3d-42b2-8c14-c36cb3c9542b` |
| 5 | `PATCH /v1/accounts/me` | 503 | 18 | `qa-cd4a2bbe-f9b8-4eef-b78b-8379fdae8786` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-b13af385-f25c-43fc-8f61-ead769f373ec` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cbaa4b12-ab4e-40de-bd00-596b5c9d0cb9` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-ec1689f7-1828-4e31-b352-69e10467ccaa` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-9671a2dc-a728-42bd-a7ec-875b73f05aba` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-8dda00b6-0488-4090-964c-ebe172ea1cff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e0e3dba-495e-42dc-a3b3-57a0d0d20af1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e0e3dba-495e-42dc-a3b3-57a0d0d20af1
Content-Type: application/json

--- request body ---
{"handle":"qa-951a3123f12b","displayName":"QA 951a3123f12b","password":"****","region":"eu"}

--- response: 201 in 470 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e0e3dba-495e-42dc-a3b3-57a0d0d20af1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-951a3123f12b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_039b6de2-ab82-411d-b48c-60f29ee11cbb","handle":"qa-951a3123f12b","displayName":"QA 951a3123f12b","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.831419981Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-41c6171b-2405-4190-a462-25a32a1ab09a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41c6171b-2405-4190-a462-25a32a1ab09a
Content-Type: application/json

--- request body ---
{"handle":"qa-fc4dbacceb0d","displayName":"QA fc4dbacceb0d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-41c6171b-2405-4190-a462-25a32a1ab09a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-fc4dbacceb0d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30c13b73-d46d-433f-b94d-5bda0df470db","handle":"qa-fc4dbacceb0d","displayName":"QA fc4dbacceb0d","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.176688258Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c81d7d20-7dfe-4005-8d52-7f58804c20dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c81d7d20-7dfe-4005-8d52-7f58804c20dd
Content-Type: application/json

--- request body ---
{"handle":"qa-951a3123f12b","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c81d7d20-7dfe-4005-8d52-7f58804c20dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_039b6de2-ab82-411d-b48c-60f29ee11cbb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-445543b8-af3d-42b2-8c14-c36cb3c9542b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-445543b8-af3d-42b2-8c14-c36cb3c9542b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc4dbacceb0d","subject":"Error contract","message":"Hi"}

--- response: 201 in 77 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-445543b8-af3d-42b2-8c14-c36cb3c9542b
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
Location: /v1/conversations/cnv_1abc24be-2779-46cf-afad-3a55af5e32e5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1abc24be-2779-46cf-afad-3a55af5e32e5","subject":"Error contract","status":"open","region":"eu","participants":["qa-951a3123f12b","qa-fc4dbacceb0d"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.337069750Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-cd4a2bbe-f9b8-4eef-b78b-8379fdae8786

--- request headers ---
Accept: application/json
X-Fault-Key: cc381ecb-0966-459e-9e26-5b10b1152faf
X-Fault: unavailable-once
X-Correlation-Id: qa-cd4a2bbe-f9b8-4eef-b78b-8379fdae8786
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 18 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd4a2bbe-f9b8-4eef-b78b-8379fdae8786
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-cd4a2bbe-f9b8-4eef-b78b-8379fdae8786"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b13af385-f25c-43fc-8f61-ead769f373ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b13af385-f25c-43fc-8f61-ead769f373ec
Content-Type: application/json

--- request body ---
{"handle":"qa-fc4dbacceb0d","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b13af385-f25c-43fc-8f61-ead769f373ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30c13b73-d46d-433f-b94d-5bda0df470db"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbaa4b12-ab4e-40de-bd00-596b5c9d0cb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbaa4b12-ab4e-40de-bd00-596b5c9d0cb9
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbaa4b12-ab4e-40de-bd00-596b5c9d0cb9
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
correlation: qa-ec1689f7-1828-4e31-b352-69e10467ccaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec1689f7-1828-4e31-b352-69e10467ccaa
Content-Type: application/json

--- request body ---
{"handle":"qa-fc4dbacceb0d","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec1689f7-1828-4e31-b352-69e10467ccaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec1689f7-1828-4e31-b352-69e10467ccaa"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9671a2dc-a728-42bd-a7ec-875b73f05aba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9671a2dc-a728-42bd-a7ec-875b73f05aba
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9671a2dc-a728-42bd-a7ec-875b73f05aba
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
correlation: qa-8dda00b6-0488-4090-964c-ebe172ea1cff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dda00b6-0488-4090-964c-ebe172ea1cff
Content-Type: application/json

--- request body ---
{"handle":"qa-951a3123f12b","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8dda00b6-0488-4090-964c-ebe172ea1cff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8dda00b6-0488-4090-964c-ebe172ea1cff"}
```
