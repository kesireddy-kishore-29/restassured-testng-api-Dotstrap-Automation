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
| 1 | `POST /booking` | 200 | 257 | `qa-40a79d07-2795-4ab1-89f9-72f71e5ce07d` |
| 2 | `DELETE /booking/{id}` | 201 | 266 | `qa-18488aca-54c7-4160-8d6b-93d475a2b0a5` |
| 3 | `GET /booking/{id}` | 404 | 144 | `qa-83dc2cf2-93db-49f3-9be1-8225057f19bd` |
| 4 | `GET /booking/{id}` | 404 | 140 | `qa-0d41dd5d-43e2-4f92-b66b-1da6a51a6cba` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-40a79d07-2795-4ab1-89f9-72f71e5ce07d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40a79d07-2795-4ab1-89f9-72f71e5ce07d
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-ea7c225b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 257 ms ---
Content-Length: 204
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"cc-cvaE5jmaG8XZx/G/H8rBjKoQC3o"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":293,"booking":{"firstname":"QA","lastname":"Guest-ea7c225b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/293
correlation: qa-18488aca-54c7-4160-8d6b-93d475a2b0a5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-18488aca-54c7-4160-8d6b-93d475a2b0a5
Content-Type: application/json

--- response: 201 in 266 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/293
correlation: qa-83dc2cf2-93db-49f3-9be1-8225057f19bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83dc2cf2-93db-49f3-9be1-8225057f19bd
Content-Type: application/json

--- response: 404 in 144 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/293
correlation: qa-0d41dd5d-43e2-4f92-b66b-1da6a51a6cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d41dd5d-43e2-4f92-b66b-1da6a51a6cba
Content-Type: application/json

--- response: 404 in 140 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:40 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153500"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QElb%2BMaVb6zjBWkhHlkts66zRObyJL%2BEQjGI4ImgJlo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153500"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
