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
| 1 | `POST /booking` | 200 | 118 | `qa-00648002-e338-4c36-946e-29c11185b43d` |
| 2 | `GET /booking/{id}` | 200 | 114 | `qa-1c00a46e-42ae-47ab-82e8-3ef7dfc1f0b7` |
| 3 | `POST /auth` | 200 | 109 | `qa-c8bf7e88-5fbe-4681-b9e1-a16617c5f2c3` |
| 4 | `DELETE /booking/{id}` | 201 | 93 | `qa-f46b2e4e-69a2-4dd8-b4e4-799ac65cc8da` |
| 5 | `GET /booking/{id}` | 404 | 115 | `qa-b7d28565-3ebc-461c-91f5-0c53cabc319b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-00648002-e338-4c36-946e-29c11185b43d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00648002-e338-4c36-946e-29c11185b43d
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-d90dee3f","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Late check-in"}

--- response: 200 in 118 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"d0-2fgddBaaDuyZXZx45WfJ+8zdxIk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":86,"booking":{"firstname":"Ada","lastname":"Guest-d90dee3f","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/86
correlation: qa-1c00a46e-42ae-47ab-82e8-3ef7dfc1f0b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c00a46e-42ae-47ab-82e8-3ef7dfc1f0b7
Content-Type: application/json

--- response: 200 in 114 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"b5-TypugwzUN0QGwDtDO6Ybg/gWXR8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-d90dee3f","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-c8bf7e88-5fbe-4681-b9e1-a16617c5f2c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8bf7e88-5fbe-4681-b9e1-a16617c5f2c3
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 109 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"1b-eLqCMYBExGHyoZUciNjNS/2hB7Y"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/86
correlation: qa-f46b2e4e-69a2-4dd8-b4e4-799ac65cc8da

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f46b2e4e-69a2-4dd8-b4e4-799ac65cc8da
Content-Type: application/json

--- response: 201 in 93 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/86
correlation: qa-b7d28565-3ebc-461c-91f5-0c53cabc319b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7d28565-3ebc-461c-91f5-0c53cabc319b
Content-Type: application/json

--- response: 404 in 115 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
