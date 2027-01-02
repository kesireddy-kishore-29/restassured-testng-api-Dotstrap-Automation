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
| 1 | `POST /booking` | 200 | 24 | `qa-6099f000-1928-45b8-a927-46a259c72148` |
| 2 | `GET /booking/{id}` | 200 | 20 | `qa-0c8cefaf-84d0-42c3-af3a-2b7be7195052` |
| 3 | `POST /auth` | 200 | 21 | `qa-3492fd57-eea3-4868-874f-cef0e6b7a60d` |
| 4 | `DELETE /booking/{id}` | 201 | 20 | `qa-73545791-07aa-4e62-8439-ad209f65b4ca` |
| 5 | `GET /booking/{id}` | 404 | 24 | `qa-e1cb73eb-abf3-4ffb-b201-eed0c92df37d` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6099f000-1928-45b8-a927-46a259c72148

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6099f000-1928-45b8-a927-46a259c72148
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-b34779b9","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Late check-in"}

--- response: 200 in 24 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"d2-prDISlLjSOC6Z2n40MVzKQ0oAM0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4555,"booking":{"firstname":"Ada","lastname":"Guest-b34779b9","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/4555
correlation: qa-0c8cefaf-84d0-42c3-af3a-2b7be7195052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c8cefaf-84d0-42c3-af3a-2b7be7195052
Content-Type: application/json

--- response: 200 in 20 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"b5-bVkiquo6f16+YgADN3PdhOxrHJ8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-b34779b9","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-02-01","checkout":"2027-02-04"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-3492fd57-eea3-4868-874f-cef0e6b7a60d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3492fd57-eea3-4868-874f-cef0e6b7a60d
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 21 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"1b-/jQYJadbmsl5EIEWYQt5eitVK5w"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4555
correlation: qa-73545791-07aa-4e62-8439-ad209f65b4ca

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-73545791-07aa-4e62-8439-ad209f65b4ca
Content-Type: application/json

--- response: 201 in 20 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4555
correlation: qa-e1cb73eb-abf3-4ffb-b201-eed0c92df37d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1cb73eb-abf3-4ffb-b201-eed0c92df37d
Content-Type: application/json

--- response: 404 in 24 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 02 Jan 2027 09:19:42 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798881582"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pgFkG%2FzHesFpR1PnZX1C0In3Wws6tT2U9IMd5robj8E%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798881582"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
