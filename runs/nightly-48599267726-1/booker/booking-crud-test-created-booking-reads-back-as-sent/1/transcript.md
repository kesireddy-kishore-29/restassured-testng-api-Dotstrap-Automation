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
| 1 | `POST /booking` | 200 | 534 | `qa-5ed5a771-7aba-4a36-8ff6-3d4a27612c87` |
| 2 | `GET /booking/{id}` | 200 | 35 | `qa-ae9d1bb9-ddb7-490c-b44b-ca4e07fa600b` |
| 3 | `POST /auth` | 200 | 23 | `qa-073f27ce-97e9-4b0e-817c-7e8c0d9bdf2e` |
| 4 | `DELETE /booking/{id}` | 201 | 28 | `qa-2e76f74d-a5ed-4cc1-a43e-0f450d3b547a` |
| 5 | `GET /booking/{id}` | 404 | 26 | `qa-20bcbcea-a48d-441f-9ec4-7815f3b3ea9d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-5ed5a771-7aba-4a36-8ff6-3d4a27612c87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ed5a771-7aba-4a36-8ff6-3d4a27612c87
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-15aa4864","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Late check-in"}

--- response: 200 in 534 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:17 GMT
Etag: W/"d2-cvfkQP3UeX8FYC1YtwyGfO0MrEU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921897"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921897"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3829,"booking":{"firstname":"Ada","lastname":"Guest-15aa4864","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/3829
correlation: qa-ae9d1bb9-ddb7-490c-b44b-ca4e07fa600b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae9d1bb9-ddb7-490c-b44b-ca4e07fa600b
Content-Type: application/json

--- response: 200 in 35 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:17 GMT
Etag: W/"b5-Ny9xQMKMbg1DbUJ1XcYs7TD1EKo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921897"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921897"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-15aa4864","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-073f27ce-97e9-4b0e-817c-7e8c0d9bdf2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-073f27ce-97e9-4b0e-817c-7e8c0d9bdf2e
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 23 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"1b-fE5lWItbiJyhVJhAoqxa33BsHt8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3829
correlation: qa-2e76f74d-a5ed-4cc1-a43e-0f450d3b547a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-2e76f74d-a5ed-4cc1-a43e-0f450d3b547a
Content-Type: application/json

--- response: 201 in 28 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3829
correlation: qa-20bcbcea-a48d-441f-9ec4-7815f3b3ea9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20bcbcea-a48d-441f-9ec4-7815f3b3ea9d
Content-Type: application/json

--- response: 404 in 26 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
