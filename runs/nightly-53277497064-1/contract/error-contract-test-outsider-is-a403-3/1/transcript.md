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
| 1 | `POST /v1/accounts` | 201 | 437 | `qa-db016c92-b10a-472e-a097-eda790e48bbb` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-1db84ddc-256f-47ad-ab66-1ed7b9fd2db3` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-b24fa3e9-cd34-49a0-9831-ff1714c3156c` |
| 4 | `POST /v1/auth/token` | 200 | 13 | `qa-d2009ce0-acf0-41a5-bf79-a44eb3081150` |
| 5 | `POST /v1/conversations` | 201 | 63 | `qa-e2694e14-3cfd-4bc9-b6d6-238f194b4e19` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-e8587e4a-8b80-4230-98a3-721487af51aa` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 16 | `qa-2398752e-e462-4eba-a862-a6a357aabec8` |
| 8 | `DELETE /v1/accounts/me` | 204 | 41 | `qa-aeb8310a-7a98-454e-af98-c62d8b14b751` |
| 9 | `POST /v1/auth/token` | 401 | 24 | `qa-8c0a425d-fd08-44be-ad07-365aa9211bc6` |
| 10 | `POST /v1/auth/token` | 200 | 45 | `qa-a350c39b-9595-41fe-8915-49cd2447eca6` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-ec0d5d32-cbb6-4a2b-b587-3c80444c64ba` |
| 12 | `POST /v1/auth/token` | 401 | 15 | `qa-096d5882-093d-416e-bd43-45e5a6be2e3c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-7954a480-f3b0-4dab-98d6-c87e4d701e56` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-fa6759b2-ea71-4c94-b10b-384da5284803` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-db016c92-b10a-472e-a097-eda790e48bbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db016c92-b10a-472e-a097-eda790e48bbb
Content-Type: application/json

--- request body ---
{"handle":"qa-c8df4f7cd4b9","displayName":"QA c8df4f7cd4b9","password":"****","region":"eu"}

--- response: 201 in 437 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-db016c92-b10a-472e-a097-eda790e48bbb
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
Location: /v1/accounts/qa-c8df4f7cd4b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4fd858f6-f0b5-40f4-b5f9-18d2efc2260f","handle":"qa-c8df4f7cd4b9","displayName":"QA c8df4f7cd4b9","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.774912898Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1db84ddc-256f-47ad-ab66-1ed7b9fd2db3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1db84ddc-256f-47ad-ab66-1ed7b9fd2db3
Content-Type: application/json

--- request body ---
{"handle":"qa-7ef43081d22c","displayName":"QA 7ef43081d22c","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-1db84ddc-256f-47ad-ab66-1ed7b9fd2db3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-7ef43081d22c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ea29744-7b64-489d-8b8d-1fd37d456a3b","handle":"qa-7ef43081d22c","displayName":"QA 7ef43081d22c","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.184904131Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-b24fa3e9-cd34-49a0-9831-ff1714c3156c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b24fa3e9-cd34-49a0-9831-ff1714c3156c
Content-Type: application/json

--- request body ---
{"handle":"qa-6815b50ca729","displayName":"QA 6815b50ca729","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b24fa3e9-cd34-49a0-9831-ff1714c3156c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-6815b50ca729
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d07fd41-b768-49de-825c-5beafc982db6","handle":"qa-6815b50ca729","displayName":"QA 6815b50ca729","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.240791902Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d2009ce0-acf0-41a5-bf79-a44eb3081150

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2009ce0-acf0-41a5-bf79-a44eb3081150
Content-Type: application/json

--- request body ---
{"handle":"qa-c8df4f7cd4b9","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2009ce0-acf0-41a5-bf79-a44eb3081150
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4fd858f6-f0b5-40f4-b5f9-18d2efc2260f"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e2694e14-3cfd-4bc9-b6d6-238f194b4e19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2694e14-3cfd-4bc9-b6d6-238f194b4e19
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7ef43081d22c","subject":"Error contract","message":"Hi"}

--- response: 201 in 63 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2694e14-3cfd-4bc9-b6d6-238f194b4e19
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
Location: /v1/conversations/cnv_54d654cd-2e96-44d2-8ac0-e8bd82d543d8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_54d654cd-2e96-44d2-8ac0-e8bd82d543d8","subject":"Error contract","status":"open","region":"eu","participants":["qa-c8df4f7cd4b9","qa-7ef43081d22c"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.336308244Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e8587e4a-8b80-4230-98a3-721487af51aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8587e4a-8b80-4230-98a3-721487af51aa
Content-Type: application/json

--- request body ---
{"handle":"qa-6815b50ca729","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8587e4a-8b80-4230-98a3-721487af51aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d07fd41-b768-49de-825c-5beafc982db6"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_54d654cd-2e96-44d2-8ac0-e8bd82d543d8/read
correlation: qa-2398752e-e462-4eba-a862-a6a357aabec8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2398752e-e462-4eba-a862-a6a357aabec8
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2398752e-e462-4eba-a862-a6a357aabec8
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_54d654cd-2e96-44d2-8ac0-e8bd82d543d8/read","correlationId":"qa-2398752e-e462-4eba-a862-a6a357aabec8"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aeb8310a-7a98-454e-af98-c62d8b14b751

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aeb8310a-7a98-454e-af98-c62d8b14b751
Content-Type: application/json

--- response: 204 in 41 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aeb8310a-7a98-454e-af98-c62d8b14b751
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
correlation: qa-8c0a425d-fd08-44be-ad07-365aa9211bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c0a425d-fd08-44be-ad07-365aa9211bc6
Content-Type: application/json

--- request body ---
{"handle":"qa-6815b50ca729","password":"****"}

--- response: 401 in 24 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c0a425d-fd08-44be-ad07-365aa9211bc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c0a425d-fd08-44be-ad07-365aa9211bc6"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a350c39b-9595-41fe-8915-49cd2447eca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a350c39b-9595-41fe-8915-49cd2447eca6
Content-Type: application/json

--- request body ---
{"handle":"qa-7ef43081d22c","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a350c39b-9595-41fe-8915-49cd2447eca6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ea29744-7b64-489d-8b8d-1fd37d456a3b"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec0d5d32-cbb6-4a2b-b587-3c80444c64ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec0d5d32-cbb6-4a2b-b587-3c80444c64ba
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec0d5d32-cbb6-4a2b-b587-3c80444c64ba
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
correlation: qa-096d5882-093d-416e-bd43-45e5a6be2e3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-096d5882-093d-416e-bd43-45e5a6be2e3c
Content-Type: application/json

--- request body ---
{"handle":"qa-7ef43081d22c","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-096d5882-093d-416e-bd43-45e5a6be2e3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-096d5882-093d-416e-bd43-45e5a6be2e3c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7954a480-f3b0-4dab-98d6-c87e4d701e56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7954a480-f3b0-4dab-98d6-c87e4d701e56
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7954a480-f3b0-4dab-98d6-c87e4d701e56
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
correlation: qa-fa6759b2-ea71-4c94-b10b-384da5284803

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa6759b2-ea71-4c94-b10b-384da5284803
Content-Type: application/json

--- request body ---
{"handle":"qa-c8df4f7cd4b9","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa6759b2-ea71-4c94-b10b-384da5284803
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa6759b2-ea71-4c94-b10b-384da5284803"}
```
