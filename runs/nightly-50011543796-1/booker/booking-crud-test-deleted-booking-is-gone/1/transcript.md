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
| 1 | `POST /booking` | 200 | 106 | `qa-3decde80-e87b-4ae6-9ac5-d22ee3381bfb` |
| 2 | `DELETE /booking/{id}` | 201 | 116 | `qa-514895e6-2119-4008-9899-330eec84eb4a` |
| 3 | `GET /booking/{id}` | 404 | 111 | `qa-38401f86-4835-438a-b10b-24e5bd21af48` |
| 4 | `GET /booking/{id}` | 404 | 109 | `qa-c3327727-60d5-475a-988d-69b44021fda7` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-3decde80-e87b-4ae6-9ac5-d22ee3381bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3decde80-e87b-4ae6-9ac5-d22ee3381bfb
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-7d3d756b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}

--- response: 200 in 106 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"cd-/G1uF/DL2Q9RuWzI18QjO/ywiM4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2503,"booking":{"firstname":"QA","lastname":"Guest-7d3d756b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/2503
correlation: qa-514895e6-2119-4008-9899-330eec84eb4a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-514895e6-2119-4008-9899-330eec84eb4a
Content-Type: application/json

--- response: 201 in 116 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2503
correlation: qa-38401f86-4835-438a-b10b-24e5bd21af48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38401f86-4835-438a-b10b-24e5bd21af48
Content-Type: application/json

--- response: 404 in 111 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2503
correlation: qa-c3327727-60d5-475a-988d-69b44021fda7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3327727-60d5-475a-988d-69b44021fda7
Content-Type: application/json

--- response: 404 in 109 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:43 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496543"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=Pz8tw69WlXZCecbl3BgedujgsvflrjDSP6%2F5uOqO8Ok%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496543"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
