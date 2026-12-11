# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-119aba17-9a78-4cc6-bc1c-8a1f6e311ecc` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-289e346a-58ef-41d9-9aab-1be0894db19e` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-3f965939-45e6-4dd4-a142-da23ed13ec61` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-6210479c-9914-4b2a-9473-3dc1477179a9` |
| 5 | `POST /v1/conversations` | 201 | 4 | `qa-24b95a6f-3088-40c4-ba5a-3b7f15b69f93` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-53a75c66-6832-49f9-87de-663c9d4fadb1` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 14 | `qa-ff2eb6b6-054e-4ad9-b1eb-a2efcffcf6c1` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-3dc3d093-460c-40b0-a567-29642375422d` |
| 9 | `POST /v1/auth/token` | 401 | 23 | `qa-426a9718-c4bf-4283-bb3d-57bf6ed0e2a2` |
| 10 | `POST /v1/auth/token` | 200 | 13 | `qa-c2491ae3-65f7-4e5d-9ff5-d50070c0d7e6` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-317ed73f-fe0b-4ea3-8350-6471cef111b6` |
| 12 | `POST /v1/auth/token` | 401 | 19 | `qa-e4b17518-882e-4743-b7cc-8b7291878a0e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-42359bd4-6b80-47a9-9dd7-6e446a0b6caa` |
| 14 | `POST /v1/auth/token` | 401 | 31 | `qa-f0550d4b-f088-42d5-9452-03b131d51a97` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-119aba17-9a78-4cc6-bc1c-8a1f6e311ecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-119aba17-9a78-4cc6-bc1c-8a1f6e311ecc
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec3d1352207","displayName":"QA 0ec3d1352207","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-119aba17-9a78-4cc6-bc1c-8a1f6e311ecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Location: /v1/accounts/qa-0ec3d1352207
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e591acf-6d9b-4c45-98e0-72c27c3af5a0","handle":"qa-0ec3d1352207","displayName":"QA 0ec3d1352207","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.006463219Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-289e346a-58ef-41d9-9aab-1be0894db19e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-289e346a-58ef-41d9-9aab-1be0894db19e
Content-Type: application/json

--- request body ---
{"handle":"qa-d975b62faf73","displayName":"QA d975b62faf73","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-289e346a-58ef-41d9-9aab-1be0894db19e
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
Location: /v1/accounts/qa-d975b62faf73
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7baefb44-9fe1-4b31-9500-32ca55c8c863","handle":"qa-d975b62faf73","displayName":"QA d975b62faf73","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.073402404Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3f965939-45e6-4dd4-a142-da23ed13ec61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f965939-45e6-4dd4-a142-da23ed13ec61
Content-Type: application/json

--- request body ---
{"handle":"qa-d59c7186c082","displayName":"QA d59c7186c082","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f965939-45e6-4dd4-a142-da23ed13ec61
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
Location: /v1/accounts/qa-d59c7186c082
X-Served-Region: eu
Content-Length: 181

{"id":"acc_58e491b4-493b-4b55-a258-db5ddba3d638","handle":"qa-d59c7186c082","displayName":"QA d59c7186c082","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.123805286Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6210479c-9914-4b2a-9473-3dc1477179a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6210479c-9914-4b2a-9473-3dc1477179a9
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec3d1352207","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6210479c-9914-4b2a-9473-3dc1477179a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e591acf-6d9b-4c45-98e0-72c27c3af5a0"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-24b95a6f-3088-40c4-ba5a-3b7f15b69f93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24b95a6f-3088-40c4-ba5a-3b7f15b69f93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d975b62faf73","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-24b95a6f-3088-40c4-ba5a-3b7f15b69f93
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
Location: /v1/conversations/cnv_7fed0f0c-95b5-47dd-8f51-8e416ba5b090
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7fed0f0c-95b5-47dd-8f51-8e416ba5b090","subject":"Error contract","status":"open","region":"eu","participants":["qa-0ec3d1352207","qa-d975b62faf73"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.156597172Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-53a75c66-6832-49f9-87de-663c9d4fadb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a75c66-6832-49f9-87de-663c9d4fadb1
Content-Type: application/json

--- request body ---
{"handle":"qa-d59c7186c082","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-53a75c66-6832-49f9-87de-663c9d4fadb1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_58e491b4-493b-4b55-a258-db5ddba3d638"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_7fed0f0c-95b5-47dd-8f51-8e416ba5b090/messages
correlation: qa-ff2eb6b6-054e-4ad9-b1eb-a2efcffcf6c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff2eb6b6-054e-4ad9-b1eb-a2efcffcf6c1
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff2eb6b6-054e-4ad9-b1eb-a2efcffcf6c1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7fed0f0c-95b5-47dd-8f51-8e416ba5b090/messages","correlationId":"qa-ff2eb6b6-054e-4ad9-b1eb-a2efcffcf6c1"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3dc3d093-460c-40b0-a567-29642375422d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dc3d093-460c-40b0-a567-29642375422d
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3dc3d093-460c-40b0-a567-29642375422d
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
correlation: qa-426a9718-c4bf-4283-bb3d-57bf6ed0e2a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426a9718-c4bf-4283-bb3d-57bf6ed0e2a2
Content-Type: application/json

--- request body ---
{"handle":"qa-d59c7186c082","password":"****"}

--- response: 401 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-426a9718-c4bf-4283-bb3d-57bf6ed0e2a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-426a9718-c4bf-4283-bb3d-57bf6ed0e2a2"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c2491ae3-65f7-4e5d-9ff5-d50070c0d7e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2491ae3-65f7-4e5d-9ff5-d50070c0d7e6
Content-Type: application/json

--- request body ---
{"handle":"qa-d975b62faf73","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2491ae3-65f7-4e5d-9ff5-d50070c0d7e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7baefb44-9fe1-4b31-9500-32ca55c8c863"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-317ed73f-fe0b-4ea3-8350-6471cef111b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-317ed73f-fe0b-4ea3-8350-6471cef111b6
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-317ed73f-fe0b-4ea3-8350-6471cef111b6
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
correlation: qa-e4b17518-882e-4743-b7cc-8b7291878a0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b17518-882e-4743-b7cc-8b7291878a0e
Content-Type: application/json

--- request body ---
{"handle":"qa-d975b62faf73","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4b17518-882e-4743-b7cc-8b7291878a0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4b17518-882e-4743-b7cc-8b7291878a0e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42359bd4-6b80-47a9-9dd7-6e446a0b6caa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42359bd4-6b80-47a9-9dd7-6e446a0b6caa
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42359bd4-6b80-47a9-9dd7-6e446a0b6caa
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
correlation: qa-f0550d4b-f088-42d5-9452-03b131d51a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0550d4b-f088-42d5-9452-03b131d51a97
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec3d1352207","password":"****"}

--- response: 401 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0550d4b-f088-42d5-9452-03b131d51a97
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0550d4b-f088-42d5-9452-03b131d51a97"}
```
