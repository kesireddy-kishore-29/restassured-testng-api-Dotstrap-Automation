# Transcript: With no credits left, starting a conversation is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#startingAConversationWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-279eba69-b6f6-4cc6-9642-1c360a049342` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-7784cde2-503d-4005-917d-221b3ac35066` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-bcf90b66-cb58-4fc1-88a5-5968830cc897` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-66145e09-2213-4faa-9da6-2052d34ede5f` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-889cb054-962f-4584-9d12-307d2b8842bd` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-45008702-ce48-4547-82e3-3a87ede5c706` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-2dcfdb8a-9dcd-4cc0-ac82-1b95882a232d` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 27 | `qa-5fc3e173-cdd3-4a7f-9620-74b21be64d63` |
| 9 | `GET /v1/credits/balance` | 200 | 29 | `qa-0ac145d1-4db4-4ced-968f-c91301a8c11c` |
| 10 | `POST /v1/conversations` | 402 | 25 | `qa-c5bf484d-6c24-40b4-913e-11a1381d2c87` |
| 11 | `GET /v1/credits/ledger` | 200 | 23 | `qa-bc30ca3d-8466-45eb-adec-1def1c41053b` |
| 12 | `POST /v1/auth/token` | 200 | 28 | `qa-2b1330db-fda1-453e-bec5-aebea225b2aa` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-07f2315b-d8e0-4f5b-8a0e-63c541690414` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-c64da0f1-1f6f-4554-b43a-a3c9eb0a1cda` |
| 15 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-25aa115b-099e-471e-a302-82ea27c826c7` |
| 16 | `POST /v1/auth/token` | 401 | 23 | `qa-715527cc-5aed-469e-ad07-6319617c7121` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-279eba69-b6f6-4cc6-9642-1c360a049342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-279eba69-b6f6-4cc6-9642-1c360a049342
Content-Type: application/json

--- request body ---
{"handle":"qa-060bda8179c4","displayName":"QA 060bda8179c4","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-279eba69-b6f6-4cc6-9642-1c360a049342
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Location: /v1/accounts/qa-060bda8179c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e9e6f1ac-1926-41e2-b84b-726380e08732","handle":"qa-060bda8179c4","displayName":"QA 060bda8179c4","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.740061926Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7784cde2-503d-4005-917d-221b3ac35066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7784cde2-503d-4005-917d-221b3ac35066
Content-Type: application/json

--- request body ---
{"handle":"qa-7e0f06d0b9d0","displayName":"QA 7e0f06d0b9d0","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7784cde2-503d-4005-917d-221b3ac35066
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-7e0f06d0b9d0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6bb36ac-53ff-435f-a38e-21709a2878e5","handle":"qa-7e0f06d0b9d0","displayName":"QA 7e0f06d0b9d0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.794652148Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bcf90b66-cb58-4fc1-88a5-5968830cc897

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf90b66-cb58-4fc1-88a5-5968830cc897
Content-Type: application/json

--- request body ---
{"handle":"qa-060bda8179c4","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcf90b66-cb58-4fc1-88a5-5968830cc897
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e9e6f1ac-1926-41e2-b84b-726380e08732"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-66145e09-2213-4faa-9da6-2052d34ede5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66145e09-2213-4faa-9da6-2052d34ede5f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7e0f06d0b9d0","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-66145e09-2213-4faa-9da6-2052d34ede5f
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
Location: /v1/conversations/cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7","subject":"Error contract","status":"open","region":"eu","participants":["qa-060bda8179c4","qa-7e0f06d0b9d0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.906444010Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7/messages
correlation: qa-889cb054-962f-4584-9d12-307d2b8842bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-889cb054-962f-4584-9d12-307d2b8842bd
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-889cb054-962f-4584-9d12-307d2b8842bd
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
Content-Length: 192

{"id":"msg_36b91810-cdcf-4ee3-98dd-c42e7edf854b","conversationId":"cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7","sender":"qa-060bda8179c4","body":"2","createdAt":"2026-12-31T09:35:26.936758016Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7/messages
correlation: qa-45008702-ce48-4547-82e3-3a87ede5c706

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45008702-ce48-4547-82e3-3a87ede5c706
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-45008702-ce48-4547-82e3-3a87ede5c706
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
Content-Length: 192

{"id":"msg_bf3b9fb5-966c-4184-abab-e498b8252bbd","conversationId":"cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7","sender":"qa-060bda8179c4","body":"3","createdAt":"2026-12-31T09:35:26.995263185Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7/messages
correlation: qa-2dcfdb8a-9dcd-4cc0-ac82-1b95882a232d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dcfdb8a-9dcd-4cc0-ac82-1b95882a232d
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dcfdb8a-9dcd-4cc0-ac82-1b95882a232d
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
Content-Length: 192

{"id":"msg_62465125-5db0-4295-8a19-b1cc8bf151d5","conversationId":"cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7","sender":"qa-060bda8179c4","body":"4","createdAt":"2026-12-31T09:35:27.039060540Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7/messages
correlation: qa-5fc3e173-cdd3-4a7f-9620-74b21be64d63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fc3e173-cdd3-4a7f-9620-74b21be64d63
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fc3e173-cdd3-4a7f-9620-74b21be64d63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 192

{"id":"msg_3e81f8ab-590b-4a90-9599-ede658006b2e","conversationId":"cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7","sender":"qa-060bda8179c4","body":"5","createdAt":"2026-12-31T09:35:27.076862133Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-0ac145d1-4db4-4ced-968f-c91301a8c11c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ac145d1-4db4-4ced-968f-c91301a8c11c
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ac145d1-4db4-4ced-968f-c91301a8c11c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":0,"currency":"credits","accountId":"acc_e9e6f1ac-1926-41e2-b84b-726380e08732"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-c5bf484d-6c24-40b4-913e-11a1381d2c87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5bf484d-6c24-40b4-913e-11a1381d2c87
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7e0f06d0b9d0","subject":"One more","message":"Hi"}

--- response: 402 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5bf484d-6c24-40b4-913e-11a1381d2c87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 270

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-c5bf484d-6c24-40b4-913e-11a1381d2c87"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-bc30ca3d-8466-45eb-adec-1def1c41053b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc30ca3d-8466-45eb-adec-1def1c41053b
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc30ca3d-8466-45eb-adec-1def1c41053b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_359a0ca2-30ca-4bea-9584-c0ff3e625fb5","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:26.740073618Z"},{"id":"led_60e15588-0b54-4223-b9d0-b55ecf8d154b","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_414e7958-65f8-413e-aaed-3ccc4f24bad7","createdAt":"2026-12-31T09:35:26.906430194Z"},{"id":"led_bfcc3813-ad9f-49f1-b62d-530237b9378c","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_36b91810-cdcf-4ee3-98dd-c42e7edf854b","createdAt":"2026-12-31T09:35:26.936743509Z"},{"id":"led_5d4e3927-f58c-436f-922e-84fca9dfed64","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_bf3b9fb5-966c-4184-abab-e498b8252bbd","createdAt":"2026-12-31T09:35:26.995253096Z"},{"id":"led_fc738cc0-792e-401f-84dd-6da40c04b59f","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_62465125-5db0-4295-8a19-b1cc8bf151d5","createdAt":"2026-12-31T09:35:27.039045902Z"},{"id":"led_89f18bf5-ae11-417f-af42-2056f7383810","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_3e81f8ab-590b-4a90-9599-ede658006b2e","createdAt":"2026-12-31T09:35:27.076848327Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-2b1330db-fda1-453e-bec5-aebea225b2aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b1330db-fda1-453e-bec5-aebea225b2aa
Content-Type: application/json

--- request body ---
{"handle":"qa-7e0f06d0b9d0","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b1330db-fda1-453e-bec5-aebea225b2aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6bb36ac-53ff-435f-a38e-21709a2878e5"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07f2315b-d8e0-4f5b-8a0e-63c541690414

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f2315b-d8e0-4f5b-8a0e-63c541690414
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07f2315b-d8e0-4f5b-8a0e-63c541690414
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
correlation: qa-c64da0f1-1f6f-4554-b43a-a3c9eb0a1cda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c64da0f1-1f6f-4554-b43a-a3c9eb0a1cda
Content-Type: application/json

--- request body ---
{"handle":"qa-7e0f06d0b9d0","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c64da0f1-1f6f-4554-b43a-a3c9eb0a1cda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c64da0f1-1f6f-4554-b43a-a3c9eb0a1cda"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-25aa115b-099e-471e-a302-82ea27c826c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25aa115b-099e-471e-a302-82ea27c826c7
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-25aa115b-099e-471e-a302-82ea27c826c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 9
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-715527cc-5aed-469e-ad07-6319617c7121

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-715527cc-5aed-469e-ad07-6319617c7121
Content-Type: application/json

--- request body ---
{"handle":"qa-060bda8179c4","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-715527cc-5aed-469e-ad07-6319617c7121
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-715527cc-5aed-469e-ad07-6319617c7121"}
```
