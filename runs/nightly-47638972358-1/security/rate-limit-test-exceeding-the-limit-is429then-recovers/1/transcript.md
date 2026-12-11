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
| 1 | `POST /v1/accounts` | 201 | 336 | `qa-636876ee-19e4-4496-ae29-5c41f6c986dc` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-5f59734f-c079-44ec-a77e-3bf41eecc0df` |
| 3 | `GET /v1/accounts/me` | 200 | 79 | `qa-1c6e24d8-438f-4613-99b4-bd68949122a4` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-1897e6b8-26d6-4810-8589-470db4eb527e` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-a5327ef9-b177-4e7f-ba44-08b91b35bfca` |
| 6 | `GET /v1/accounts/me` | 200 | 10 | `qa-b2adb1fb-e78a-47a5-a3cc-9b9aef91a59a` |
| 7 | `GET /v1/accounts/me` | 200 | 12 | `qa-d01d8132-8938-41c0-b2e0-f1543618b5f3` |
| 8 | `GET /v1/accounts/me` | 200 | 10 | `qa-de092ab4-46e3-4d00-a410-0483a37a4cd8` |
| 9 | `GET /v1/accounts/me` | 200 | 6 | `qa-81307535-a27a-4dd6-ab3b-4a324d5a1714` |
| 10 | `GET /v1/accounts/me` | 200 | 5 | `qa-fc1d6c5b-1ac0-4160-b63c-5f8adbd63571` |
| 11 | `GET /v1/accounts/me` | 200 | 8 | `qa-66b475c7-0eab-4c96-ae51-48c65a5b649c` |
| 12 | `GET /v1/accounts/me` | 200 | 6 | `qa-ef0d6333-de62-4986-adfe-169b1a42f12c` |
| 13 | `GET /v1/accounts/me` | 200 | 11 | `qa-e9c4b58a-59fe-4c83-9626-0427e30311da` |
| 14 | `GET /v1/accounts/me` | 200 | 9 | `qa-c0ec21c7-b63a-46bb-839b-99f84d75e807` |
| 15 | `GET /v1/accounts/me` | 200 | 5 | `qa-943174d4-9cb2-432f-b0a8-410addae3137` |
| 16 | `GET /v1/accounts/me` | 200 | 5 | `qa-88a2a92c-33e1-4e96-9ed1-677e183a6660` |
| 17 | `GET /v1/accounts/me` | 200 | 4 | `qa-d9c44858-b0f8-4c9d-8cea-801d79617a89` |
| 18 | `GET /v1/accounts/me` | 200 | 4 | `qa-3fe594fe-21d0-44ee-b495-a86e4dc96f98` |
| 19 | `GET /v1/accounts/me` | 200 | 4 | `qa-26f5d86b-a7e1-4781-8f90-d288ab31ebe4` |
| 20 | `GET /v1/accounts/me` | 200 | 33 | `qa-542b6e85-63c0-4bf9-a288-306613faff86` |
| 21 | `GET /v1/accounts/me` | 200 | 5 | `qa-ef751da7-31a7-4932-a25c-6684a3526018` |
| 22 | `GET /v1/accounts/me` | 200 | 9 | `qa-b7defd6b-6998-4ec2-b444-8546f0c31dba` |
| 23 | `GET /v1/accounts/me` | 200 | 18 | `qa-460c3677-2825-4f2a-9a16-45ad4a9bd815` |
| 24 | `GET /v1/accounts/me` | 200 | 10 | `qa-47b3bf33-332f-44d4-b221-7949ed4741ec` |
| 25 | `GET /v1/accounts/me` | 200 | 12 | `qa-1b0c4681-f8bb-4833-b1eb-e25a2c7643dd` |
| 26 | `GET /v1/accounts/me` | 200 | 13 | `qa-61ae10af-ec58-478d-b86b-8f8898a13a6f` |
| 27 | `GET /v1/accounts/me` | 200 | 14 | `qa-78dc18de-4de5-48cd-ac64-7c1a8b5fbfce` |
| 28 | `GET /v1/accounts/me` | 200 | 7 | `qa-5d75984a-fcf4-4f4c-b4a6-962e20a1d506` |
| 29 | `GET /v1/accounts/me` | 200 | 11 | `qa-cd93f105-62a4-43ab-9709-ece9689b54d1` |
| 30 | `GET /v1/accounts/me` | 200 | 7 | `qa-2dd3da37-081e-4609-95f6-62c02fc9f347` |
| 31 | `GET /v1/accounts/me` | 200 | 7 | `qa-3355a244-57c4-4876-959e-043ac7328316` |
| 32 | `GET /v1/accounts/me` | 200 | 11 | `qa-e95b377f-577e-4777-ab87-d6851cfe3e5d` |
| 33 | `GET /v1/accounts/me` | 200 | 11 | `qa-a68f9269-9018-487d-bfa3-65bef0a82c2b` |
| 34 | `GET /v1/accounts/me` | 200 | 9 | `qa-12df6f3d-c54d-449e-b6a0-5eab6596c330` |
| 35 | `GET /v1/accounts/me` | 200 | 6 | `qa-5614e23f-1cd3-4a1a-9026-511ffb007cd8` |
| 36 | `GET /v1/accounts/me` | 200 | 5 | `qa-1234be7e-7902-464d-b818-bb3194f84774` |
| 37 | `GET /v1/accounts/me` | 200 | 9 | `qa-82497e4f-5795-47e7-90b1-c9b1dad90678` |
| 38 | `GET /v1/accounts/me` | 200 | 22 | `qa-f4099404-a022-40a6-8e56-0d0482e32c4c` |
| 39 | `GET /v1/accounts/me` | 200 | 5 | `qa-07757cec-6d40-4b94-9ebf-7fc3d0afc76b` |
| 40 | `GET /v1/accounts/me` | 200 | 7 | `qa-18d5a975-7f97-4391-802c-0266aaeb1bee` |
| 41 | `GET /v1/accounts/me` | 200 | 4 | `qa-17c47273-f6c7-4ee9-bd38-b2506318e2bf` |
| 42 | `GET /v1/accounts/me` | 200 | 3 | `qa-948c67ff-1e05-4e5e-b5dd-308f44b72bf5` |
| 43 | `GET /v1/accounts/me` | 200 | 3 | `qa-d523e9f4-259f-4476-8a44-a1e9e3ff19d5` |
| 44 | `GET /v1/accounts/me` | 200 | 4 | `qa-0e4a78a3-1740-469e-85c6-51e6b1a9230e` |
| 45 | `GET /v1/accounts/me` | 200 | 3 | `qa-a7222fb6-5056-4ed9-bc5b-cbdeb43c1d71` |
| 46 | `GET /v1/accounts/me` | 200 | 3 | `qa-02900597-b313-4321-a53b-dbf91aba5f29` |
| 47 | `GET /v1/accounts/me` | 200 | 4 | `qa-ad3d3bbe-9127-4699-a9ae-58fd294e2ca5` |
| 48 | `GET /v1/accounts/me` | 200 | 4 | `qa-00d134cd-b785-4cd9-b291-afb3e3ae817d` |
| 49 | `GET /v1/accounts/me` | 200 | 7 | `qa-7dce066f-da2b-4795-b182-61faa86fdde1` |
| 50 | `GET /v1/accounts/me` | 200 | 7 | `qa-c1326b32-7d85-44ca-8497-5ca0870b042d` |
| 51 | `GET /v1/accounts/me` | 200 | 6 | `qa-9e4c4b00-17f0-4593-8c92-20b9dfb4cd00` |
| 52 | `GET /v1/accounts/me` | 200 | 4 | `qa-b04e490e-959f-41aa-9b2d-4a2f0d9e1ac7` |
| 53 | `GET /v1/accounts/me` | 200 | 5 | `qa-8f1a95d6-f9a7-461e-acc0-5aff3e8d3bff` |
| 54 | `GET /v1/accounts/me` | 200 | 4 | `qa-8553c673-923f-4944-b325-90f954e66ee8` |
| 55 | `GET /v1/accounts/me` | 200 | 4 | `qa-e021beee-a153-45ec-be64-4de7c667925b` |
| 56 | `GET /v1/accounts/me` | 200 | 5 | `qa-5f644a6a-5e86-44bb-b890-d3dfbdc3d95a` |
| 57 | `GET /v1/accounts/me` | 200 | 3 | `qa-532764e8-1948-4cff-9378-d93d296e0d88` |
| 58 | `GET /v1/accounts/me` | 200 | 3 | `qa-23dc0bd1-e05c-472f-af6a-0392a8239c83` |
| 59 | `GET /v1/accounts/me` | 200 | 3 | `qa-399b3868-7282-41ea-816e-32407db55432` |
| 60 | `GET /v1/accounts/me` | 200 | 3 | `qa-561a5c67-fdef-43b8-aede-20a6b90864c0` |
| 61 | `GET /v1/accounts/me` | 200 | 3 | `qa-7c783041-3d9e-409a-b368-9c561e21e967` |
| 62 | `GET /v1/accounts/me` | 200 | 3 | `qa-ea9bcbc3-cd0f-40af-a33f-543d0c117509` |
| 63 | `GET /v1/accounts/me` | 429 | 3 | `qa-3df96fd3-be0c-45f1-8746-023788993a66` |
| 64 | `GET /v1/accounts/me` | 429 | 3 | `qa-98d29eeb-61d9-40c3-924d-0c20685fdf20` |
| 65 | `GET /v1/accounts/me` | 429 | 4 | `qa-b3876191-bdf6-4a78-bd5c-2c07da395ef2` |
| 66 | `GET /v1/accounts/me` | 429 | 4 | `qa-644b60dc-70cf-455c-93c9-f72f85dc7e0c` |
| 67 | `GET /v1/accounts/me` | 429 | 4 | `qa-819fc9b5-9c41-42b3-8474-1f0621ffdec6` |
| 68 | `GET /v1/accounts/me` | 429 | 4 | `qa-bf7b41ce-fee4-4d34-9ea2-5ede8c03aabb` |
| 69 | `GET /v1/accounts/me` | 429 | 4 | `qa-4d8b4d99-ffdd-4e11-92e8-3e5c6aecc9de` |
| 70 | `GET /v1/accounts/me` | 429 | 3 | `qa-0bb5b363-c1a3-422d-9d00-f104be9f49ad` |
| 71 | `GET /v1/accounts/me` | 429 | 3 | `qa-7739a078-c7a9-4970-89c2-5059b65c6089` |
| 72 | `GET /v1/accounts/me` | 429 | 3 | `qa-39477521-b928-4e9d-91bc-926d66ad7a89` |
| 73 | `GET /v1/accounts/me` | 429 | 3 | `qa-acbeadd3-fb15-4df0-8ddb-2aaf94abc065` |
| 74 | `GET /v1/accounts/me` | 429 | 4 | `qa-e7ac036c-10f2-46da-ac8f-aa0dda5381cd` |
| 75 | `GET /v1/accounts/me` | 429 | 4 | `qa-434c726b-30f3-4bf3-9ba4-ebc30605b390` |
| 76 | `GET /v1/accounts/me` | 429 | 3 | `qa-0e576402-39c6-4d87-9b23-e760ff126769` |
| 77 | `GET /v1/accounts/me` | 429 | 4 | `qa-58340220-b60f-4626-a3c7-47bb97b0b125` |
| 78 | `GET /v1/accounts/me` | 429 | 4 | `qa-ea05807b-dd6d-49cc-a387-da22d5256cf7` |
| 79 | `GET /v1/accounts/me` | 429 | 3 | `qa-fa47bdf7-a08e-4415-b29a-7c1571b86c4b` |
| 80 | `GET /v1/accounts/me` | 429 | 4 | `qa-62d5d5e3-3178-4f0e-b2fd-a0c20884b3e3` |
| 81 | `GET /v1/accounts/me` | 200 | 4 | `qa-35634165-2264-40c5-8a00-e953d47ba4a3` |
| 82 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-79d76182-34f8-466d-bb76-2031e49b61ea` |
| 83 | `POST /v1/auth/token` | 401 | 4 | `qa-8366ca42-d685-4bf7-9542-515aac26633f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-636876ee-19e4-4496-ae29-5c41f6c986dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-636876ee-19e4-4496-ae29-5c41f6c986dc
Content-Type: application/json

--- request body ---
{"handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","password":"****","region":"eu"}

--- response: 201 in 336 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-636876ee-19e4-4496-ae29-5c41f6c986dc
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
Location: /v1/accounts/qa-6aec2e4212bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5f59734f-c079-44ec-a77e-3bf41eecc0df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f59734f-c079-44ec-a77e-3bf41eecc0df
Content-Type: application/json

--- request body ---
{"handle":"qa-6aec2e4212bc","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f59734f-c079-44ec-a77e-3bf41eecc0df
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c6e24d8-438f-4613-99b4-bd68949122a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c6e24d8-438f-4613-99b4-bd68949122a4
Content-Type: application/json

--- response: 200 in 79 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c6e24d8-438f-4613-99b4-bd68949122a4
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-1897e6b8-26d6-4810-8589-470db4eb527e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1897e6b8-26d6-4810-8589-470db4eb527e
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1897e6b8-26d6-4810-8589-470db4eb527e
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a5327ef9-b177-4e7f-ba44-08b91b35bfca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5327ef9-b177-4e7f-ba44-08b91b35bfca
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5327ef9-b177-4e7f-ba44-08b91b35bfca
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2adb1fb-e78a-47a5-a3cc-9b9aef91a59a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2adb1fb-e78a-47a5-a3cc-9b9aef91a59a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2adb1fb-e78a-47a5-a3cc-9b9aef91a59a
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-d01d8132-8938-41c0-b2e0-f1543618b5f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d01d8132-8938-41c0-b2e0-f1543618b5f3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-d01d8132-8938-41c0-b2e0-f1543618b5f3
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 8. GET /v1/accounts/me

```text
#8 GET http://localhost:7070/v1/accounts/me
correlation: qa-de092ab4-46e3-4d00-a410-0483a37a4cd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de092ab4-46e3-4d00-a410-0483a37a4cd8
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-de092ab4-46e3-4d00-a410-0483a37a4cd8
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 9. GET /v1/accounts/me

```text
#9 GET http://localhost:7070/v1/accounts/me
correlation: qa-81307535-a27a-4dd6-ab3b-4a324d5a1714

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81307535-a27a-4dd6-ab3b-4a324d5a1714
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-81307535-a27a-4dd6-ab3b-4a324d5a1714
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 10. GET /v1/accounts/me

```text
#10 GET http://localhost:7070/v1/accounts/me
correlation: qa-fc1d6c5b-1ac0-4160-b63c-5f8adbd63571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc1d6c5b-1ac0-4160-b63c-5f8adbd63571
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc1d6c5b-1ac0-4160-b63c-5f8adbd63571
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 11. GET /v1/accounts/me

```text
#11 GET http://localhost:7070/v1/accounts/me
correlation: qa-66b475c7-0eab-4c96-ae51-48c65a5b649c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66b475c7-0eab-4c96-ae51-48c65a5b649c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-66b475c7-0eab-4c96-ae51-48c65a5b649c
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 12. GET /v1/accounts/me

```text
#12 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef0d6333-de62-4986-adfe-169b1a42f12c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef0d6333-de62-4986-adfe-169b1a42f12c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef0d6333-de62-4986-adfe-169b1a42f12c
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 13. GET /v1/accounts/me

```text
#13 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9c4b58a-59fe-4c83-9626-0427e30311da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9c4b58a-59fe-4c83-9626-0427e30311da
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9c4b58a-59fe-4c83-9626-0427e30311da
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 14. GET /v1/accounts/me

```text
#14 GET http://localhost:7070/v1/accounts/me
correlation: qa-c0ec21c7-b63a-46bb-839b-99f84d75e807

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0ec21c7-b63a-46bb-839b-99f84d75e807
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0ec21c7-b63a-46bb-839b-99f84d75e807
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 15. GET /v1/accounts/me

```text
#15 GET http://localhost:7070/v1/accounts/me
correlation: qa-943174d4-9cb2-432f-b0a8-410addae3137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-943174d4-9cb2-432f-b0a8-410addae3137
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-943174d4-9cb2-432f-b0a8-410addae3137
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 16. GET /v1/accounts/me

```text
#16 GET http://localhost:7070/v1/accounts/me
correlation: qa-88a2a92c-33e1-4e96-9ed1-677e183a6660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88a2a92c-33e1-4e96-9ed1-677e183a6660
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-88a2a92c-33e1-4e96-9ed1-677e183a6660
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 17. GET /v1/accounts/me

```text
#17 GET http://localhost:7070/v1/accounts/me
correlation: qa-d9c44858-b0f8-4c9d-8cea-801d79617a89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9c44858-b0f8-4c9d-8cea-801d79617a89
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9c44858-b0f8-4c9d-8cea-801d79617a89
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 18. GET /v1/accounts/me

```text
#18 GET http://localhost:7070/v1/accounts/me
correlation: qa-3fe594fe-21d0-44ee-b495-a86e4dc96f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe594fe-21d0-44ee-b495-a86e4dc96f98
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fe594fe-21d0-44ee-b495-a86e4dc96f98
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 19. GET /v1/accounts/me

```text
#19 GET http://localhost:7070/v1/accounts/me
correlation: qa-26f5d86b-a7e1-4781-8f90-d288ab31ebe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f5d86b-a7e1-4781-8f90-d288ab31ebe4
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-26f5d86b-a7e1-4781-8f90-d288ab31ebe4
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 20. GET /v1/accounts/me

```text
#20 GET http://localhost:7070/v1/accounts/me
correlation: qa-542b6e85-63c0-4bf9-a288-306613faff86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-542b6e85-63c0-4bf9-a288-306613faff86
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-542b6e85-63c0-4bf9-a288-306613faff86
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 21. GET /v1/accounts/me

```text
#21 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef751da7-31a7-4932-a25c-6684a3526018

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef751da7-31a7-4932-a25c-6684a3526018
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef751da7-31a7-4932-a25c-6684a3526018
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 22. GET /v1/accounts/me

```text
#22 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7defd6b-6998-4ec2-b444-8546f0c31dba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7defd6b-6998-4ec2-b444-8546f0c31dba
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7defd6b-6998-4ec2-b444-8546f0c31dba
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 23. GET /v1/accounts/me

```text
#23 GET http://localhost:7070/v1/accounts/me
correlation: qa-460c3677-2825-4f2a-9a16-45ad4a9bd815

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-460c3677-2825-4f2a-9a16-45ad4a9bd815
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-460c3677-2825-4f2a-9a16-45ad4a9bd815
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 24. GET /v1/accounts/me

```text
#24 GET http://localhost:7070/v1/accounts/me
correlation: qa-47b3bf33-332f-44d4-b221-7949ed4741ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47b3bf33-332f-44d4-b221-7949ed4741ec
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-47b3bf33-332f-44d4-b221-7949ed4741ec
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 25. GET /v1/accounts/me

```text
#25 GET http://localhost:7070/v1/accounts/me
correlation: qa-1b0c4681-f8bb-4833-b1eb-e25a2c7643dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b0c4681-f8bb-4833-b1eb-e25a2c7643dd
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b0c4681-f8bb-4833-b1eb-e25a2c7643dd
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 26. GET /v1/accounts/me

```text
#26 GET http://localhost:7070/v1/accounts/me
correlation: qa-61ae10af-ec58-478d-b86b-8f8898a13a6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61ae10af-ec58-478d-b86b-8f8898a13a6f
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-61ae10af-ec58-478d-b86b-8f8898a13a6f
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 27. GET /v1/accounts/me

```text
#27 GET http://localhost:7070/v1/accounts/me
correlation: qa-78dc18de-4de5-48cd-ac64-7c1a8b5fbfce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78dc18de-4de5-48cd-ac64-7c1a8b5fbfce
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-78dc18de-4de5-48cd-ac64-7c1a8b5fbfce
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 28. GET /v1/accounts/me

```text
#28 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d75984a-fcf4-4f4c-b4a6-962e20a1d506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d75984a-fcf4-4f4c-b4a6-962e20a1d506
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d75984a-fcf4-4f4c-b4a6-962e20a1d506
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 29. GET /v1/accounts/me

```text
#29 GET http://localhost:7070/v1/accounts/me
correlation: qa-cd93f105-62a4-43ab-9709-ece9689b54d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd93f105-62a4-43ab-9709-ece9689b54d1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd93f105-62a4-43ab-9709-ece9689b54d1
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 30. GET /v1/accounts/me

```text
#30 GET http://localhost:7070/v1/accounts/me
correlation: qa-2dd3da37-081e-4609-95f6-62c02fc9f347

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dd3da37-081e-4609-95f6-62c02fc9f347
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dd3da37-081e-4609-95f6-62c02fc9f347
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 31. GET /v1/accounts/me

```text
#31 GET http://localhost:7070/v1/accounts/me
correlation: qa-3355a244-57c4-4876-959e-043ac7328316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3355a244-57c4-4876-959e-043ac7328316
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-3355a244-57c4-4876-959e-043ac7328316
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 32. GET /v1/accounts/me

```text
#32 GET http://localhost:7070/v1/accounts/me
correlation: qa-e95b377f-577e-4777-ab87-d6851cfe3e5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e95b377f-577e-4777-ab87-d6851cfe3e5d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e95b377f-577e-4777-ab87-d6851cfe3e5d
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 33. GET /v1/accounts/me

```text
#33 GET http://localhost:7070/v1/accounts/me
correlation: qa-a68f9269-9018-487d-bfa3-65bef0a82c2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68f9269-9018-487d-bfa3-65bef0a82c2b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68f9269-9018-487d-bfa3-65bef0a82c2b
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 34. GET /v1/accounts/me

```text
#34 GET http://localhost:7070/v1/accounts/me
correlation: qa-12df6f3d-c54d-449e-b6a0-5eab6596c330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12df6f3d-c54d-449e-b6a0-5eab6596c330
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-12df6f3d-c54d-449e-b6a0-5eab6596c330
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 35. GET /v1/accounts/me

```text
#35 GET http://localhost:7070/v1/accounts/me
correlation: qa-5614e23f-1cd3-4a1a-9026-511ffb007cd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5614e23f-1cd3-4a1a-9026-511ffb007cd8
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5614e23f-1cd3-4a1a-9026-511ffb007cd8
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 36. GET /v1/accounts/me

```text
#36 GET http://localhost:7070/v1/accounts/me
correlation: qa-1234be7e-7902-464d-b818-bb3194f84774

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1234be7e-7902-464d-b818-bb3194f84774
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1234be7e-7902-464d-b818-bb3194f84774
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 37. GET /v1/accounts/me

```text
#37 GET http://localhost:7070/v1/accounts/me
correlation: qa-82497e4f-5795-47e7-90b1-c9b1dad90678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82497e4f-5795-47e7-90b1-c9b1dad90678
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-82497e4f-5795-47e7-90b1-c9b1dad90678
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 38. GET /v1/accounts/me

```text
#38 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4099404-a022-40a6-8e56-0d0482e32c4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4099404-a022-40a6-8e56-0d0482e32c4c
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4099404-a022-40a6-8e56-0d0482e32c4c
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 39. GET /v1/accounts/me

```text
#39 GET http://localhost:7070/v1/accounts/me
correlation: qa-07757cec-6d40-4b94-9ebf-7fc3d0afc76b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07757cec-6d40-4b94-9ebf-7fc3d0afc76b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-07757cec-6d40-4b94-9ebf-7fc3d0afc76b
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 40. GET /v1/accounts/me

```text
#40 GET http://localhost:7070/v1/accounts/me
correlation: qa-18d5a975-7f97-4391-802c-0266aaeb1bee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18d5a975-7f97-4391-802c-0266aaeb1bee
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-18d5a975-7f97-4391-802c-0266aaeb1bee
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 41. GET /v1/accounts/me

```text
#41 GET http://localhost:7070/v1/accounts/me
correlation: qa-17c47273-f6c7-4ee9-bd38-b2506318e2bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c47273-f6c7-4ee9-bd38-b2506318e2bf
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-17c47273-f6c7-4ee9-bd38-b2506318e2bf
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 42. GET /v1/accounts/me

```text
#42 GET http://localhost:7070/v1/accounts/me
correlation: qa-948c67ff-1e05-4e5e-b5dd-308f44b72bf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-948c67ff-1e05-4e5e-b5dd-308f44b72bf5
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-948c67ff-1e05-4e5e-b5dd-308f44b72bf5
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 43. GET /v1/accounts/me

```text
#43 GET http://localhost:7070/v1/accounts/me
correlation: qa-d523e9f4-259f-4476-8a44-a1e9e3ff19d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d523e9f4-259f-4476-8a44-a1e9e3ff19d5
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d523e9f4-259f-4476-8a44-a1e9e3ff19d5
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 44. GET /v1/accounts/me

```text
#44 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e4a78a3-1740-469e-85c6-51e6b1a9230e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e4a78a3-1740-469e-85c6-51e6b1a9230e
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e4a78a3-1740-469e-85c6-51e6b1a9230e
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 45. GET /v1/accounts/me

```text
#45 GET http://localhost:7070/v1/accounts/me
correlation: qa-a7222fb6-5056-4ed9-bc5b-cbdeb43c1d71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7222fb6-5056-4ed9-bc5b-cbdeb43c1d71
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7222fb6-5056-4ed9-bc5b-cbdeb43c1d71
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 46. GET /v1/accounts/me

```text
#46 GET http://localhost:7070/v1/accounts/me
correlation: qa-02900597-b313-4321-a53b-dbf91aba5f29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02900597-b313-4321-a53b-dbf91aba5f29
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-02900597-b313-4321-a53b-dbf91aba5f29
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 47. GET /v1/accounts/me

```text
#47 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad3d3bbe-9127-4699-a9ae-58fd294e2ca5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad3d3bbe-9127-4699-a9ae-58fd294e2ca5
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad3d3bbe-9127-4699-a9ae-58fd294e2ca5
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 48. GET /v1/accounts/me

```text
#48 GET http://localhost:7070/v1/accounts/me
correlation: qa-00d134cd-b785-4cd9-b291-afb3e3ae817d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00d134cd-b785-4cd9-b291-afb3e3ae817d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-00d134cd-b785-4cd9-b291-afb3e3ae817d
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 49. GET /v1/accounts/me

```text
#49 GET http://localhost:7070/v1/accounts/me
correlation: qa-7dce066f-da2b-4795-b182-61faa86fdde1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dce066f-da2b-4795-b182-61faa86fdde1
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dce066f-da2b-4795-b182-61faa86fdde1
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 50. GET /v1/accounts/me

```text
#50 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1326b32-7d85-44ca-8497-5ca0870b042d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1326b32-7d85-44ca-8497-5ca0870b042d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1326b32-7d85-44ca-8497-5ca0870b042d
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 51. GET /v1/accounts/me

```text
#51 GET http://localhost:7070/v1/accounts/me
correlation: qa-9e4c4b00-17f0-4593-8c92-20b9dfb4cd00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e4c4b00-17f0-4593-8c92-20b9dfb4cd00
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e4c4b00-17f0-4593-8c92-20b9dfb4cd00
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 52. GET /v1/accounts/me

```text
#52 GET http://localhost:7070/v1/accounts/me
correlation: qa-b04e490e-959f-41aa-9b2d-4a2f0d9e1ac7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b04e490e-959f-41aa-9b2d-4a2f0d9e1ac7
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b04e490e-959f-41aa-9b2d-4a2f0d9e1ac7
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 53. GET /v1/accounts/me

```text
#53 GET http://localhost:7070/v1/accounts/me
correlation: qa-8f1a95d6-f9a7-461e-acc0-5aff3e8d3bff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f1a95d6-f9a7-461e-acc0-5aff3e8d3bff
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f1a95d6-f9a7-461e-acc0-5aff3e8d3bff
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 54. GET /v1/accounts/me

```text
#54 GET http://localhost:7070/v1/accounts/me
correlation: qa-8553c673-923f-4944-b325-90f954e66ee8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8553c673-923f-4944-b325-90f954e66ee8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8553c673-923f-4944-b325-90f954e66ee8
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 55. GET /v1/accounts/me

```text
#55 GET http://localhost:7070/v1/accounts/me
correlation: qa-e021beee-a153-45ec-be64-4de7c667925b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e021beee-a153-45ec-be64-4de7c667925b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e021beee-a153-45ec-be64-4de7c667925b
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 56. GET /v1/accounts/me

```text
#56 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f644a6a-5e86-44bb-b890-d3dfbdc3d95a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f644a6a-5e86-44bb-b890-d3dfbdc3d95a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f644a6a-5e86-44bb-b890-d3dfbdc3d95a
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 57. GET /v1/accounts/me

```text
#57 GET http://localhost:7070/v1/accounts/me
correlation: qa-532764e8-1948-4cff-9378-d93d296e0d88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-532764e8-1948-4cff-9378-d93d296e0d88
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-532764e8-1948-4cff-9378-d93d296e0d88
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 58. GET /v1/accounts/me

```text
#58 GET http://localhost:7070/v1/accounts/me
correlation: qa-23dc0bd1-e05c-472f-af6a-0392a8239c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23dc0bd1-e05c-472f-af6a-0392a8239c83
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-23dc0bd1-e05c-472f-af6a-0392a8239c83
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 59. GET /v1/accounts/me

```text
#59 GET http://localhost:7070/v1/accounts/me
correlation: qa-399b3868-7282-41ea-816e-32407db55432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-399b3868-7282-41ea-816e-32407db55432
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-399b3868-7282-41ea-816e-32407db55432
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 60. GET /v1/accounts/me

```text
#60 GET http://localhost:7070/v1/accounts/me
correlation: qa-561a5c67-fdef-43b8-aede-20a6b90864c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-561a5c67-fdef-43b8-aede-20a6b90864c0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-561a5c67-fdef-43b8-aede-20a6b90864c0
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 61. GET /v1/accounts/me

```text
#61 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c783041-3d9e-409a-b368-9c561e21e967

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c783041-3d9e-409a-b368-9c561e21e967
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c783041-3d9e-409a-b368-9c561e21e967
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 62. GET /v1/accounts/me

```text
#62 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea9bcbc3-cd0f-40af-a33f-543d0c117509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9bcbc3-cd0f-40af-a33f-543d0c117509
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea9bcbc3-cd0f-40af-a33f-543d0c117509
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 63. GET /v1/accounts/me

```text
#63 GET http://localhost:7070/v1/accounts/me
correlation: qa-3df96fd3-be0c-45f1-8746-023788993a66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3df96fd3-be0c-45f1-8746-023788993a66
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3df96fd3-be0c-45f1-8746-023788993a66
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 10 second(s).","instance":"/v1/accounts/me","correlationId":"qa-3df96fd3-be0c-45f1-8746-023788993a66"}
```

## 64. GET /v1/accounts/me

```text
#64 GET http://localhost:7070/v1/accounts/me
correlation: qa-98d29eeb-61d9-40c3-924d-0c20685fdf20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98d29eeb-61d9-40c3-924d-0c20685fdf20
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-98d29eeb-61d9-40c3-924d-0c20685fdf20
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-98d29eeb-61d9-40c3-924d-0c20685fdf20"}
```

## 65. GET /v1/accounts/me

```text
#65 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3876191-bdf6-4a78-bd5c-2c07da395ef2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3876191-bdf6-4a78-bd5c-2c07da395ef2
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3876191-bdf6-4a78-bd5c-2c07da395ef2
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 9 second(s).","instance":"/v1/accounts/me","correlationId":"qa-b3876191-bdf6-4a78-bd5c-2c07da395ef2"}
```

## 66. GET /v1/accounts/me

```text
#66 GET http://localhost:7070/v1/accounts/me
correlation: qa-644b60dc-70cf-455c-93c9-f72f85dc7e0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-644b60dc-70cf-455c-93c9-f72f85dc7e0c
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-644b60dc-70cf-455c-93c9-f72f85dc7e0c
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-644b60dc-70cf-455c-93c9-f72f85dc7e0c"}
```

## 67. GET /v1/accounts/me

```text
#67 GET http://localhost:7070/v1/accounts/me
correlation: qa-819fc9b5-9c41-42b3-8474-1f0621ffdec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-819fc9b5-9c41-42b3-8474-1f0621ffdec6
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-819fc9b5-9c41-42b3-8474-1f0621ffdec6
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 8 second(s).","instance":"/v1/accounts/me","correlationId":"qa-819fc9b5-9c41-42b3-8474-1f0621ffdec6"}
```

## 68. GET /v1/accounts/me

```text
#68 GET http://localhost:7070/v1/accounts/me
correlation: qa-bf7b41ce-fee4-4d34-9ea2-5ede8c03aabb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf7b41ce-fee4-4d34-9ea2-5ede8c03aabb
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf7b41ce-fee4-4d34-9ea2-5ede8c03aabb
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 7 second(s).","instance":"/v1/accounts/me","correlationId":"qa-bf7b41ce-fee4-4d34-9ea2-5ede8c03aabb"}
```

## 69. GET /v1/accounts/me

```text
#69 GET http://localhost:7070/v1/accounts/me
correlation: qa-4d8b4d99-ffdd-4e11-92e8-3e5c6aecc9de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d8b4d99-ffdd-4e11-92e8-3e5c6aecc9de
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d8b4d99-ffdd-4e11-92e8-3e5c6aecc9de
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-4d8b4d99-ffdd-4e11-92e8-3e5c6aecc9de"}
```

## 70. GET /v1/accounts/me

```text
#70 GET http://localhost:7070/v1/accounts/me
correlation: qa-0bb5b363-c1a3-422d-9d00-f104be9f49ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bb5b363-c1a3-422d-9d00-f104be9f49ad
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bb5b363-c1a3-422d-9d00-f104be9f49ad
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 6 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0bb5b363-c1a3-422d-9d00-f104be9f49ad"}
```

## 71. GET /v1/accounts/me

```text
#71 GET http://localhost:7070/v1/accounts/me
correlation: qa-7739a078-c7a9-4970-89c2-5059b65c6089

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7739a078-c7a9-4970-89c2-5059b65c6089
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7739a078-c7a9-4970-89c2-5059b65c6089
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-7739a078-c7a9-4970-89c2-5059b65c6089"}
```

## 72. GET /v1/accounts/me

```text
#72 GET http://localhost:7070/v1/accounts/me
correlation: qa-39477521-b928-4e9d-91bc-926d66ad7a89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39477521-b928-4e9d-91bc-926d66ad7a89
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39477521-b928-4e9d-91bc-926d66ad7a89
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 5 second(s).","instance":"/v1/accounts/me","correlationId":"qa-39477521-b928-4e9d-91bc-926d66ad7a89"}
```

## 73. GET /v1/accounts/me

```text
#73 GET http://localhost:7070/v1/accounts/me
correlation: qa-acbeadd3-fb15-4df0-8ddb-2aaf94abc065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acbeadd3-fb15-4df0-8ddb-2aaf94abc065
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:32:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-acbeadd3-fb15-4df0-8ddb-2aaf94abc065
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-acbeadd3-fb15-4df0-8ddb-2aaf94abc065"}
```

## 74. GET /v1/accounts/me

```text
#74 GET http://localhost:7070/v1/accounts/me
correlation: qa-e7ac036c-10f2-46da-ac8f-aa0dda5381cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7ac036c-10f2-46da-ac8f-aa0dda5381cd
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7ac036c-10f2-46da-ac8f-aa0dda5381cd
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 4 second(s).","instance":"/v1/accounts/me","correlationId":"qa-e7ac036c-10f2-46da-ac8f-aa0dda5381cd"}
```

## 75. GET /v1/accounts/me

```text
#75 GET http://localhost:7070/v1/accounts/me
correlation: qa-434c726b-30f3-4bf3-9ba4-ebc30605b390

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-434c726b-30f3-4bf3-9ba4-ebc30605b390
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-434c726b-30f3-4bf3-9ba4-ebc30605b390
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-434c726b-30f3-4bf3-9ba4-ebc30605b390"}
```

## 76. GET /v1/accounts/me

```text
#76 GET http://localhost:7070/v1/accounts/me
correlation: qa-0e576402-39c6-4d87-9b23-e760ff126769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e576402-39c6-4d87-9b23-e760ff126769
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e576402-39c6-4d87-9b23-e760ff126769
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 3 second(s).","instance":"/v1/accounts/me","correlationId":"qa-0e576402-39c6-4d87-9b23-e760ff126769"}
```

## 77. GET /v1/accounts/me

```text
#77 GET http://localhost:7070/v1/accounts/me
correlation: qa-58340220-b60f-4626-a3c7-47bb97b0b125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58340220-b60f-4626-a3c7-47bb97b0b125
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58340220-b60f-4626-a3c7-47bb97b0b125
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-58340220-b60f-4626-a3c7-47bb97b0b125"}
```

## 78. GET /v1/accounts/me

```text
#78 GET http://localhost:7070/v1/accounts/me
correlation: qa-ea05807b-dd6d-49cc-a387-da22d5256cf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea05807b-dd6d-49cc-a387-da22d5256cf7
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea05807b-dd6d-49cc-a387-da22d5256cf7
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 2 second(s).","instance":"/v1/accounts/me","correlationId":"qa-ea05807b-dd6d-49cc-a387-da22d5256cf7"}
```

## 79. GET /v1/accounts/me

```text
#79 GET http://localhost:7070/v1/accounts/me
correlation: qa-fa47bdf7-a08e-4415-b29a-7c1571b86c4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa47bdf7-a08e-4415-b29a-7c1571b86c4b
Content-Type: application/json

--- response: 429 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa47bdf7-a08e-4415-b29a-7c1571b86c4b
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-fa47bdf7-a08e-4415-b29a-7c1571b86c4b"}
```

## 80. GET /v1/accounts/me

```text
#80 GET http://localhost:7070/v1/accounts/me
correlation: qa-62d5d5e3-3178-4f0e-b2fd-a0c20884b3e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62d5d5e3-3178-4f0e-b2fd-a0c20884b3e3
Content-Type: application/json

--- response: 429 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62d5d5e3-3178-4f0e-b2fd-a0c20884b3e3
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

{"type":"https://reference-service.example/problems/rate-limited","title":"Too many requests","status":429,"detail":"Slow down; retry after 1 second(s).","instance":"/v1/accounts/me","correlationId":"qa-62d5d5e3-3178-4f0e-b2fd-a0c20884b3e3"}
```

## 81. GET /v1/accounts/me

```text
#81 GET http://localhost:7070/v1/accounts/me
correlation: qa-35634165-2264-40c5-8a00-e953d47ba4a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35634165-2264-40c5-8a00-e953d47ba4a3
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-35634165-2264-40c5-8a00-e953d47ba4a3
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

{"id":"acc_e8eab053-6bcd-4c5f-b541-922e4e9a0d90","handle":"qa-6aec2e4212bc","displayName":"QA 6aec2e4212bc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.362166359Z"}
```

## 82. DELETE /v1/accounts/me

```text
#82 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79d76182-34f8-466d-bb76-2031e49b61ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d76182-34f8-466d-bb76-2031e49b61ea
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79d76182-34f8-466d-bb76-2031e49b61ea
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
correlation: qa-8366ca42-d685-4bf7-9542-515aac26633f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8366ca42-d685-4bf7-9542-515aac26633f
Content-Type: application/json

--- request body ---
{"handle":"qa-6aec2e4212bc","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8366ca42-d685-4bf7-9542-515aac26633f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8366ca42-d685-4bf7-9542-515aac26633f"}
```
