# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 535 | `qa-9e9f5f24-0a88-402f-99ae-18bf06dada19` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-d3678947-1b1c-4e2a-b506-08c8472cebd0` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-5709e8a6-bbce-4fde-845b-d757ee7d194c` |
| 4 | `POST /v1/conversations` | 201 | 76 | `qa-d6f2aee2-dba9-41ed-b4bb-0db12d3f8edc` |
| 5 | `POST /v1/auth/token` | 200 | 29 | `qa-fd790b09-bf9f-4a27-919c-f6391706378d` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-acf9d3ae-dbe8-4ae9-9fdf-d2d5fa18af28` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 27 | `qa-70feb6aa-c312-4b01-b556-02baab12a41e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-14d2e9b3-34f0-4039-a2c8-21c8021a02fa` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-81b0c575-039e-4d14-9e1f-d6f4d7c0d652` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-ee8c0be0-6ae1-49f0-ad47-a4d0842d4330` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-7ca198b4-54e2-4f17-9578-c80bba879add` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e9f5f24-0a88-402f-99ae-18bf06dada19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e9f5f24-0a88-402f-99ae-18bf06dada19
Content-Type: application/json

--- request body ---
{"handle":"qa-c1516eb99e05","displayName":"QA c1516eb99e05","password":"****","region":"eu"}

--- response: 201 in 535 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e9f5f24-0a88-402f-99ae-18bf06dada19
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
Location: /v1/accounts/qa-c1516eb99e05
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd045702-f7be-4b83-a3aa-9ccdda4b7b9d","handle":"qa-c1516eb99e05","displayName":"QA c1516eb99e05","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.683322472Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d3678947-1b1c-4e2a-b506-08c8472cebd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3678947-1b1c-4e2a-b506-08c8472cebd0
Content-Type: application/json

--- request body ---
{"handle":"qa-b16bab1f213b","displayName":"QA b16bab1f213b","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3678947-1b1c-4e2a-b506-08c8472cebd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-b16bab1f213b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddd6f256-45b6-499c-8e38-2637765c2934","handle":"qa-b16bab1f213b","displayName":"QA b16bab1f213b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.125448208Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5709e8a6-bbce-4fde-845b-d757ee7d194c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5709e8a6-bbce-4fde-845b-d757ee7d194c
Content-Type: application/json

--- request body ---
{"handle":"qa-c1516eb99e05","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5709e8a6-bbce-4fde-845b-d757ee7d194c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd045702-f7be-4b83-a3aa-9ccdda4b7b9d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d6f2aee2-dba9-41ed-b4bb-0db12d3f8edc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f2aee2-dba9-41ed-b4bb-0db12d3f8edc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b16bab1f213b","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 76 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6f2aee2-dba9-41ed-b4bb-0db12d3f8edc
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
Location: /v1/conversations/cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18","subject":"Lunch?","status":"open","region":"eu","participants":["qa-c1516eb99e05","qa-b16bab1f213b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.362488150Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-fd790b09-bf9f-4a27-919c-f6391706378d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd790b09-bf9f-4a27-919c-f6391706378d
Content-Type: application/json

--- request body ---
{"handle":"qa-b16bab1f213b","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd790b09-bf9f-4a27-919c-f6391706378d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddd6f256-45b6-499c-8e38-2637765c2934"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18/messages
correlation: qa-acf9d3ae-dbe8-4ae9-9fdf-d2d5fa18af28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acf9d3ae-dbe8-4ae9-9fdf-d2d5fa18af28
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-acf9d3ae-dbe8-4ae9-9fdf-d2d5fa18af28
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
Content-Length: 203

{"id":"msg_7f4460dd-b776-48bf-93a2-4c2fcc21632d","conversationId":"cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18","sender":"qa-b16bab1f213b","body":"Friday works","createdAt":"2026-12-26T08:47:56.507982373Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18/messages
correlation: qa-70feb6aa-c312-4b01-b556-02baab12a41e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70feb6aa-c312-4b01-b556-02baab12a41e
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-70feb6aa-c312-4b01-b556-02baab12a41e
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
Content-Length: 432

{"items":[{"id":"msg_ccd9f7bd-b335-4b51-b27e-d0744abc7a86","conversationId":"cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18","sender":"qa-c1516eb99e05","body":"Free on Friday?","createdAt":"2026-12-26T08:47:56.362762493Z"},{"id":"msg_7f4460dd-b776-48bf-93a2-4c2fcc21632d","conversationId":"cnv_4d39d7f8-7d98-4281-8bc3-2a09d1482b18","sender":"qa-b16bab1f213b","body":"Friday works","createdAt":"2026-12-26T08:47:56.507982373Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-14d2e9b3-34f0-4039-a2c8-21c8021a02fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14d2e9b3-34f0-4039-a2c8-21c8021a02fa
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-14d2e9b3-34f0-4039-a2c8-21c8021a02fa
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
correlation: qa-81b0c575-039e-4d14-9e1f-d6f4d7c0d652

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b0c575-039e-4d14-9e1f-d6f4d7c0d652
Content-Type: application/json

--- request body ---
{"handle":"qa-b16bab1f213b","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81b0c575-039e-4d14-9e1f-d6f4d7c0d652
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81b0c575-039e-4d14-9e1f-d6f4d7c0d652"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee8c0be0-6ae1-49f0-ad47-a4d0842d4330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee8c0be0-6ae1-49f0-ad47-a4d0842d4330
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee8c0be0-6ae1-49f0-ad47-a4d0842d4330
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-7ca198b4-54e2-4f17-9578-c80bba879add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ca198b4-54e2-4f17-9578-c80bba879add
Content-Type: application/json

--- request body ---
{"handle":"qa-c1516eb99e05","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ca198b4-54e2-4f17-9578-c80bba879add
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ca198b4-54e2-4f17-9578-c80bba879add"}
```
