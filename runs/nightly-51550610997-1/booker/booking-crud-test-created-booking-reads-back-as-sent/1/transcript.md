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
| 1 | `POST /booking` | 200 | 229 | `qa-2438f840-a8b7-4fdc-92ab-9a77baadd2a3` |
| 2 | `GET /booking/{id}` | 200 | 231 | `qa-075affad-ebd8-48de-9050-b8fd8ca1611b` |
| 3 | `POST /auth` | 200 | 224 | `qa-c84a250f-a23d-4df2-9646-d3ad7bac4b4c` |
| 4 | `DELETE /booking/{id}` | 201 | 221 | `qa-d9216045-5e4c-4c3b-a84f-89469300185e` |
| 5 | `GET /booking/{id}` | 404 | 295 | `qa-47d51f0d-d1f6-4b0c-a893-6272cc1fbca1` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-2438f840-a8b7-4fdc-92ab-9a77baadd2a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2438f840-a8b7-4fdc-92ab-9a77baadd2a3
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-6d6fdb20","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Late check-in"}

--- response: 200 in 229 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:15 GMT
Etag: W/"d2-zKqRq/B3Y18pN3M5AUv/AizWKZc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102755"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102755"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4417,"booking":{"firstname":"Ada","lastname":"Guest-6d6fdb20","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/4417
correlation: qa-075affad-ebd8-48de-9050-b8fd8ca1611b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-075affad-ebd8-48de-9050-b8fd8ca1611b
Content-Type: application/json

--- response: 200 in 231 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:15 GMT
Etag: W/"b5-JnVxTioSn9NrRWrAskokDhkkrWQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102755"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102755"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-6d6fdb20","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-c84a250f-a23d-4df2-9646-d3ad7bac4b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c84a250f-a23d-4df2-9646-d3ad7bac4b4c
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 224 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:15 GMT
Etag: W/"1b-xIC/wN4kJQBxmAdQXaL1R50m+08"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102755"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102755"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4417
correlation: qa-d9216045-5e4c-4c3b-a84f-89469300185e

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d9216045-5e4c-4c3b-a84f-89469300185e
Content-Type: application/json

--- response: 201 in 221 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4417
correlation: qa-47d51f0d-d1f6-4b0c-a893-6272cc1fbca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47d51f0d-d1f6-4b0c-a893-6272cc1fbca1
Content-Type: application/json

--- response: 404 in 295 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:16 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102756"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=rs5H%2BFWmOe5qOs0fWKrM3WjeaIITzyCLkQClKPFvjM0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102756"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
