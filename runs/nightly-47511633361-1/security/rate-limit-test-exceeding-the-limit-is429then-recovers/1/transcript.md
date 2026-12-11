# Transcript: Past the limit: 429 with Retry-After, then recovery

| | |
|---|---|
| Test | `com.qaautomation.tests.security.RateLimitTest#exceedingTheLimitIs429ThenRecovers` |
| Features | FEAT-RATE-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 83 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 424 | `qa-cd8087b1-6c09-49c5-9272-76340f5dccc7` |
| 2 | `POST /v1/auth/token` | 200 | 139 | `qa-7d81866a-6517-4e04-88c5-a8a60865d610` |
| 3 | `GET /v1/accounts/me` | 200 | 57 | `qa-8cf593d6-bb02-481d-bf51-45a461d0debf` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-78505ee2-e2da-45f7-bfd5-d8953032ae51` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-65e6b662-7922-466b-b867-7ba59d9bff5a` |
| 6 | `GET /v1/accounts/me` | 200 | 19 | `qa-2a19e050-fc00-4be9-b790-5e139f693387` |
| 7 | `GET /v1/accounts/me` | 200 | 11 | `qa-835cf88b-74e0-4e6d-84ef-c8cd06ceee1c` |
| 8 | `GET /v1/accounts/me` | 200 | 9 | `qa-b73a5644-3c5d-4860-bda2-f570dc7d9488` |
| 9 | `GET /v1/accounts/me` | 200 | 10 | `qa-d1137002-966c-410d-a130-120c334cf4f7` |
| 10 | `GET /v1/accounts/me` | 200 | 10 | `qa-75f35fd0-d3d7-4bb0-a421-71a0390506a4` |
| 11 | `GET /v1/accounts/me` | 200 | 7 | `qa-657ea7d0-bba8-4581-9752-516c639aaa2d` |
| 12 | `GET /v1/accounts/me` | 200 | 11 | `qa-e6e35773-3115-4400-8ffd-76d8490e83d7` |
| 13 | `GET /v1/accounts/me` | 200 | 11 | `qa-71424cff-0305-4072-97b2-84b61e2cc009` |
| 14 | `GET /v1/accounts/me` | 200 | 12 | `qa-a4e55158-0236-44f8-b005-799a88a88689` |
| 15 | `GET /v1/accounts/me` | 200 | 11 | `qa-fdc41c0e-361c-4414-9ef8-2259fb83f816` |
| 16 | `GET /v1/accounts/me` | 200 | 14 | `qa-6438b7d5-5a88-42c9-a877-1b63fd460bae` |
| 17 | `GET /v1/accounts/me` | 200 | 11 | `qa-6842a094-b82f-4bd7-b533-49dbb7838cfc` |
| 18 | `GET /v1/accounts/me` | 200 | 11 | `qa-29fef429-c3b4-4282-abd6-4c675b34e177` |
| 19 | `GET /v1/accounts/me` | 200 | 11 | `qa-8320acac-5bb4-4a3e-9a2b-009ce2af5dfa` |
| 20 | `GET /v1/accounts/me` | 200 | 31 | `qa-30e326a1-c081-4229-b07f-744e49fb9433` |
| 21 | `GET /v1/accounts/me` | 200 | 12 | `qa-eebbfe7e-4aab-453e-8176-cb155b3218ff` |
| 22 | `GET /v1/accounts/me` | 200 | 15 | `qa-8f202a0a-9776-4786-9458-6f62e38d3f3d` |
| 23 | `GET /v1/accounts/me` | 200 | 10 | `qa-c2c76257-ec94-4583-abeb-b4065a27cd8b` |
| 24 | `GET /v1/accounts/me` | 200 | 9 | `qa-47be14a8-c36a-4cff-bb3a-8d23b409d1fb` |
| 25 | `GET /v1/accounts/me` | 200 | 7 | `qa-8b355590-3736-4845-9f51-4601ba5876e7` |
| 26 | `GET /v1/accounts/me` | 200 | 15 | `qa-990c2be1-00c9-4f14-9330-c8e1c71834ee` |
| 27 | `GET /v1/accounts/me` | 200 | 22 | `qa-8345c512-a7e0-404a-9182-45476dd13ca4` |
| 28 | `GET /v1/accounts/me` | 200 | 11 | `qa-16bfe322-386a-4e52-a5c8-374597826e6a` |
| 29 | `GET /v1/accounts/me` | 200 | 14 | `qa-0daffe48-5092-4875-9c44-763dbfea187f` |
| 30 | `GET /v1/accounts/me` | 200 | 8 | `qa-a40d34c2-6c05-48c5-8971-6e4f1113763d` |
| 31 | `GET /v1/accounts/me` | 200 | 11 | `qa-792edfb2-4926-4042-9f0a-bca555c8b34b` |
| 32 | `GET /v1/accounts/me` | 200 | 13 | `qa-f223f915-e6ba-4a2c-aa40-77561b37dd10` |
| 33 | `GET /v1/accounts/me` | 200 | 11 | `qa-5b2cd4f0-01a5-4a4d-a842-36e44f67ae41` |
| 34 | `GET /v1/accounts/me` | 200 | 9 | `qa-9ea75576-9125-4394-afd9-8d42a03b20b1` |
| 35 | `GET /v1/accounts/me` | 200 | 15 | `qa-67728411-6b52-4216-ac27-e4c0b9af9d52` |
| 36 | `GET /v1/accounts/me` | 200 | 10 | `qa-f6c265ea-a3e6-48b8-9ce8-c1a61414e425` |
| 37 | `GET /v1/accounts/me` | 200 | 6 | `qa-7ed03a50-d1af-46de-8efc-2ec3eb4c75b2` |
| 38 | `GET /v1/accounts/me` | 200 | 6 | `qa-c817c7bb-5b44-40a5-b0cd-47682cab0577` |
| 39 | `GET /v1/accounts/me` | 200 | 6 | `qa-e2521370-e249-4a3e-bc94-b29bfee0cfd0` |
| 40 | `GET /v1/accounts/me` | 200 | 17 | `qa-d725b58d-2870-4530-8add-fb6bbe644ba7` |
| 41 | `GET /v1/accounts/me` | 200 | 9 | `qa-bae19d96-93ff-4148-a002-7697a8ce9e34` |
| 42 | `GET /v1/accounts/me` | 200 | 9 | `qa-5a53c3fb-3636-48a8-882c-d51eaa5c11b5` |
| 43 | `GET /v1/accounts/me` | 200 | 6 | `qa-020a2f12-0b4f-456c-9ba5-696c71822b6c` |
| 44 | `GET /v1/accounts/me` | 200 | 5 | `qa-2785ff26-1008-420e-a0f7-0e6f9f3fa10a` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-b9958b0e-09af-47c8-9675-3bd6962a2108` |
| 46 | `GET /v1/accounts/me` | 200 | 6 | `qa-eb920596-b8ec-4b6b-bea7-2f61bcea5672` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-140a7ea5-aba8-4e58-b8d0-59411d9035a5` |
| 48 | `GET /v1/accounts/me` | 200 | 8 | `qa-b0b67333-7696-40a1-af7e-365216106e23` |
| 49 | `GET /v1/accounts/me` | 200 | 7 | `qa-659680d2-0e54-426b-baca-16f14b63c6ca` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-aeb0e41c-6333-4658-ac0d-b68b1fa14ce2` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-31dfc3ae-e5b4-4613-8350-0a9f70096d57` |
| 52 | `GET /v1/accounts/me` | 200 | 6 | `qa-aa83ef1e-3690-4591-b126-81740c3aff3f` |
| 53 | `GET /v1/accounts/me` | 200 | 16 | `qa-345a1b73-6564-4fb4-b413-fc48f3edef9f` |
| 54 | `GET /v1/accounts/me` | 200 | 6 | `qa-52f93053-dd0b-4be8-b7bd-6e3ba2c1d562` |
| 55 | `GET /v1/accounts/me` | 200 | 6 | `qa-9e71f5ba-952a-41d3-971e-82095d763158` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-27bb88f8-4585-4145-9870-2307a7726983` |
| 57 | `GET /v1/accounts/me` | 200 | 5 | `qa-9d705ee6-7061-499e-93be-feea937af1cf` |
| 58 | `GET /v1/accounts/me` | 200 | 9 | `qa-6b05b6ee-3a04-4350-9ea7-dd9c6116ef69` |
| 59 | `GET /v1/accounts/me` | 200 | 7 | `qa-3e8e481b-2d40-4211-87cf-c296552c4e22` |
| 60 | `GET /v1/accounts/me` | 200 | 9 | `qa-d0f58491-afd5-4005-93f2-b73268e12377` |
| 61 | `GET /v1/accounts/me` | 200 | 7 | `qa-cd21425e-f803-4e83-bd49-78d805c292a0` |
| 62 | `GET /v1/accounts/me` | 200 | 5 | `qa-99d3c832-8d09-4e29-94ac-a253f83547d0` |
| 63 | `GET /v1/accounts/me` | 429 | 15 | `qa-1dd80a27-6656-439f-88e7-b5b8d9912fcd` |
| 64 | `GET /v1/accounts/me` | 429 | 7 | `qa-315f3a9d-842c-4402-8b8b-f6c14947c00c` |
| 65 | `GET /v1/accounts/me` | 429 | 6 | `qa-86467ab0-262d-421e-987e-026a0bb4537c` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-c6053446-887a-4ca7-af6a-4744edb6ae84` |
| 67 | `GET /v1/accounts/me` | 429 | 5 | `qa-b27439e1-50db-4e35-af39-a0dcf9d13d91` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-6284e0bf-fe97-400e-9429-bdf73623da0c` |
| 69 | `GET /v1/accounts/me` | 429 | 5 | `qa-e986f390-fed0-43aa-8b89-88fd46a22d4f` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-9b15bee7-872d-44fa-813c-6e33775832f2` |
| 71 | `GET /v1/accounts/me` | 429 | 4 | `qa-f4bec7a5-2e37-4eec-9184-38e449a4c2d3` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-fc03a312-f975-465b-a785-8341ca7e76fd` |
| 73 | `GET /v1/accounts/me` | 429 | 4 | `qa-c49d678f-5e21-43e0-9ca5-124067a33a21` |
| 74 | `GET /v1/accounts/me` | 429 | 5 | `qa-a90d3fec-6085-492f-95be-3d5838d4715b` |
| 75 | `GET /v1/accounts/me` | 429 | 5 | `qa-e2e47bf9-c93e-4278-83cf-e2829150b2f2` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-2c51ad95-5ae1-43c2-a79c-9763053f55f9` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-e7b3f6ee-86f4-4244-8947-e88c69a94966` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-3f257d6c-c18e-453e-9e82-d86899417d15` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-93651973-22e4-44ae-badf-4c6b908dfa04` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-d75d1bc6-e88d-4b3a-a6d4-7b1ec602f8c8` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-a921ad72-cd1e-4a3e-8607-d59116835366` |
| 82 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-d34810e2-0e35-4ea4-8cc2-8954f37dd434` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-19684a11-e717-4660-9be1-dc457f757f6e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd8087b1-6c09-49c5-9272-76340f5dccc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd8087b1-6c09-49c5-9272-76340f5dccc7
Content-Type: application/json

--- request body ---
{"handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","password":"****","region":"eu"}

--- response: 201 in 424 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd8087b1-6c09-49c5-9272-76340f5dccc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-3f58462fba97
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7d81866a-6517-4e04-88c5-a8a60865d610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d81866a-6517-4e04-88c5-a8a60865d610
Content-Type: application/json

--- request body ---
{"handle":"qa-3f58462fba97","password":"****"}

--- response: 200 in 139 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d81866a-6517-4e04-88c5-a8a60865d610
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8cf593d6-bb02-481d-bf51-45a461d0debf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cf593d6-bb02-481d-bf51-45a461d0debf
Content-Type: application/json

--- response: 200 in 57 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cf593d6-bb02-481d-bf51-45a461d0debf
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-78505ee2-e2da-45f7-bfd5-d8953032ae51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78505ee2-e2da-45f7-bfd5-d8953032ae51
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-78505ee2-e2da-45f7-bfd5-d8953032ae51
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-65e6b662-7922-466b-b867-7ba59d9bff5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65e6b662-7922-466b-b867-7ba59d9bff5a
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-65e6b662-7922-466b-b867-7ba59d9bff5a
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a19e050-fc00-4be9-b790-5e139f693387

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a19e050-fc00-4be9-b790-5e139f693387
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a19e050-fc00-4be9-b790-5e139f693387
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-835cf88b-74e0-4e6d-84ef-c8cd06ceee1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-835cf88b-74e0-4e6d-84ef-c8cd06ceee1c
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-835cf88b-74e0-4e6d-84ef-c8cd06ceee1c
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-b73a5644-3c5d-4860-bda2-f570dc7d9488

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b73a5644-3c5d-4860-bda2-f570dc7d9488
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b73a5644-3c5d-4860-bda2-f570dc7d9488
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1137002-966c-410d-a130-120c334cf4f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1137002-966c-410d-a130-120c334cf4f7
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1137002-966c-410d-a130-120c334cf4f7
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-75f35fd0-d3d7-4bb0-a421-71a0390506a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f35fd0-d3d7-4bb0-a421-71a0390506a4
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-75f35fd0-d3d7-4bb0-a421-71a0390506a4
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-657ea7d0-bba8-4581-9752-516c639aaa2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-657ea7d0-bba8-4581-9752-516c639aaa2d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-657ea7d0-bba8-4581-9752-516c639aaa2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-e6e35773-3115-4400-8ffd-76d8490e83d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6e35773-3115-4400-8ffd-76d8490e83d7
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6e35773-3115-4400-8ffd-76d8490e83d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-71424cff-0305-4072-97b2-84b61e2cc009

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71424cff-0305-4072-97b2-84b61e2cc009
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-71424cff-0305-4072-97b2-84b61e2cc009
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-a4e55158-0236-44f8-b005-799a88a88689

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4e55158-0236-44f8-b005-799a88a88689
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4e55158-0236-44f8-b005-799a88a88689
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdc41c0e-361c-4414-9ef8-2259fb83f816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdc41c0e-361c-4414-9ef8-2259fb83f816
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdc41c0e-361c-4414-9ef8-2259fb83f816
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 47
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-6438b7d5-5a88-42c9-a877-1b63fd460bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6438b7d5-5a88-42c9-a877-1b63fd460bae
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6438b7d5-5a88-42c9-a877-1b63fd460bae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 46
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-6842a094-b82f-4bd7-b533-49dbb7838cfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6842a094-b82f-4bd7-b533-49dbb7838cfc
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6842a094-b82f-4bd7-b533-49dbb7838cfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 45
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-29fef429-c3b4-4282-abd6-4c675b34e177

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29fef429-c3b4-4282-abd6-4c675b34e177
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-29fef429-c3b4-4282-abd6-4c675b34e177
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 44
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-8320acac-5bb4-4a3e-9a2b-009ce2af5dfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8320acac-5bb4-4a3e-9a2b-009ce2af5dfa
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8320acac-5bb4-4a3e-9a2b-009ce2af5dfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 43
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-30e326a1-c081-4229-b07f-744e49fb9433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30e326a1-c081-4229-b07f-744e49fb9433
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-30e326a1-c081-4229-b07f-744e49fb9433
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 42
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-eebbfe7e-4aab-453e-8176-cb155b3218ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eebbfe7e-4aab-453e-8176-cb155b3218ff
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-eebbfe7e-4aab-453e-8176-cb155b3218ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 41
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f202a0a-9776-4786-9458-6f62e38d3f3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f202a0a-9776-4786-9458-6f62e38d3f3d
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f202a0a-9776-4786-9458-6f62e38d3f3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 40
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2c76257-ec94-4583-abeb-b4065a27cd8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2c76257-ec94-4583-abeb-b4065a27cd8b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2c76257-ec94-4583-abeb-b4065a27cd8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 39
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-47be14a8-c36a-4cff-bb3a-8d23b409d1fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47be14a8-c36a-4cff-bb3a-8d23b409d1fb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-47be14a8-c36a-4cff-bb3a-8d23b409d1fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 38
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-8b355590-3736-4845-9f51-4601ba5876e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b355590-3736-4845-9f51-4601ba5876e7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b355590-3736-4845-9f51-4601ba5876e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 37
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-990c2be1-00c9-4f14-9330-c8e1c71834ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-990c2be1-00c9-4f14-9330-c8e1c71834ee
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-990c2be1-00c9-4f14-9330-c8e1c71834ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 36
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-8345c512-a7e0-404a-9182-45476dd13ca4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8345c512-a7e0-404a-9182-45476dd13ca4
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-8345c512-a7e0-404a-9182-45476dd13ca4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 35
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-16bfe322-386a-4e52-a5c8-374597826e6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16bfe322-386a-4e52-a5c8-374597826e6a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-16bfe322-386a-4e52-a5c8-374597826e6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 34
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-0daffe48-5092-4875-9c44-763dbfea187f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0daffe48-5092-4875-9c44-763dbfea187f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0daffe48-5092-4875-9c44-763dbfea187f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 33
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-a40d34c2-6c05-48c5-8971-6e4f1113763d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a40d34c2-6c05-48c5-8971-6e4f1113763d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a40d34c2-6c05-48c5-8971-6e4f1113763d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 32
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-792edfb2-4926-4042-9f0a-bca555c8b34b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-792edfb2-4926-4042-9f0a-bca555c8b34b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-792edfb2-4926-4042-9f0a-bca555c8b34b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 31
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-f223f915-e6ba-4a2c-aa40-77561b37dd10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f223f915-e6ba-4a2c-aa40-77561b37dd10
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f223f915-e6ba-4a2c-aa40-77561b37dd10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 30
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-5b2cd4f0-01a5-4a4d-a842-36e44f67ae41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b2cd4f0-01a5-4a4d-a842-36e44f67ae41
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b2cd4f0-01a5-4a4d-a842-36e44f67ae41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 29
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ea75576-9125-4394-afd9-8d42a03b20b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ea75576-9125-4394-afd9-8d42a03b20b1
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ea75576-9125-4394-afd9-8d42a03b20b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 28
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-67728411-6b52-4216-ac27-e4c0b9af9d52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67728411-6b52-4216-ac27-e4c0b9af9d52
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-67728411-6b52-4216-ac27-e4c0b9af9d52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 27
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-f6c265ea-a3e6-48b8-9ce8-c1a61414e425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6c265ea-a3e6-48b8-9ce8-c1a61414e425
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6c265ea-a3e6-48b8-9ce8-c1a61414e425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 26
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ed03a50-d1af-46de-8efc-2ec3eb4c75b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed03a50-d1af-46de-8efc-2ec3eb4c75b2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ed03a50-d1af-46de-8efc-2ec3eb4c75b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 25
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-c817c7bb-5b44-40a5-b0cd-47682cab0577

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c817c7bb-5b44-40a5-b0cd-47682cab0577
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c817c7bb-5b44-40a5-b0cd-47682cab0577
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 24
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2521370-e249-4a3e-bc94-b29bfee0cfd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2521370-e249-4a3e-bc94-b29bfee0cfd0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2521370-e249-4a3e-bc94-b29bfee0cfd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 23
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-d725b58d-2870-4530-8add-fb6bbe644ba7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d725b58d-2870-4530-8add-fb6bbe644ba7
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d725b58d-2870-4530-8add-fb6bbe644ba7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 22
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-bae19d96-93ff-4148-a002-7697a8ce9e34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bae19d96-93ff-4148-a002-7697a8ce9e34
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bae19d96-93ff-4148-a002-7697a8ce9e34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 21
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-5a53c3fb-3636-48a8-882c-d51eaa5c11b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a53c3fb-3636-48a8-882c-d51eaa5c11b5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a53c3fb-3636-48a8-882c-d51eaa5c11b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 20
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-020a2f12-0b4f-456c-9ba5-696c71822b6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-020a2f12-0b4f-456c-9ba5-696c71822b6c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-020a2f12-0b4f-456c-9ba5-696c71822b6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 19
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-2785ff26-1008-420e-a0f7-0e6f9f3fa10a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2785ff26-1008-420e-a0f7-0e6f9f3fa10a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2785ff26-1008-420e-a0f7-0e6f9f3fa10a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 18
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-b9958b0e-09af-47c8-9675-3bd6962a2108

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9958b0e-09af-47c8-9675-3bd6962a2108
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9958b0e-09af-47c8-9675-3bd6962a2108
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 17
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-eb920596-b8ec-4b6b-bea7-2f61bcea5672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb920596-b8ec-4b6b-bea7-2f61bcea5672
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb920596-b8ec-4b6b-bea7-2f61bcea5672
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 16
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-140a7ea5-aba8-4e58-b8d0-59411d9035a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-140a7ea5-aba8-4e58-b8d0-59411d9035a5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-140a7ea5-aba8-4e58-b8d0-59411d9035a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-b0b67333-7696-40a1-af7e-365216106e23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0b67333-7696-40a1-af7e-365216106e23
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0b67333-7696-40a1-af7e-365216106e23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-659680d2-0e54-426b-baca-16f14b63c6ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-659680d2-0e54-426b-baca-16f14b63c6ca
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-659680d2-0e54-426b-baca-16f14b63c6ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-aeb0e41c-6333-4658-ac0d-b68b1fa14ce2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aeb0e41c-6333-4658-ac0d-b68b1fa14ce2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-aeb0e41c-6333-4658-ac0d-b68b1fa14ce2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-31dfc3ae-e5b4-4613-8350-0a9f70096d57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31dfc3ae-e5b4-4613-8350-0a9f70096d57
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-31dfc3ae-e5b4-4613-8350-0a9f70096d57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa83ef1e-3690-4591-b126-81740c3aff3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa83ef1e-3690-4591-b126-81740c3aff3f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa83ef1e-3690-4591-b126-81740c3aff3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-345a1b73-6564-4fb4-b413-fc48f3edef9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-345a1b73-6564-4fb4-b413-fc48f3edef9f
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-345a1b73-6564-4fb4-b413-fc48f3edef9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-52f93053-dd0b-4be8-b7bd-6e3ba2c1d562

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52f93053-dd0b-4be8-b7bd-6e3ba2c1d562
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-52f93053-dd0b-4be8-b7bd-6e3ba2c1d562
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e71f5ba-952a-41d3-971e-82095d763158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e71f5ba-952a-41d3-971e-82095d763158
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e71f5ba-952a-41d3-971e-82095d763158
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-27bb88f8-4585-4145-9870-2307a7726983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27bb88f8-4585-4145-9870-2307a7726983
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-27bb88f8-4585-4145-9870-2307a7726983
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-9d705ee6-7061-499e-93be-feea937af1cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d705ee6-7061-499e-93be-feea937af1cf
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d705ee6-7061-499e-93be-feea937af1cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b05b6ee-3a04-4350-9ea7-dd9c6116ef69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b05b6ee-3a04-4350-9ea7-dd9c6116ef69
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b05b6ee-3a04-4350-9ea7-dd9c6116ef69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e8e481b-2d40-4211-87cf-c296552c4e22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e8e481b-2d40-4211-87cf-c296552c4e22
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e8e481b-2d40-4211-87cf-c296552c4e22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0f58491-afd5-4005-93f2-b73268e12377

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0f58491-afd5-4005-93f2-b73268e12377
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0f58491-afd5-4005-93f2-b73268e12377
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd21425e-f803-4e83-bd49-78d805c292a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd21425e-f803-4e83-bd49-78d805c292a0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd21425e-f803-4e83-bd49-78d805c292a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-99d3c832-8d09-4e29-94ac-a253f83547d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99d3c832-8d09-4e29-94ac-a253f83547d0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-99d3c832-8d09-4e29-94ac-a253f83547d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-1dd80a27-6656-439f-88e7-b5b8d9912fcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd80a27-6656-439f-88e7-b5b8d9912fcd
Content-Type: application/json

--- response: 429 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dd80a27-6656-439f-88e7-b5b8d9912fcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-1dd80a27-6656-439f-88e7-b5b8d9912fcd"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-315f3a9d-842c-4402-8b8b-f6c14947c00c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-315f3a9d-842c-4402-8b8b-f6c14947c00c
Content-Type: application/json

--- response: 429 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-315f3a9d-842c-4402-8b8b-f6c14947c00c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 9
Retry-After: 9
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-315f3a9d-842c-4402-8b8b-f6c14947c00c"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-86467ab0-262d-421e-987e-026a0bb4537c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86467ab0-262d-421e-987e-026a0bb4537c
Content-Type: application/json

--- response: 429 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86467ab0-262d-421e-987e-026a0bb4537c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-86467ab0-262d-421e-987e-026a0bb4537c"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6053446-887a-4ca7-af6a-4744edb6ae84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6053446-887a-4ca7-af6a-4744edb6ae84
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6053446-887a-4ca7-af6a-4744edb6ae84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 8
Retry-After: 8
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c6053446-887a-4ca7-af6a-4744edb6ae84"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-b27439e1-50db-4e35-af39-a0dcf9d13d91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b27439e1-50db-4e35-af39-a0dcf9d13d91
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b27439e1-50db-4e35-af39-a0dcf9d13d91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b27439e1-50db-4e35-af39-a0dcf9d13d91"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-6284e0bf-fe97-400e-9429-bdf73623da0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6284e0bf-fe97-400e-9429-bdf73623da0c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6284e0bf-fe97-400e-9429-bdf73623da0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 7
Retry-After: 7
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-6284e0bf-fe97-400e-9429-bdf73623da0c"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-e986f390-fed0-43aa-8b89-88fd46a22d4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e986f390-fed0-43aa-8b89-88fd46a22d4f
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e986f390-fed0-43aa-8b89-88fd46a22d4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e986f390-fed0-43aa-8b89-88fd46a22d4f"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b15bee7-872d-44fa-813c-6e33775832f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b15bee7-872d-44fa-813c-6e33775832f2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b15bee7-872d-44fa-813c-6e33775832f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 6
Retry-After: 6
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9b15bee7-872d-44fa-813c-6e33775832f2"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4bec7a5-2e37-4eec-9184-38e449a4c2d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4bec7a5-2e37-4eec-9184-38e449a4c2d3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4bec7a5-2e37-4eec-9184-38e449a4c2d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f4bec7a5-2e37-4eec-9184-38e449a4c2d3"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc03a312-f975-465b-a785-8341ca7e76fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc03a312-f975-465b-a785-8341ca7e76fd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc03a312-f975-465b-a785-8341ca7e76fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 5
Retry-After: 5
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fc03a312-f975-465b-a785-8341ca7e76fd"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-c49d678f-5e21-43e0-9ca5-124067a33a21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c49d678f-5e21-43e0-9ca5-124067a33a21
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c49d678f-5e21-43e0-9ca5-124067a33a21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c49d678f-5e21-43e0-9ca5-124067a33a21"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-a90d3fec-6085-492f-95be-3d5838d4715b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90d3fec-6085-492f-95be-3d5838d4715b
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a90d3fec-6085-492f-95be-3d5838d4715b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 4
Retry-After: 4
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a90d3fec-6085-492f-95be-3d5838d4715b"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-e2e47bf9-c93e-4278-83cf-e2829150b2f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2e47bf9-c93e-4278-83cf-e2829150b2f2
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2e47bf9-c93e-4278-83cf-e2829150b2f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e2e47bf9-c93e-4278-83cf-e2829150b2f2"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c51ad95-5ae1-43c2-a79c-9763053f55f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c51ad95-5ae1-43c2-a79c-9763053f55f9
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c51ad95-5ae1-43c2-a79c-9763053f55f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 3
Retry-After: 3
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2c51ad95-5ae1-43c2-a79c-9763053f55f9"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7b3f6ee-86f4-4244-8947-e88c69a94966

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b3f6ee-86f4-4244-8947-e88c69a94966
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7b3f6ee-86f4-4244-8947-e88c69a94966
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e7b3f6ee-86f4-4244-8947-e88c69a94966"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f257d6c-c18e-453e-9e82-d86899417d15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f257d6c-c18e-453e-9e82-d86899417d15
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f257d6c-c18e-453e-9e82-d86899417d15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 2
Retry-After: 2
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3f257d6c-c18e-453e-9e82-d86899417d15"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-93651973-22e4-44ae-badf-4c6b908dfa04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93651973-22e4-44ae-badf-4c6b908dfa04
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93651973-22e4-44ae-badf-4c6b908dfa04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-93651973-22e4-44ae-badf-4c6b908dfa04"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-d75d1bc6-e88d-4b3a-a6d4-7b1ec602f8c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d75d1bc6-e88d-4b3a-a6d4-7b1ec602f8c8
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d75d1bc6-e88d-4b3a-a6d4-7b1ec602f8c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 1
Retry-After: 1
Content-Length: 241

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d75d1bc6-e88d-4b3a-a6d4-7b1ec602f8c8"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-a921ad72-cd1e-4a3e-8607-d59116835366

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a921ad72-cd1e-4a3e-8607-d59116835366
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a921ad72-cd1e-4a3e-8607-d59116835366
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
Content-Length: 181

{"id":"acc_9cf4e8d4-29f4-4974-a1b6-a2a8aa30deb8","handle":"qa-3f58462fba97","displayName":"QA 3f58462fba97","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.123945829Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d34810e2-0e35-4ea4-8cc2-8954f37dd434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d34810e2-0e35-4ea4-8cc2-8954f37dd434
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d34810e2-0e35-4ea4-8cc2-8954f37dd434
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

## 83. POST /v1/auth/token

```text
#83 POST http://localhost:7070/v1/auth/token
correlation: qa-19684a11-e717-4660-9be1-dc457f757f6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19684a11-e717-4660-9be1-dc457f757f6e
Content-Type: application/json

--- request body ---
{"handle":"qa-3f58462fba97","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 05 Dec 2026 10:54:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19684a11-e717-4660-9be1-dc457f757f6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19684a11-e717-4660-9be1-dc457f757f6e"}
```
