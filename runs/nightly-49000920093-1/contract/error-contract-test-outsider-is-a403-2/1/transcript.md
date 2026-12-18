# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-d9b57073-4af5-4ccf-8b50-29551e1a8022` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-581853d2-20d0-4536-a3f7-d6f05a8d3d00` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-d51c7c00-01b8-44a3-86d1-d6e8801b3a90` |
| 4 | `POST /v1/auth/token` | 200 | 15 | `qa-a6e20368-4c52-4ba7-9848-3f2ca3185776` |
| 5 | `POST /v1/conversations` | 201 | 19 | `qa-d855ab0a-7774-4e9f-b075-8e05063aebd0` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-ac883ef8-a9fb-49b5-bdbf-85ec0a82f215` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-034840cc-ba8d-47c8-b807-39be5bf7326b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-7afb117f-5c3f-4855-9b2c-cfb06902ba6c` |
| 9 | `POST /v1/auth/token` | 401 | 15 | `qa-937024a3-3f45-45f0-81c9-7d234fa3feda` |
| 10 | `POST /v1/auth/token` | 200 | 41 | `qa-77506d77-e317-4f03-907f-d1a45eb9bae7` |
| 11 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-86b68196-4961-4d2f-992f-3dc64fb04a07` |
| 12 | `POST /v1/auth/token` | 401 | 39 | `qa-e80ff488-b059-499a-88e4-9ce9bf34d6d1` |
| 13 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-04aa6b1a-093b-4e43-bc94-afe6d6a3c2be` |
| 14 | `POST /v1/auth/token` | 401 | 18 | `qa-eea981b4-a745-4dbe-97af-15413fc1692c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d9b57073-4af5-4ccf-8b50-29551e1a8022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9b57073-4af5-4ccf-8b50-29551e1a8022
Content-Type: application/json

--- request body ---
{"handle":"qa-bb41b488f2b7","displayName":"QA bb41b488f2b7","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9b57073-4af5-4ccf-8b50-29551e1a8022
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Location: /v1/accounts/qa-bb41b488f2b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06cbb062-9a3f-4c3b-b88e-9bd9eaff1768","handle":"qa-bb41b488f2b7","displayName":"QA bb41b488f2b7","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.718538477Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-581853d2-20d0-4536-a3f7-d6f05a8d3d00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-581853d2-20d0-4536-a3f7-d6f05a8d3d00
Content-Type: application/json

--- request body ---
{"handle":"qa-f93fbf84cabe","displayName":"QA f93fbf84cabe","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-581853d2-20d0-4536-a3f7-d6f05a8d3d00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-f93fbf84cabe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6a24d3d-e7da-41c7-ad14-2e35e070d308","handle":"qa-f93fbf84cabe","displayName":"QA f93fbf84cabe","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.770313379Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-d51c7c00-01b8-44a3-86d1-d6e8801b3a90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d51c7c00-01b8-44a3-86d1-d6e8801b3a90
Content-Type: application/json

--- request body ---
{"handle":"qa-ddf6590df238","displayName":"QA ddf6590df238","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d51c7c00-01b8-44a3-86d1-d6e8801b3a90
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
Location: /v1/accounts/qa-ddf6590df238
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98261459-c06f-4fe6-9191-b4931b2f2259","handle":"qa-ddf6590df238","displayName":"QA ddf6590df238","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.822873059Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a6e20368-4c52-4ba7-9848-3f2ca3185776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6e20368-4c52-4ba7-9848-3f2ca3185776
Content-Type: application/json

--- request body ---
{"handle":"qa-bb41b488f2b7","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6e20368-4c52-4ba7-9848-3f2ca3185776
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06cbb062-9a3f-4c3b-b88e-9bd9eaff1768"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d855ab0a-7774-4e9f-b075-8e05063aebd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d855ab0a-7774-4e9f-b075-8e05063aebd0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f93fbf84cabe","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d855ab0a-7774-4e9f-b075-8e05063aebd0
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
Location: /v1/conversations/cnv_475998c9-eeeb-4e58-8cfc-72fc61d1ef7e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_475998c9-eeeb-4e58-8cfc-72fc61d1ef7e","subject":"Error contract","status":"open","region":"eu","participants":["qa-bb41b488f2b7","qa-f93fbf84cabe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.900725568Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac883ef8-a9fb-49b5-bdbf-85ec0a82f215

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac883ef8-a9fb-49b5-bdbf-85ec0a82f215
Content-Type: application/json

--- request body ---
{"handle":"qa-ddf6590df238","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac883ef8-a9fb-49b5-bdbf-85ec0a82f215
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98261459-c06f-4fe6-9191-b4931b2f2259"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_475998c9-eeeb-4e58-8cfc-72fc61d1ef7e/messages
correlation: qa-034840cc-ba8d-47c8-b807-39be5bf7326b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-034840cc-ba8d-47c8-b807-39be5bf7326b
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-034840cc-ba8d-47c8-b807-39be5bf7326b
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_475998c9-eeeb-4e58-8cfc-72fc61d1ef7e/messages","correlationId":"qa-034840cc-ba8d-47c8-b807-39be5bf7326b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7afb117f-5c3f-4855-9b2c-cfb06902ba6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7afb117f-5c3f-4855-9b2c-cfb06902ba6c
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7afb117f-5c3f-4855-9b2c-cfb06902ba6c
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
correlation: qa-937024a3-3f45-45f0-81c9-7d234fa3feda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-937024a3-3f45-45f0-81c9-7d234fa3feda
Content-Type: application/json

--- request body ---
{"handle":"qa-ddf6590df238","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-937024a3-3f45-45f0-81c9-7d234fa3feda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-937024a3-3f45-45f0-81c9-7d234fa3feda"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-77506d77-e317-4f03-907f-d1a45eb9bae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77506d77-e317-4f03-907f-d1a45eb9bae7
Content-Type: application/json

--- request body ---
{"handle":"qa-f93fbf84cabe","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-77506d77-e317-4f03-907f-d1a45eb9bae7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6a24d3d-e7da-41c7-ad14-2e35e070d308"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86b68196-4961-4d2f-992f-3dc64fb04a07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86b68196-4961-4d2f-992f-3dc64fb04a07
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86b68196-4961-4d2f-992f-3dc64fb04a07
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
correlation: qa-e80ff488-b059-499a-88e4-9ce9bf34d6d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e80ff488-b059-499a-88e4-9ce9bf34d6d1
Content-Type: application/json

--- request body ---
{"handle":"qa-f93fbf84cabe","password":"****"}

--- response: 401 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e80ff488-b059-499a-88e4-9ce9bf34d6d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e80ff488-b059-499a-88e4-9ce9bf34d6d1"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04aa6b1a-093b-4e43-bc94-afe6d6a3c2be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04aa6b1a-093b-4e43-bc94-afe6d6a3c2be
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04aa6b1a-093b-4e43-bc94-afe6d6a3c2be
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-eea981b4-a745-4dbe-97af-15413fc1692c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eea981b4-a745-4dbe-97af-15413fc1692c
Content-Type: application/json

--- request body ---
{"handle":"qa-bb41b488f2b7","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eea981b4-a745-4dbe-97af-15413fc1692c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eea981b4-a745-4dbe-97af-15413fc1692c"}
```
