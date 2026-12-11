# Transcript: A created booking reads back exactly as sent

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#createdBookingReadsBackAsSent` |
| Features | FEAT-BOOK-01, FEAT-BOOK-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 261 | `qa-8adc3d5b-c5eb-4ebf-aa1d-fc54c703e5c2` |
| 2 | `GET /booking/{id}` | 200 | 155 | `qa-1d7dda8d-d854-4c88-b28d-faf59fcf67c7` |
| 3 | `POST /auth` | 200 | 268 | `qa-2ff3d3bf-e99e-4cfd-bdbc-15e46cd22eeb` |
| 4 | `DELETE /booking/{id}` | 201 | 259 | `qa-aedcdd93-1905-40a9-9d31-c79021e6b5db` |
| 5 | `GET /booking/{id}` | 404 | 259 | `qa-9de0067f-5a00-43ab-af5b-c5e5a343cbc4` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-8adc3d5b-c5eb-4ebf-aa1d-fc54c703e5c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8adc3d5b-c5eb-4ebf-aa1d-fc54c703e5c2
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-09e9f150","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Late check-in"}

--- response: 200 in 261 ms ---
Content-Length: 209
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:38 GMT
Etag: W/"d1-c8uwRdmWIc09L9eyhw6DvV933SQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153498"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153498"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":276,"booking":{"firstname":"Ada","lastname":"Guest-09e9f150","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/276
correlation: qa-1d7dda8d-d854-4c88-b28d-faf59fcf67c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d7dda8d-d854-4c88-b28d-faf59fcf67c7
Content-Type: application/json

--- response: 200 in 155 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:38 GMT
Etag: W/"b5-H07Rqk2lxjigfGTPN0dw4FrQ3Uk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153498"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153498"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-09e9f150","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-2ff3d3bf-e99e-4cfd-bdbc-15e46cd22eeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ff3d3bf-e99e-4cfd-bdbc-15e46cd22eeb
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 268 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"1b-vITR+6l0qIywn4p0okMUsgpk/e4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/276
correlation: qa-aedcdd93-1905-40a9-9d31-c79021e6b5db

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-aedcdd93-1905-40a9-9d31-c79021e6b5db
Content-Type: application/json

--- response: 201 in 259 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/276
correlation: qa-9de0067f-5a00-43ab-af5b-c5e5a343cbc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de0067f-5a00-43ab-af5b-c5e5a343cbc4
Content-Type: application/json

--- response: 404 in 259 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
