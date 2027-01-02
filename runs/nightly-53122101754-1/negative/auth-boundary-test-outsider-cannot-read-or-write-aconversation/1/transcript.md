# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-29d3e4df-fd59-4d2f-beb0-72fefa738c15` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-ced8aa26-67af-4767-93e4-e3eab9768c3d` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-6e445be3-802d-404e-957d-4ad5ceed0445` |
| 4 | `POST /v1/auth/token` | 200 | 39 | `qa-ff05353d-7f02-4937-ac81-6ddd2c73c3a6` |
| 5 | `POST /v1/conversations` | 201 | 24 | `qa-1d490a4c-b1d2-4a48-89a4-9235b3ad85aa` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-19f4636f-ea14-4777-a802-4933e2578b7d` |
| 7 | `GET /v1/conversations/{id}` | 403 | 13 | `qa-d7691e8b-bb1c-4e4a-82dd-04691e84aee5` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 8 | `qa-72e31d0c-6362-4658-bc4b-df5285de89be` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 8 | `qa-5119e8bb-3c8a-4ad2-ba84-d77d377bd179` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-56b1c53d-5c3b-4733-b353-84d7d345728f` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-baa45566-dc0e-4c96-a897-421344120a89` |
| 12 | `POST /v1/auth/token` | 200 | 14 | `qa-43c76f2e-d71c-4f41-811c-c6258d6b9ed7` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6fc25867-c835-428f-8b8f-2aa5f6e88162` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-0796b57e-1fa8-4f9a-85d3-3340ad860c19` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c7411c84-360d-4c90-ab69-ba84f4e8b154` |
| 16 | `POST /v1/auth/token` | 401 | 8 | `qa-8fac24a7-59dd-4640-a87a-20c8f1d6bca5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-29d3e4df-fd59-4d2f-beb0-72fefa738c15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29d3e4df-fd59-4d2f-beb0-72fefa738c15
Content-Type: application/json

--- request body ---
{"handle":"qa-f48d4ff562c4","displayName":"QA f48d4ff562c4","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-29d3e4df-fd59-4d2f-beb0-72fefa738c15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-f48d4ff562c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3467daa5-ce1d-4e4f-bd1c-4c6b51419c7b","handle":"qa-f48d4ff562c4","displayName":"QA f48d4ff562c4","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.818591376Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ced8aa26-67af-4767-93e4-e3eab9768c3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ced8aa26-67af-4767-93e4-e3eab9768c3d
Content-Type: application/json

--- request body ---
{"handle":"qa-9e9441ef5b0e","displayName":"QA 9e9441ef5b0e","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-ced8aa26-67af-4767-93e4-e3eab9768c3d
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
Location: /v1/accounts/qa-9e9441ef5b0e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1ff0701-ec7b-42c1-a14b-f7fa84215623","handle":"qa-9e9441ef5b0e","displayName":"QA 9e9441ef5b0e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.853109591Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-6e445be3-802d-404e-957d-4ad5ceed0445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e445be3-802d-404e-957d-4ad5ceed0445
Content-Type: application/json

--- request body ---
{"handle":"qa-0031dd660cc5","displayName":"QA 0031dd660cc5","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e445be3-802d-404e-957d-4ad5ceed0445
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-0031dd660cc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f9c6d478-02db-4bc0-884c-6705b8c34374","handle":"qa-0031dd660cc5","displayName":"QA 0031dd660cc5","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.898209824Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ff05353d-7f02-4937-ac81-6ddd2c73c3a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff05353d-7f02-4937-ac81-6ddd2c73c3a6
Content-Type: application/json

--- request body ---
{"handle":"qa-f48d4ff562c4","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff05353d-7f02-4937-ac81-6ddd2c73c3a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3467daa5-ce1d-4e4f-bd1c-4c6b51419c7b"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1d490a4c-b1d2-4a48-89a4-9235b3ad85aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d490a4c-b1d2-4a48-89a4-9235b3ad85aa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9e9441ef5b0e","subject":"Private","message":"Just us"}

--- response: 201 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d490a4c-b1d2-4a48-89a4-9235b3ad85aa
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
Location: /v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_a93a283f-fa10-477f-bec0-22f06b94e290","subject":"Private","status":"open","region":"eu","participants":["qa-f48d4ff562c4","qa-9e9441ef5b0e"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:07.993105987Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-19f4636f-ea14-4777-a802-4933e2578b7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19f4636f-ea14-4777-a802-4933e2578b7d
Content-Type: application/json

--- request body ---
{"handle":"qa-0031dd660cc5","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-19f4636f-ea14-4777-a802-4933e2578b7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9c6d478-02db-4bc0-884c-6705b8c34374"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290
correlation: qa-d7691e8b-bb1c-4e4a-82dd-04691e84aee5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7691e8b-bb1c-4e4a-82dd-04691e84aee5
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7691e8b-bb1c-4e4a-82dd-04691e84aee5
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290","correlationId":"qa-d7691e8b-bb1c-4e4a-82dd-04691e84aee5"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290/messages
correlation: qa-72e31d0c-6362-4658-bc4b-df5285de89be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72e31d0c-6362-4658-bc4b-df5285de89be
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72e31d0c-6362-4658-bc4b-df5285de89be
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290/messages","correlationId":"qa-72e31d0c-6362-4658-bc4b-df5285de89be"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290/messages
correlation: qa-5119e8bb-3c8a-4ad2-ba84-d77d377bd179

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5119e8bb-3c8a-4ad2-ba84-d77d377bd179
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5119e8bb-3c8a-4ad2-ba84-d77d377bd179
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a93a283f-fa10-477f-bec0-22f06b94e290/messages","correlationId":"qa-5119e8bb-3c8a-4ad2-ba84-d77d377bd179"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56b1c53d-5c3b-4733-b353-84d7d345728f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56b1c53d-5c3b-4733-b353-84d7d345728f
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56b1c53d-5c3b-4733-b353-84d7d345728f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-baa45566-dc0e-4c96-a897-421344120a89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baa45566-dc0e-4c96-a897-421344120a89
Content-Type: application/json

--- request body ---
{"handle":"qa-0031dd660cc5","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-baa45566-dc0e-4c96-a897-421344120a89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-baa45566-dc0e-4c96-a897-421344120a89"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-43c76f2e-d71c-4f41-811c-c6258d6b9ed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43c76f2e-d71c-4f41-811c-c6258d6b9ed7
Content-Type: application/json

--- request body ---
{"handle":"qa-9e9441ef5b0e","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-43c76f2e-d71c-4f41-811c-c6258d6b9ed7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1ff0701-ec7b-42c1-a14b-f7fa84215623"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fc25867-c835-428f-8b8f-2aa5f6e88162

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fc25867-c835-428f-8b8f-2aa5f6e88162
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fc25867-c835-428f-8b8f-2aa5f6e88162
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0796b57e-1fa8-4f9a-85d3-3340ad860c19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0796b57e-1fa8-4f9a-85d3-3340ad860c19
Content-Type: application/json

--- request body ---
{"handle":"qa-9e9441ef5b0e","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0796b57e-1fa8-4f9a-85d3-3340ad860c19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0796b57e-1fa8-4f9a-85d3-3340ad860c19"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7411c84-360d-4c90-ab69-ba84f4e8b154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7411c84-360d-4c90-ab69-ba84f4e8b154
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7411c84-360d-4c90-ab69-ba84f4e8b154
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-8fac24a7-59dd-4640-a87a-20c8f1d6bca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fac24a7-59dd-4640-a87a-20c8f1d6bca5
Content-Type: application/json

--- request body ---
{"handle":"qa-f48d4ff562c4","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fac24a7-59dd-4640-a87a-20c8f1d6bca5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8fac24a7-59dd-4640-a87a-20c8f1d6bca5"}
```
