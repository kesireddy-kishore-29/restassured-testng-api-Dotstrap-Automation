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
| 1 | `POST /booking` | 200 | 36 | `qa-9fbb154e-4f08-4f26-8ce7-fe5f153a26c2` |
| 2 | `GET /booking/{id}` | 200 | 33 | `qa-f698c177-eb03-40ef-b5ab-3d0658795041` |
| 3 | `POST /auth` | 200 | 45 | `qa-f62a3d12-4581-4f8d-aadf-3f176dafdde8` |
| 4 | `DELETE /booking/{id}` | 201 | 34 | `qa-1961f3c8-ac73-482f-bb6b-f8fd8b0d4305` |
| 5 | `GET /booking/{id}` | 404 | 41 | `qa-82ffd0b6-582c-462f-8f05-aa27016a5419` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-9fbb154e-4f08-4f26-8ce7-fe5f153a26c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fbb154e-4f08-4f26-8ce7-fe5f153a26c2
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-ababe354","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Late check-in"}

--- response: 200 in 36 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"d2-bgJGBYRw52whQ3vlpx3QNj3XQ4w"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3723,"booking":{"firstname":"Ada","lastname":"Guest-ababe354","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/3723
correlation: qa-f698c177-eb03-40ef-b5ab-3d0658795041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f698c177-eb03-40ef-b5ab-3d0658795041
Content-Type: application/json

--- response: 200 in 33 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"b5-P9UFwllsaj2kAwlwFUrCe0w1JGg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-ababe354","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-17","checkout":"2027-01-20"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-f62a3d12-4581-4f8d-aadf-3f176dafdde8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f62a3d12-4581-4f8d-aadf-3f176dafdde8
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 45 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"1b-C0sT3fdM7qf3hYNYlS8eGypx/cc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3723
correlation: qa-1961f3c8-ac73-482f-bb6b-f8fd8b0d4305

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1961f3c8-ac73-482f-bb6b-f8fd8b0d4305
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3723
correlation: qa-82ffd0b6-582c-462f-8f05-aa27016a5419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82ffd0b6-582c-462f-8f05-aa27016a5419
Content-Type: application/json

--- response: 404 in 41 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 18 Dec 2026 08:27:57 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797582477"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pYPuKkXgP7WpeaTlz47Rf6zgUdSHIHY1IJXichUDLIE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797582477"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
