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
| 1 | `POST /booking` | 200 | 32 | `qa-f5e250dc-c22b-4d15-a150-fcf175ac218d` |
| 2 | `GET /booking/{id}` | 200 | 32 | `qa-e097e2d9-c9b1-4d65-8850-d2725867c235` |
| 3 | `POST /auth` | 200 | 33 | `qa-00e34f07-0c23-407d-afda-98655b3a5a05` |
| 4 | `DELETE /booking/{id}` | 201 | 27 | `qa-ac8f0604-28ae-4104-b5d2-567e77525bbc` |
| 5 | `GET /booking/{id}` | 404 | 29 | `qa-74fef5fd-9426-4ef8-bfec-3b43ab4a8f09` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-f5e250dc-c22b-4d15-a150-fcf175ac218d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5e250dc-c22b-4d15-a150-fcf175ac218d
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-7fcc009a","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Late check-in"}

--- response: 200 in 32 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"d2-vbjC5mIjtq5/3j5fPkbR2xwZF/8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2329,"booking":{"firstname":"Ada","lastname":"Guest-7fcc009a","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/2329
correlation: qa-e097e2d9-c9b1-4d65-8850-d2725867c235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e097e2d9-c9b1-4d65-8850-d2725867c235
Content-Type: application/json

--- response: 200 in 32 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"b5-6RDTkMweTfUmHkQ69thCEq2cz64"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-7fcc009a","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-06","checkout":"2027-01-09"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-00e34f07-0c23-407d-afda-98655b3a5a05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00e34f07-0c23-407d-afda-98655b3a5a05
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 33 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Mon, 07 Dec 2026 11:44:44 GMT
Etag: W/"1b-+6LXHbclRGE0evRgRA3J1n/jrZk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796643884"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=u72b9f9EGN5oAoEd2pOUcdlY7ASPErNuPWX%2Fx2wUbzw%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796643884"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2329
correlation: qa-ac8f0604-28ae-4104-b5d2-567e77525bbc

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ac8f0604-28ae-4104-b5d2-567e77525bbc
Content-Type: application/json

--- response: 201 in 27 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2329
correlation: qa-74fef5fd-9426-4ef8-bfec-3b43ab4a8f09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74fef5fd-9426-4ef8-bfec-3b43ab4a8f09
Content-Type: application/json

--- response: 404 in 29 ms ---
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
