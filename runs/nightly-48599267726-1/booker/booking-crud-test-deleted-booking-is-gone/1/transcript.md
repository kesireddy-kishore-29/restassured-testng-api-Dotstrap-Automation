# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 533 | `qa-68440be9-8fba-41a8-bd26-4cd7b93c32de` |
| 2 | `POST /auth` | 200 | 31 | `qa-b2e63315-ac1c-4a96-8e87-95a9eaf022a8` |
| 3 | `DELETE /booking/{id}` | 201 | 24 | `qa-fc19a5bd-3b23-4672-bee5-4c00a6d0c23c` |
| 4 | `GET /booking/{id}` | 404 | 43 | `qa-b57ae862-2af1-47a5-b0fa-71b9374266ef` |
| 5 | `GET /booking/{id}` | 404 | 28 | `qa-d2ab0254-b343-4e6c-a0ad-4d34f5258e4d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-68440be9-8fba-41a8-bd26-4cd7b93c32de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68440be9-8fba-41a8-bd26-4cd7b93c32de
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-187ece57","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}

--- response: 200 in 533 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:17 GMT
Etag: W/"cd-0HLz9rmJfFBRvLQXMYrAgz/ht0s"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921897"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921897"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3830,"booking":{"firstname":"QA","lastname":"Guest-187ece57","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}}
```

## 2. POST /auth

```text
#2 POST https://restful-booker.herokuapp.com/auth
correlation: qa-b2e63315-ac1c-4a96-8e87-95a9eaf022a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2e63315-ac1c-4a96-8e87-95a9eaf022a8
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 31 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:17 GMT
Etag: W/"1b-A0+gZp0f56hXnre4sdrwrQtGunI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921897"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921897"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3830
correlation: qa-fc19a5bd-3b23-4672-bee5-4c00a6d0c23c

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-fc19a5bd-3b23-4672-bee5-4c00a6d0c23c
Content-Type: application/json

--- response: 201 in 24 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:17 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921897"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=czPmnV%2FDIpsYVsTt2KwaI7YL25HXoSSE%2F8KqwHoFwwM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921897"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3830
correlation: qa-b57ae862-2af1-47a5-b0fa-71b9374266ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b57ae862-2af1-47a5-b0fa-71b9374266ef
Content-Type: application/json

--- response: 404 in 43 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3830
correlation: qa-d2ab0254-b343-4e6c-a0ad-4d34f5258e4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2ab0254-b343-4e6c-a0ad-4d34f5258e4d
Content-Type: application/json

--- response: 404 in 28 ms ---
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
