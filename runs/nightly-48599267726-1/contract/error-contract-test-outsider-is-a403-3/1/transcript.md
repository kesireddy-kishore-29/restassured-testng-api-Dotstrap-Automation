# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 91 | `qa-e046c829-cf09-4b88-b581-96f770aeb300` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-13298724-1ee3-4f94-9f0c-2f7e80e7a3e7` |
| 3 | `POST /v1/accounts` | 201 | 43 | `qa-4ca691fc-2f54-4af6-8bf4-1cc59290d971` |
| 4 | `POST /v1/auth/token` | 200 | 26 | `qa-bae24e94-099b-423e-8dee-a04be9def0f8` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-04ce46f0-6264-4212-a6c7-771a6135aaf3` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-ad890c14-52c5-4993-b9ce-c00081c954a7` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 22 | `qa-fda638ba-6aff-49b5-b4b5-53a33cac1417` |
| 8 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-7927831a-23bb-44d6-9b30-738543183f96` |
| 9 | `POST /v1/auth/token` | 401 | 28 | `qa-d6ed02a6-f850-4d3e-9f4e-bbc4696c09f5` |
| 10 | `POST /v1/auth/token` | 200 | 74 | `qa-b335aaa9-0ca5-4c8c-b145-ae0f4a0bcba4` |
| 11 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-ff45290f-51ee-45df-915c-7491aef33bc8` |
| 12 | `POST /v1/auth/token` | 401 | 55 | `qa-53245423-c348-4488-9841-43861d58bf1c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-05688f2e-78f0-479a-8944-ca4819e458a1` |
| 14 | `POST /v1/auth/token` | 401 | 29 | `qa-b0bbf9f9-334b-4048-bee6-d04fe8d8f592` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e046c829-cf09-4b88-b581-96f770aeb300

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e046c829-cf09-4b88-b581-96f770aeb300
Content-Type: application/json

--- request body ---
{"handle":"qa-035001199e76","displayName":"QA 035001199e76","password":"****","region":"eu"}

--- response: 201 in 91 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e046c829-cf09-4b88-b581-96f770aeb300
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-035001199e76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a88d5c87-94cb-45fb-8714-62ce15d9c54e","handle":"qa-035001199e76","displayName":"QA 035001199e76","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.748497053Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-13298724-1ee3-4f94-9f0c-2f7e80e7a3e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13298724-1ee3-4f94-9f0c-2f7e80e7a3e7
Content-Type: application/json

--- request body ---
{"handle":"qa-819c83fa756e","displayName":"QA 819c83fa756e","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-13298724-1ee3-4f94-9f0c-2f7e80e7a3e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Location: /v1/accounts/qa-819c83fa756e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_215882c0-fed7-4480-8d98-da7883326f93","handle":"qa-819c83fa756e","displayName":"QA 819c83fa756e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.826396092Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-4ca691fc-2f54-4af6-8bf4-1cc59290d971

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ca691fc-2f54-4af6-8bf4-1cc59290d971
Content-Type: application/json

--- request body ---
{"handle":"qa-52edc64114f7","displayName":"QA 52edc64114f7","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ca691fc-2f54-4af6-8bf4-1cc59290d971
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-52edc64114f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f333c1f-5156-439e-8afe-981bf47f29ba","handle":"qa-52edc64114f7","displayName":"QA 52edc64114f7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.903992820Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bae24e94-099b-423e-8dee-a04be9def0f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bae24e94-099b-423e-8dee-a04be9def0f8
Content-Type: application/json

--- request body ---
{"handle":"qa-035001199e76","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bae24e94-099b-423e-8dee-a04be9def0f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a88d5c87-94cb-45fb-8714-62ce15d9c54e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-04ce46f0-6264-4212-a6c7-771a6135aaf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04ce46f0-6264-4212-a6c7-771a6135aaf3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-819c83fa756e","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-04ce46f0-6264-4212-a6c7-771a6135aaf3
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
Location: /v1/conversations/cnv_a34ddde2-fcf0-40d7-92cb-44fcd42ce9ea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a34ddde2-fcf0-40d7-92cb-44fcd42ce9ea","subject":"Error contract","status":"open","region":"eu","participants":["qa-035001199e76","qa-819c83fa756e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.991166659Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad890c14-52c5-4993-b9ce-c00081c954a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad890c14-52c5-4993-b9ce-c00081c954a7
Content-Type: application/json

--- request body ---
{"handle":"qa-52edc64114f7","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad890c14-52c5-4993-b9ce-c00081c954a7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f333c1f-5156-439e-8afe-981bf47f29ba"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a34ddde2-fcf0-40d7-92cb-44fcd42ce9ea/read
correlation: qa-fda638ba-6aff-49b5-b4b5-53a33cac1417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fda638ba-6aff-49b5-b4b5-53a33cac1417
Content-Type: application/json

--- response: 403 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fda638ba-6aff-49b5-b4b5-53a33cac1417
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a34ddde2-fcf0-40d7-92cb-44fcd42ce9ea/read","correlationId":"qa-fda638ba-6aff-49b5-b4b5-53a33cac1417"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7927831a-23bb-44d6-9b30-738543183f96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7927831a-23bb-44d6-9b30-738543183f96
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7927831a-23bb-44d6-9b30-738543183f96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-d6ed02a6-f850-4d3e-9f4e-bbc4696c09f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6ed02a6-f850-4d3e-9f4e-bbc4696c09f5
Content-Type: application/json

--- request body ---
{"handle":"qa-52edc64114f7","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6ed02a6-f850-4d3e-9f4e-bbc4696c09f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6ed02a6-f850-4d3e-9f4e-bbc4696c09f5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b335aaa9-0ca5-4c8c-b145-ae0f4a0bcba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b335aaa9-0ca5-4c8c-b145-ae0f4a0bcba4
Content-Type: application/json

--- request body ---
{"handle":"qa-819c83fa756e","password":"****"}

--- response: 200 in 74 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b335aaa9-0ca5-4c8c-b145-ae0f4a0bcba4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_215882c0-fed7-4480-8d98-da7883326f93"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff45290f-51ee-45df-915c-7491aef33bc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff45290f-51ee-45df-915c-7491aef33bc8
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff45290f-51ee-45df-915c-7491aef33bc8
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
correlation: qa-53245423-c348-4488-9841-43861d58bf1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53245423-c348-4488-9841-43861d58bf1c
Content-Type: application/json

--- request body ---
{"handle":"qa-819c83fa756e","password":"****"}

--- response: 401 in 55 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53245423-c348-4488-9841-43861d58bf1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53245423-c348-4488-9841-43861d58bf1c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05688f2e-78f0-479a-8944-ca4819e458a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05688f2e-78f0-479a-8944-ca4819e458a1
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05688f2e-78f0-479a-8944-ca4819e458a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-b0bbf9f9-334b-4048-bee6-d04fe8d8f592

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0bbf9f9-334b-4048-bee6-d04fe8d8f592
Content-Type: application/json

--- request body ---
{"handle":"qa-035001199e76","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0bbf9f9-334b-4048-bee6-d04fe8d8f592
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0bbf9f9-334b-4048-bee6-d04fe8d8f592"}
```
