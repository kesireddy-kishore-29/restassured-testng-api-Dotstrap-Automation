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
| 1 | `POST /booking` | 200 | 36 | `qa-e6221b70-737e-49cf-bee3-bf8a8a068658` |
| 2 | `DELETE /booking/{id}` | 201 | 34 | `qa-52ada6ed-4d39-4410-99d5-511ea9b44212` |
| 3 | `GET /booking/{id}` | 404 | 43 | `qa-cd0e6209-51ce-44d8-b895-1253ee7b411a` |
| 4 | `GET /booking/{id}` | 404 | 33 | `qa-99c070d5-c03e-4519-95ae-4afc70527aaf` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-e6221b70-737e-49cf-bee3-bf8a8a068658

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6221b70-737e-49cf-bee3-bf8a8a068658
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-2ea5379f","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}

--- response: 200 in 36 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"cd-2361//s0/r79OBVMm24+f0ijFsw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3726,"booking":{"firstname":"QA","lastname":"Guest-2ea5379f","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/3726
correlation: qa-52ada6ed-4d39-4410-99d5-511ea9b44212

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-52ada6ed-4d39-4410-99d5-511ea9b44212
Content-Type: application/json

--- response: 201 in 34 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3726
correlation: qa-cd0e6209-51ce-44d8-b895-1253ee7b411a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd0e6209-51ce-44d8-b895-1253ee7b411a
Content-Type: application/json

--- response: 404 in 43 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3726
correlation: qa-99c070d5-c03e-4519-95ae-4afc70527aaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99c070d5-c03e-4519-95ae-4afc70527aaf
Content-Type: application/json

--- response: 404 in 33 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:58 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582478"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Q8beXzrEfjFp4UVDWr%2Bl%2FyFIrGxc4i7JhETtCG%2F4pK0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582478"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
