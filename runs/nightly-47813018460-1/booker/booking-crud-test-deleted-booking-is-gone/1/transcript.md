# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 28 | `qa-3aa8d919-549d-4a5f-b60a-d952c0b94fe8` |
| 2 | `DELETE /booking/{id}` | 201 | 34 | `qa-d5000f37-603b-4cfc-b327-3feb88dd78b0` |
| 3 | `GET /booking/{id}` | 404 | 21 | `qa-ea219303-ac8b-4570-92c2-3b41128b5fbe` |
| 4 | `GET /booking/{id}` | 404 | 21 | `qa-27ba67a7-1ff9-4888-8055-fee31fc823e2` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3aa8d919-549d-4a5f-b60a-d952c0b94fe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3aa8d919-549d-4a5f-b60a-d952c0b94fe8
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-ee348e18","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}

--- response: 200 in 28 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"cd-POcMo7IUWmsG0AgPmdxzulO+/4k"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2333,"booking":{"firstname":"QA","lastname":"Guest-ee348e18","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/2333
correlation: qa-d5000f37-603b-4cfc-b327-3feb88dd78b0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d5000f37-603b-4cfc-b327-3feb88dd78b0
Content-Type: application/json

--- response: 201 in 34 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2333
correlation: qa-ea219303-ac8b-4570-92c2-3b41128b5fbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea219303-ac8b-4570-92c2-3b41128b5fbe
Content-Type: application/json

--- response: 404 in 21 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2333
correlation: qa-27ba67a7-1ff9-4888-8055-fee31fc823e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27ba67a7-1ff9-4888-8055-fee31fc823e2
Content-Type: application/json

--- response: 404 in 21 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
