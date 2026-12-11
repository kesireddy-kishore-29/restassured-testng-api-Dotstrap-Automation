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
| 1 | `POST /v1/accounts` | 201 | 339 | `qa-69a3b19f-9448-4fb0-9aea-a68af0f3286b` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-da99a168-9aff-43dc-8520-8b73e57846c3` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-344577f1-5108-4d51-887e-f7590536367e` |
| 4 | `POST /v1/conversations` | 201 | 58 | `qa-65564c48-f597-4b6a-9dd0-3dec827575ba` |
| 5 | `POST /v1/auth/token` | 200 | 27 | `qa-4e51cc17-63b3-4554-84b3-bca794f12078` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-ad63a5f5-c50d-41ce-973e-20d4d9a94c0d` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-a88ffbdd-0916-4f53-81c2-5eaee391642c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8538c636-e932-435d-aa04-39be647bb81c` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-ff855c0e-f9fa-4e24-8405-74bea8d10035` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-25d7ae67-82e3-41ed-82c0-9ff8e3bcedbf` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-21250277-8e20-4df9-87ad-f8b267c0879c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-69a3b19f-9448-4fb0-9aea-a68af0f3286b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69a3b19f-9448-4fb0-9aea-a68af0f3286b
Content-Type: application/json

--- request body ---
{"handle":"qa-76435e1c1dc8","displayName":"QA 76435e1c1dc8","password":"****","region":"eu"}

--- response: 201 in 339 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-69a3b19f-9448-4fb0-9aea-a68af0f3286b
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
Location: /v1/accounts/qa-76435e1c1dc8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d9a6294-21bd-4af5-90d2-92b0928bcf0c","handle":"qa-76435e1c1dc8","displayName":"QA 76435e1c1dc8","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.893041124Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-da99a168-9aff-43dc-8520-8b73e57846c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da99a168-9aff-43dc-8520-8b73e57846c3
Content-Type: application/json

--- request body ---
{"handle":"qa-c177a20aefba","displayName":"QA c177a20aefba","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-da99a168-9aff-43dc-8520-8b73e57846c3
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
Location: /v1/accounts/qa-c177a20aefba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5bf00b1-5dd4-4548-a5df-fdbbaa33fa46","handle":"qa-c177a20aefba","displayName":"QA c177a20aefba","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.150302405Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-344577f1-5108-4d51-887e-f7590536367e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-344577f1-5108-4d51-887e-f7590536367e
Content-Type: application/json

--- request body ---
{"handle":"qa-76435e1c1dc8","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-344577f1-5108-4d51-887e-f7590536367e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d9a6294-21bd-4af5-90d2-92b0928bcf0c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65564c48-f597-4b6a-9dd0-3dec827575ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65564c48-f597-4b6a-9dd0-3dec827575ba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c177a20aefba","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 58 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-65564c48-f597-4b6a-9dd0-3dec827575ba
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
Location: /v1/conversations/cnv_171197f2-a40a-453a-8ce8-79005ee617b4
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_171197f2-a40a-453a-8ce8-79005ee617b4","subject":"Lunch?","status":"open","region":"eu","participants":["qa-76435e1c1dc8","qa-c177a20aefba"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.332501808Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4e51cc17-63b3-4554-84b3-bca794f12078

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e51cc17-63b3-4554-84b3-bca794f12078
Content-Type: application/json

--- request body ---
{"handle":"qa-c177a20aefba","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e51cc17-63b3-4554-84b3-bca794f12078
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5bf00b1-5dd4-4548-a5df-fdbbaa33fa46"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_171197f2-a40a-453a-8ce8-79005ee617b4/messages
correlation: qa-ad63a5f5-c50d-41ce-973e-20d4d9a94c0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad63a5f5-c50d-41ce-973e-20d4d9a94c0d
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad63a5f5-c50d-41ce-973e-20d4d9a94c0d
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

{"id":"msg_65c69602-4f16-4d1d-86fc-dda316d4389c","conversationId":"cnv_171197f2-a40a-453a-8ce8-79005ee617b4","sender":"qa-c177a20aefba","body":"Friday works","createdAt":"2026-12-04T03:19:52.431517482Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_171197f2-a40a-453a-8ce8-79005ee617b4/messages
correlation: qa-a88ffbdd-0916-4f53-81c2-5eaee391642c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a88ffbdd-0916-4f53-81c2-5eaee391642c
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a88ffbdd-0916-4f53-81c2-5eaee391642c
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

{"items":[{"id":"msg_77667edd-606b-4438-817b-217b42c6a467","conversationId":"cnv_171197f2-a40a-453a-8ce8-79005ee617b4","sender":"qa-76435e1c1dc8","body":"Free on Friday?","createdAt":"2026-12-04T03:19:52.332689781Z"},{"id":"msg_65c69602-4f16-4d1d-86fc-dda316d4389c","conversationId":"cnv_171197f2-a40a-453a-8ce8-79005ee617b4","sender":"qa-c177a20aefba","body":"Friday works","createdAt":"2026-12-04T03:19:52.431517482Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8538c636-e932-435d-aa04-39be647bb81c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8538c636-e932-435d-aa04-39be647bb81c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8538c636-e932-435d-aa04-39be647bb81c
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
correlation: qa-ff855c0e-f9fa-4e24-8405-74bea8d10035

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff855c0e-f9fa-4e24-8405-74bea8d10035
Content-Type: application/json

--- request body ---
{"handle":"qa-c177a20aefba","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff855c0e-f9fa-4e24-8405-74bea8d10035
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff855c0e-f9fa-4e24-8405-74bea8d10035"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25d7ae67-82e3-41ed-82c0-9ff8e3bcedbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25d7ae67-82e3-41ed-82c0-9ff8e3bcedbf
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25d7ae67-82e3-41ed-82c0-9ff8e3bcedbf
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
correlation: qa-21250277-8e20-4df9-87ad-f8b267c0879c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21250277-8e20-4df9-87ad-f8b267c0879c
Content-Type: application/json

--- request body ---
{"handle":"qa-76435e1c1dc8","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21250277-8e20-4df9-87ad-f8b267c0879c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21250277-8e20-4df9-87ad-f8b267c0879c"}
```
