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
| 1 | `POST /booking` | 200 | 249 | `qa-ffd45d01-82ca-40b0-b12d-72b34264a4dd` |
| 2 | `GET /booking/{id}` | 200 | 261 | `qa-5a8cb248-7e6e-4123-8ab2-e1f97a9167f2` |
| 3 | `POST /auth` | 200 | 242 | `qa-0e1190f5-1e3f-4b34-bc7e-a7a2a2af0297` |
| 4 | `DELETE /booking/{id}` | 201 | 257 | `qa-229a2186-e5cf-4343-9bea-7a69547c5752` |
| 5 | `GET /booking/{id}` | 404 | 240 | `qa-ef5ab031-638d-4564-876c-d7d3f5481937` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-ffd45d01-82ca-40b0-b12d-72b34264a4dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffd45d01-82ca-40b0-b12d-72b34264a4dd
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-58124ea6","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Late check-in"}

--- response: 200 in 249 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"d2-FHcMa0rit+wXdGFzXLLuyRYT+oE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1490,"booking":{"firstname":"Ada","lastname":"Guest-58124ea6","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/1490
correlation: qa-5a8cb248-7e6e-4123-8ab2-e1f97a9167f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a8cb248-7e6e-4123-8ab2-e1f97a9167f2
Content-Type: application/json

--- response: 200 in 261 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"b5-YHSi1An9SlTss2sBpyWMSjIM4io"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-58124ea6","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-04","checkout":"2027-01-07"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-0e1190f5-1e3f-4b34-bc7e-a7a2a2af0297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e1190f5-1e3f-4b34-bc7e-a7a2a2af0297
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 242 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"1b-tPXZgX9iEZeLxNFHnPNNqfoC9TU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/1490
correlation: qa-229a2186-e5cf-4343-9bea-7a69547c5752

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-229a2186-e5cf-4343-9bea-7a69547c5752
Content-Type: application/json

--- response: 201 in 257 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:50 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468030"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=MD7VvFUBr5ujNsRqh0dSE4G58M%2BTcG9Jwdqq966mWL4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468030"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/1490
correlation: qa-ef5ab031-638d-4564-876c-d7d3f5481937

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef5ab031-638d-4564-876c-d7d3f5481937
Content-Type: application/json

--- response: 404 in 240 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 05 Dec 2026 10:53:51 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796468031"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FhVKz8JRa6tHj%2BbHeE5dr5rfFovjtR4u7nfMX%2BmM%2F60%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796468031"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
