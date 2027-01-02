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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-24cf083e-8e03-4724-a04d-f472a20ff856` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-e518a84c-e24c-4c55-97a9-dccb4c7d44e7` |
| 3 | `GET /v1/accounts/me` | 200 | 31 | `qa-3448d8a9-9d51-4455-b2ff-61e369425c8e` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-f652c3b4-3b73-455b-b27e-2e5ac7d7e045` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-0396d6ca-48f3-4745-acfa-ac9b56b90990` |
| 6 | `GET /v1/accounts/me` | 200 | 12 | `qa-858485b1-1a97-431a-a271-2da18fb0e2e3` |
| 7 | `GET /v1/accounts/me` | 200 | 16 | `qa-f28d5eca-f3aa-48ff-976a-39aedd4d82b1` |
| 8 | `GET /v1/accounts/me` | 200 | 14 | `qa-6b5a8b3e-e694-487b-bf88-3a208b79c7fe` |
| 9 | `GET /v1/accounts/me` | 200 | 14 | `qa-b3aac74f-b5a0-4894-ab79-625256e3960b` |
| 10 | `GET /v1/accounts/me` | 200 | 13 | `qa-cefdc674-164a-4124-bcef-99b9e8d913ca` |
| 11 | `GET /v1/accounts/me` | 200 | 10 | `qa-51cacda8-7dc6-4a4d-936a-96bb1f6b5622` |
| 12 | `GET /v1/accounts/me` | 200 | 11 | `qa-beaff2e6-c905-416b-9ec6-e83b1edf434c` |
| 13 | `GET /v1/accounts/me` | 200 | 9 | `qa-66b947a1-f1fc-4e5b-81c7-6fecfcaac8e5` |
| 14 | `GET /v1/accounts/me` | 200 | 10 | `qa-caf9fbfc-9aed-46cf-b5d1-6c187ead6844` |
| 15 | `GET /v1/accounts/me` | 200 | 14 | `qa-f3a5d1a7-075a-47a3-901c-6b7700f39e2d` |
| 16 | `GET /v1/accounts/me` | 200 | 11 | `qa-8007daa2-c7b1-4f13-9f00-d4b1050816f5` |
| 17 | `GET /v1/accounts/me` | 200 | 6 | `qa-d9679f9d-5ec6-4aad-b2cc-484f9fd1e1fc` |
| 18 | `GET /v1/accounts/me` | 200 | 9 | `qa-6f37d93f-09d9-4eaf-93e8-774a73d818db` |
| 19 | `GET /v1/accounts/me` | 200 | 8 | `qa-2f611317-d462-4bb5-9de1-45cfbbb11a97` |
| 20 | `GET /v1/accounts/me` | 200 | 4 | `qa-2a66c5b7-1da7-40aa-b8d2-4f07ef74a661` |
| 21 | `GET /v1/accounts/me` | 200 | 5 | `qa-d6c3c4c5-9a0b-4531-ae41-e55d682e85da` |
| 22 | `GET /v1/accounts/me` | 200 | 4 | `qa-89bd04fd-aa8f-4367-bfbe-acf5c9450de5` |
| 23 | `GET /v1/accounts/me` | 200 | 7 | `qa-52a1de1a-6c10-4a61-89ab-78e80dbc9ab8` |
| 24 | `GET /v1/accounts/me` | 200 | 23 | `qa-dc14577e-b6ed-4902-978e-ad995604574c` |
| 25 | `GET /v1/accounts/me` | 200 | 5 | `qa-06c68e96-1d41-471a-ac10-d68997281cb4` |
| 26 | `GET /v1/accounts/me` | 200 | 8 | `qa-c6db1c74-2c81-41c6-957c-e9a22a708471` |
| 27 | `GET /v1/accounts/me` | 200 | 7 | `qa-c326dac8-7304-4cca-a356-e9a4e02f52e7` |
| 28 | `GET /v1/accounts/me` | 200 | 5 | `qa-f5033b08-36da-4ae6-b43a-835f82dca439` |
| 29 | `GET /v1/accounts/me` | 200 | 7 | `qa-7481e4de-6dfd-43b8-aaf9-17964d257cdf` |
| 30 | `GET /v1/accounts/me` | 200 | 5 | `qa-82e1b505-6575-49d7-b24c-29c769ebb622` |
| 31 | `GET /v1/accounts/me` | 200 | 13 | `qa-92f65d00-5b5c-477f-9f68-fdce2f263ce1` |
| 32 | `GET /v1/accounts/me` | 200 | 16 | `qa-4c4d9137-2209-4f9a-9f09-411de9312a73` |
| 33 | `GET /v1/accounts/me` | 200 | 10 | `qa-382216c4-a260-4fe7-a760-677d4644fbbe` |
| 34 | `GET /v1/accounts/me` | 200 | 10 | `qa-9e8810b2-4461-4d3c-a5f0-1a1fcf80ddd5` |
| 35 | `GET /v1/accounts/me` | 200 | 8 | `qa-8dd057ea-94aa-47ad-a30e-c56f1d9b2cb7` |
| 36 | `GET /v1/accounts/me` | 200 | 7 | `qa-5dc4142b-4c0c-467d-8b42-2b5fb8edcaf9` |
| 37 | `GET /v1/accounts/me` | 200 | 4 | `qa-73d232dc-f70b-4ba2-a398-5ebd1b0973bb` |
| 38 | `GET /v1/accounts/me` | 200 | 5 | `qa-9a5d37e4-d455-4c66-ba06-8df3486e4fb2` |
| 39 | `GET /v1/accounts/me` | 200 | 4 | `qa-7227ffdd-6615-4c6d-bb04-976be21c4994` |
| 40 | `GET /v1/accounts/me` | 200 | 5 | `qa-f1536f82-a313-4349-9585-de10d49d13dc` |
| 41 | `GET /v1/accounts/me` | 200 | 4 | `qa-028c7c90-baca-4c55-80e0-e68051671746` |
| 42 | `GET /v1/accounts/me` | 200 | 3 | `qa-d76a2969-f0b4-4c2a-a499-686b31400a1f` |
| 43 | `GET /v1/accounts/me` | 200 | 4 | `qa-4c1845f1-f089-4e79-9de9-f7cd7d1633f8` |
| 44 | `GET /v1/accounts/me` | 200 | 8 | `qa-f240f78e-a1e1-4dc9-86cc-1d7269fb4894` |
| 45 | `GET /v1/accounts/me` | 200 | 6 | `qa-3ec184bb-65a1-4808-b9cf-5a0065c121e6` |
| 46 | `GET /v1/accounts/me` | 200 | 5 | `qa-36b5f944-7a8a-4647-b819-c8b6701ee9b6` |
| 47 | `GET /v1/accounts/me` | 200 | 5 | `qa-042d7061-88be-44c9-b55d-aa30b9827744` |
| 48 | `GET /v1/accounts/me` | 200 | 7 | `qa-5dc5306b-2236-4a0c-a3ce-bd39eb217b87` |
| 49 | `GET /v1/accounts/me` | 200 | 6 | `qa-ceab0486-2e94-4db1-9655-650c169b234e` |
| 50 | `GET /v1/accounts/me` | 200 | 4 | `qa-37497366-9999-4505-9858-b7b463f58ab3` |
| 51 | `GET /v1/accounts/me` | 200 | 4 | `qa-a1fe0714-ac03-4984-b184-242cb153b325` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-cd55361d-627e-4a8e-b33f-72a4e04069e8` |
| 53 | `GET /v1/accounts/me` | 200 | 4 | `qa-89f711d4-e690-46ec-8485-d67baa5ab302` |
| 54 | `GET /v1/accounts/me` | 200 | 3 | `qa-75c6e141-bdcf-4362-8ca8-fd93996cc1c4` |
| 55 | `GET /v1/accounts/me` | 200 | 5 | `qa-8856125c-fd6f-4b7c-8373-f8284a892e3f` |
| 56 | `GET /v1/accounts/me` | 200 | 4 | `qa-aa828519-3777-4a0d-a5e4-da23acbfacc8` |
| 57 | `GET /v1/accounts/me` | 200 | 4 | `qa-198feecd-11a0-4318-9284-ba0ad835acfe` |
| 58 | `GET /v1/accounts/me` | 200 | 4 | `qa-13811f71-5be9-4d84-85c8-1381c50096ae` |
| 59 | `GET /v1/accounts/me` | 200 | 3 | `qa-b6e8bd3c-fccf-4a0e-9814-079a6d459411` |
| 60 | `GET /v1/accounts/me` | 200 | 4 | `qa-9f0c16cb-ae3a-4602-9a69-ca1d1a35bf3b` |
| 61 | `GET /v1/accounts/me` | 200 | 3 | `qa-29abcd31-29d0-4883-8cd8-d2bb521269dd` |
| 62 | `GET /v1/accounts/me` | 200 | 3 | `qa-29b92e50-9fc6-4c34-a604-4bea2cd9300d` |
| 63 | `GET /v1/accounts/me` | 429 | 4 | `qa-bb119174-aa76-4015-a61a-c9edba8dd61e` |
| 64 | `GET /v1/accounts/me` | 429 | 5 | `qa-e247dea1-614c-4dd2-8cb9-8899f1067995` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-9360a828-748a-4ee3-b57a-ddf70298d19b` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-5985ea43-bc79-4c0b-89b4-53b9303f277a` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-a5c51272-a331-4133-a33a-323010ad4f1e` |
| 68 | `GET /v1/accounts/me` | 429 | 3 | `qa-d976707d-1c7a-4298-bb3b-1694e2335f79` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-f3aa9dbf-ad66-4852-810e-fd8d93cf1789` |
| 70 | `GET /v1/accounts/me` | 429 | 4 | `qa-26ddd39e-55b5-4c97-8755-cbed30bee293` |
| 71 | `GET /v1/accounts/me` | 429 | 3 | `qa-dabca74d-3cbd-4743-9bba-431f70956a8d` |
| 72 | `GET /v1/accounts/me` | 429 | 4 | `qa-fdf2dc57-3934-431e-b50b-a87fa6f2d69f` |
| 73 | `GET /v1/accounts/me` | 429 | 3 | `qa-50f75c9a-1836-4b23-9c06-679e84528fdc` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-c08503d3-dab0-4d46-a0c5-1a09d0ca16d2` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-f7c2e4db-84ef-4b45-a8ea-bd78259f3f8e` |
| 76 | `GET /v1/accounts/me` | 429 | 4 | `qa-67d879d4-eb8b-4a07-b702-51fcdcb3d4d4` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-2bd0ee6d-8a82-4774-8854-206752abbc09` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-481bc28a-9ca2-4667-90cd-0d479736bce7` |
| 79 | `GET /v1/accounts/me` | 429 | 4 | `qa-5510a0cc-81f8-464d-b147-e64456871f14` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-bafbb3d9-fe0c-40cf-88ed-81c4bfdd3d4b` |
| 81 | `GET /v1/accounts/me` | 200 | 3 | `qa-67df478d-5ba2-447b-8a59-1d90a37470a0` |
| 82 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-fd219d0e-5b3c-47f3-a8a8-ee34449988f6` |
| 83 | `POST /v1/auth/token` | 401 | 3 | `qa-ccd9fe2d-e040-4f1e-90ea-0d3185740f3e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-24cf083e-8e03-4724-a04d-f472a20ff856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24cf083e-8e03-4724-a04d-f472a20ff856
Content-Type: application/json

--- request body ---
{"handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-24cf083e-8e03-4724-a04d-f472a20ff856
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
Location: /v1/accounts/qa-a29696b1ee08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e518a84c-e24c-4c55-97a9-dccb4c7d44e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e518a84c-e24c-4c55-97a9-dccb4c7d44e7
Content-Type: application/json

--- request body ---
{"handle":"qa-a29696b1ee08","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e518a84c-e24c-4c55-97a9-dccb4c7d44e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3448d8a9-9d51-4455-b2ff-61e369425c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3448d8a9-9d51-4455-b2ff-61e369425c8e
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3448d8a9-9d51-4455-b2ff-61e369425c8e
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-f652c3b4-3b73-455b-b27e-2e5ac7d7e045

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f652c3b4-3b73-455b-b27e-2e5ac7d7e045
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f652c3b4-3b73-455b-b27e-2e5ac7d7e045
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-0396d6ca-48f3-4745-acfa-ac9b56b90990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0396d6ca-48f3-4745-acfa-ac9b56b90990
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0396d6ca-48f3-4745-acfa-ac9b56b90990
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-858485b1-1a97-431a-a271-2da18fb0e2e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-858485b1-1a97-431a-a271-2da18fb0e2e3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-858485b1-1a97-431a-a271-2da18fb0e2e3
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-f28d5eca-f3aa-48ff-976a-39aedd4d82b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f28d5eca-f3aa-48ff-976a-39aedd4d82b1
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f28d5eca-f3aa-48ff-976a-39aedd4d82b1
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-6b5a8b3e-e694-487b-bf88-3a208b79c7fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b5a8b3e-e694-487b-bf88-3a208b79c7fe
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b5a8b3e-e694-487b-bf88-3a208b79c7fe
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3aac74f-b5a0-4894-ab79-625256e3960b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3aac74f-b5a0-4894-ab79-625256e3960b
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3aac74f-b5a0-4894-ab79-625256e3960b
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-cefdc674-164a-4124-bcef-99b9e8d913ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cefdc674-164a-4124-bcef-99b9e8d913ca
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cefdc674-164a-4124-bcef-99b9e8d913ca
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-51cacda8-7dc6-4a4d-936a-96bb1f6b5622

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51cacda8-7dc6-4a4d-936a-96bb1f6b5622
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-51cacda8-7dc6-4a4d-936a-96bb1f6b5622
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-beaff2e6-c905-416b-9ec6-e83b1edf434c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beaff2e6-c905-416b-9ec6-e83b1edf434c
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-beaff2e6-c905-416b-9ec6-e83b1edf434c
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-66b947a1-f1fc-4e5b-81c7-6fecfcaac8e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66b947a1-f1fc-4e5b-81c7-6fecfcaac8e5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-66b947a1-f1fc-4e5b-81c7-6fecfcaac8e5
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-caf9fbfc-9aed-46cf-b5d1-6c187ead6844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caf9fbfc-9aed-46cf-b5d1-6c187ead6844
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-caf9fbfc-9aed-46cf-b5d1-6c187ead6844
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3a5d1a7-075a-47a3-901c-6b7700f39e2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3a5d1a7-075a-47a3-901c-6b7700f39e2d
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3a5d1a7-075a-47a3-901c-6b7700f39e2d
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-8007daa2-c7b1-4f13-9f00-d4b1050816f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8007daa2-c7b1-4f13-9f00-d4b1050816f5
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8007daa2-c7b1-4f13-9f00-d4b1050816f5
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9679f9d-5ec6-4aad-b2cc-484f9fd1e1fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9679f9d-5ec6-4aad-b2cc-484f9fd1e1fc
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9679f9d-5ec6-4aad-b2cc-484f9fd1e1fc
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f37d93f-09d9-4eaf-93e8-774a73d818db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f37d93f-09d9-4eaf-93e8-774a73d818db
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f37d93f-09d9-4eaf-93e8-774a73d818db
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-2f611317-d462-4bb5-9de1-45cfbbb11a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f611317-d462-4bb5-9de1-45cfbbb11a97
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f611317-d462-4bb5-9de1-45cfbbb11a97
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a66c5b7-1da7-40aa-b8d2-4f07ef74a661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a66c5b7-1da7-40aa-b8d2-4f07ef74a661
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a66c5b7-1da7-40aa-b8d2-4f07ef74a661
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6c3c4c5-9a0b-4531-ae41-e55d682e85da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6c3c4c5-9a0b-4531-ae41-e55d682e85da
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6c3c4c5-9a0b-4531-ae41-e55d682e85da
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-89bd04fd-aa8f-4367-bfbe-acf5c9450de5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89bd04fd-aa8f-4367-bfbe-acf5c9450de5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-89bd04fd-aa8f-4367-bfbe-acf5c9450de5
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-52a1de1a-6c10-4a61-89ab-78e80dbc9ab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52a1de1a-6c10-4a61-89ab-78e80dbc9ab8
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-52a1de1a-6c10-4a61-89ab-78e80dbc9ab8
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-dc14577e-b6ed-4902-978e-ad995604574c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc14577e-b6ed-4902-978e-ad995604574c
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc14577e-b6ed-4902-978e-ad995604574c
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-06c68e96-1d41-471a-ac10-d68997281cb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06c68e96-1d41-471a-ac10-d68997281cb4
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-06c68e96-1d41-471a-ac10-d68997281cb4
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-c6db1c74-2c81-41c6-957c-e9a22a708471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6db1c74-2c81-41c6-957c-e9a22a708471
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6db1c74-2c81-41c6-957c-e9a22a708471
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-c326dac8-7304-4cca-a356-e9a4e02f52e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c326dac8-7304-4cca-a356-e9a4e02f52e7
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c326dac8-7304-4cca-a356-e9a4e02f52e7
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-f5033b08-36da-4ae6-b43a-835f82dca439

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5033b08-36da-4ae6-b43a-835f82dca439
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5033b08-36da-4ae6-b43a-835f82dca439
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-7481e4de-6dfd-43b8-aaf9-17964d257cdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7481e4de-6dfd-43b8-aaf9-17964d257cdf
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7481e4de-6dfd-43b8-aaf9-17964d257cdf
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-82e1b505-6575-49d7-b24c-29c769ebb622

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82e1b505-6575-49d7-b24c-29c769ebb622
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-82e1b505-6575-49d7-b24c-29c769ebb622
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-92f65d00-5b5c-477f-9f68-fdce2f263ce1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92f65d00-5b5c-477f-9f68-fdce2f263ce1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-92f65d00-5b5c-477f-9f68-fdce2f263ce1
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-4c4d9137-2209-4f9a-9f09-411de9312a73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c4d9137-2209-4f9a-9f09-411de9312a73
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c4d9137-2209-4f9a-9f09-411de9312a73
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-382216c4-a260-4fe7-a760-677d4644fbbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-382216c4-a260-4fe7-a760-677d4644fbbe
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-382216c4-a260-4fe7-a760-677d4644fbbe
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e8810b2-4461-4d3c-a5f0-1a1fcf80ddd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e8810b2-4461-4d3c-a5f0-1a1fcf80ddd5
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e8810b2-4461-4d3c-a5f0-1a1fcf80ddd5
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-8dd057ea-94aa-47ad-a30e-c56f1d9b2cb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dd057ea-94aa-47ad-a30e-c56f1d9b2cb7
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dd057ea-94aa-47ad-a30e-c56f1d9b2cb7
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-5dc4142b-4c0c-467d-8b42-2b5fb8edcaf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dc4142b-4c0c-467d-8b42-2b5fb8edcaf9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dc4142b-4c0c-467d-8b42-2b5fb8edcaf9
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-73d232dc-f70b-4ba2-a398-5ebd1b0973bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73d232dc-f70b-4ba2-a398-5ebd1b0973bb
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-73d232dc-f70b-4ba2-a398-5ebd1b0973bb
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-9a5d37e4-d455-4c66-ba06-8df3486e4fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a5d37e4-d455-4c66-ba06-8df3486e4fb2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a5d37e4-d455-4c66-ba06-8df3486e4fb2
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-7227ffdd-6615-4c6d-bb04-976be21c4994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7227ffdd-6615-4c6d-bb04-976be21c4994
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7227ffdd-6615-4c6d-bb04-976be21c4994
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-f1536f82-a313-4349-9585-de10d49d13dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1536f82-a313-4349-9585-de10d49d13dc
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1536f82-a313-4349-9585-de10d49d13dc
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-028c7c90-baca-4c55-80e0-e68051671746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-028c7c90-baca-4c55-80e0-e68051671746
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-028c7c90-baca-4c55-80e0-e68051671746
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-d76a2969-f0b4-4c2a-a499-686b31400a1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d76a2969-f0b4-4c2a-a499-686b31400a1f
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d76a2969-f0b4-4c2a-a499-686b31400a1f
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-4c1845f1-f089-4e79-9de9-f7cd7d1633f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c1845f1-f089-4e79-9de9-f7cd7d1633f8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c1845f1-f089-4e79-9de9-f7cd7d1633f8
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-f240f78e-a1e1-4dc9-86cc-1d7269fb4894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f240f78e-a1e1-4dc9-86cc-1d7269fb4894
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f240f78e-a1e1-4dc9-86cc-1d7269fb4894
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-3ec184bb-65a1-4808-b9cf-5a0065c121e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ec184bb-65a1-4808-b9cf-5a0065c121e6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ec184bb-65a1-4808-b9cf-5a0065c121e6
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-36b5f944-7a8a-4647-b819-c8b6701ee9b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b5f944-7a8a-4647-b819-c8b6701ee9b6
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-36b5f944-7a8a-4647-b819-c8b6701ee9b6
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-042d7061-88be-44c9-b55d-aa30b9827744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-042d7061-88be-44c9-b55d-aa30b9827744
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-042d7061-88be-44c9-b55d-aa30b9827744
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 15
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-5dc5306b-2236-4a0c-a3ce-bd39eb217b87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dc5306b-2236-4a0c-a3ce-bd39eb217b87
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dc5306b-2236-4a0c-a3ce-bd39eb217b87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 14
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-ceab0486-2e94-4db1-9655-650c169b234e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceab0486-2e94-4db1-9655-650c169b234e
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ceab0486-2e94-4db1-9655-650c169b234e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 13
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-37497366-9999-4505-9858-b7b463f58ab3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37497366-9999-4505-9858-b7b463f58ab3
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-37497366-9999-4505-9858-b7b463f58ab3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 12
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-a1fe0714-ac03-4984-b184-242cb153b325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1fe0714-ac03-4984-b184-242cb153b325
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1fe0714-ac03-4984-b184-242cb153b325
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 11
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd55361d-627e-4a8e-b33f-72a4e04069e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd55361d-627e-4a8e-b33f-72a4e04069e8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd55361d-627e-4a8e-b33f-72a4e04069e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 10
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-89f711d4-e690-46ec-8485-d67baa5ab302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89f711d4-e690-46ec-8485-d67baa5ab302
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-89f711d4-e690-46ec-8485-d67baa5ab302
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 9
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-75c6e141-bdcf-4362-8ca8-fd93996cc1c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75c6e141-bdcf-4362-8ca8-fd93996cc1c4
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-75c6e141-bdcf-4362-8ca8-fd93996cc1c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 8
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-8856125c-fd6f-4b7c-8373-f8284a892e3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8856125c-fd6f-4b7c-8373-f8284a892e3f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8856125c-fd6f-4b7c-8373-f8284a892e3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 7
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-aa828519-3777-4a0d-a5e4-da23acbfacc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa828519-3777-4a0d-a5e4-da23acbfacc8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa828519-3777-4a0d-a5e4-da23acbfacc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 6
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-198feecd-11a0-4318-9284-ba0ad835acfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-198feecd-11a0-4318-9284-ba0ad835acfe
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-198feecd-11a0-4318-9284-ba0ad835acfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 5
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-13811f71-5be9-4d84-85c8-1381c50096ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13811f71-5be9-4d84-85c8-1381c50096ae
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-13811f71-5be9-4d84-85c8-1381c50096ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 4
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-b6e8bd3c-fccf-4a0e-9814-079a6d459411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6e8bd3c-fccf-4a0e-9814-079a6d459411
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6e8bd3c-fccf-4a0e-9814-079a6d459411
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 3
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f0c16cb-ae3a-4602-9a69-ca1d1a35bf3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f0c16cb-ae3a-4602-9a69-ca1d1a35bf3b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f0c16cb-ae3a-4602-9a69-ca1d1a35bf3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 2
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-29abcd31-29d0-4883-8cd8-d2bb521269dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29abcd31-29d0-4883-8cd8-d2bb521269dd
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-29abcd31-29d0-4883-8cd8-d2bb521269dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 1
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-29b92e50-9fc6-4c34-a604-4bea2cd9300d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b92e50-9fc6-4c34-a604-4bea2cd9300d
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-29b92e50-9fc6-4c34-a604-4bea2cd9300d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-bb119174-aa76-4015-a61a-c9edba8dd61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb119174-aa76-4015-a61a-c9edba8dd61e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb119174-aa76-4015-a61a-c9edba8dd61e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 0
RateLimit-Reset: 10
Retry-After: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bb119174-aa76-4015-a61a-c9edba8dd61e"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-e247dea1-614c-4dd2-8cb9-8899f1067995

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e247dea1-614c-4dd2-8cb9-8899f1067995
Content-Type: application/json

--- response: 429 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e247dea1-614c-4dd2-8cb9-8899f1067995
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e247dea1-614c-4dd2-8cb9-8899f1067995"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-9360a828-748a-4ee3-b57a-ddf70298d19b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9360a828-748a-4ee3-b57a-ddf70298d19b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9360a828-748a-4ee3-b57a-ddf70298d19b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-9360a828-748a-4ee3-b57a-ddf70298d19b"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-5985ea43-bc79-4c0b-89b4-53b9303f277a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5985ea43-bc79-4c0b-89b4-53b9303f277a
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5985ea43-bc79-4c0b-89b4-53b9303f277a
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5985ea43-bc79-4c0b-89b4-53b9303f277a"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5c51272-a331-4133-a33a-323010ad4f1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5c51272-a331-4133-a33a-323010ad4f1e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5c51272-a331-4133-a33a-323010ad4f1e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-a5c51272-a331-4133-a33a-323010ad4f1e"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-d976707d-1c7a-4298-bb3b-1694e2335f79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d976707d-1c7a-4298-bb3b-1694e2335f79
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d976707d-1c7a-4298-bb3b-1694e2335f79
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-d976707d-1c7a-4298-bb3b-1694e2335f79"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-f3aa9dbf-ad66-4852-810e-fd8d93cf1789

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3aa9dbf-ad66-4852-810e-fd8d93cf1789
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3aa9dbf-ad66-4852-810e-fd8d93cf1789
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f3aa9dbf-ad66-4852-810e-fd8d93cf1789"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-26ddd39e-55b5-4c97-8755-cbed30bee293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26ddd39e-55b5-4c97-8755-cbed30bee293
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26ddd39e-55b5-4c97-8755-cbed30bee293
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-26ddd39e-55b5-4c97-8755-cbed30bee293"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-dabca74d-3cbd-4743-9bba-431f70956a8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dabca74d-3cbd-4743-9bba-431f70956a8d
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dabca74d-3cbd-4743-9bba-431f70956a8d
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-dabca74d-3cbd-4743-9bba-431f70956a8d"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdf2dc57-3934-431e-b50b-a87fa6f2d69f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdf2dc57-3934-431e-b50b-a87fa6f2d69f
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdf2dc57-3934-431e-b50b-a87fa6f2d69f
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fdf2dc57-3934-431e-b50b-a87fa6f2d69f"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-50f75c9a-1836-4b23-9c06-679e84528fdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50f75c9a-1836-4b23-9c06-679e84528fdc
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50f75c9a-1836-4b23-9c06-679e84528fdc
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-50f75c9a-1836-4b23-9c06-679e84528fdc"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-c08503d3-dab0-4d46-a0c5-1a09d0ca16d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c08503d3-dab0-4d46-a0c5-1a09d0ca16d2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c08503d3-dab0-4d46-a0c5-1a09d0ca16d2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-c08503d3-dab0-4d46-a0c5-1a09d0ca16d2"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-f7c2e4db-84ef-4b45-a8ea-bd78259f3f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7c2e4db-84ef-4b45-a8ea-bd78259f3f8e
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7c2e4db-84ef-4b45-a8ea-bd78259f3f8e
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-f7c2e4db-84ef-4b45-a8ea-bd78259f3f8e"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-67d879d4-eb8b-4a07-b702-51fcdcb3d4d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67d879d4-eb8b-4a07-b702-51fcdcb3d4d4
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67d879d4-eb8b-4a07-b702-51fcdcb3d4d4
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-67d879d4-eb8b-4a07-b702-51fcdcb3d4d4"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bd0ee6d-8a82-4774-8854-206752abbc09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bd0ee6d-8a82-4774-8854-206752abbc09
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2bd0ee6d-8a82-4774-8854-206752abbc09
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-2bd0ee6d-8a82-4774-8854-206752abbc09"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-481bc28a-9ca2-4667-90cd-0d479736bce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-481bc28a-9ca2-4667-90cd-0d479736bce7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-481bc28a-9ca2-4667-90cd-0d479736bce7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-481bc28a-9ca2-4667-90cd-0d479736bce7"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-5510a0cc-81f8-464d-b147-e64456871f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5510a0cc-81f8-464d-b147-e64456871f14
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5510a0cc-81f8-464d-b147-e64456871f14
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-5510a0cc-81f8-464d-b147-e64456871f14"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-bafbb3d9-fe0c-40cf-88ed-81c4bfdd3d4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bafbb3d9-fe0c-40cf-88ed-81c4bfdd3d4b
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bafbb3d9-fe0c-40cf-88ed-81c4bfdd3d4b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bafbb3d9-fe0c-40cf-88ed-81c4bfdd3d4b"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-67df478d-5ba2-447b-8a59-1d90a37470a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67df478d-5ba2-447b-8a59-1d90a37470a0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-67df478d-5ba2-447b-8a59-1d90a37470a0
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

{"id":"acc_0e88c37f-07c4-424d-930d-9b1acbb6c53e","handle":"qa-a29696b1ee08","displayName":"QA a29696b1ee08","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.743102235Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd219d0e-5b3c-47f3-a8a8-ee34449988f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd219d0e-5b3c-47f3-a8a8-ee34449988f6
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd219d0e-5b3c-47f3-a8a8-ee34449988f6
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
correlation: qa-ccd9fe2d-e040-4f1e-90ea-0d3185740f3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccd9fe2d-e040-4f1e-90ea-0d3185740f3e
Content-Type: application/json

--- request body ---
{"handle":"qa-a29696b1ee08","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccd9fe2d-e040-4f1e-90ea-0d3185740f3e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ccd9fe2d-e040-4f1e-90ea-0d3185740f3e"}
```
