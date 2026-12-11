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
| 1 | `POST /booking` | 200 | 116 | `qa-7da08b29-96bf-42b1-93e5-0c8563c32f3d` |
| 2 | `GET /booking/{id}` | 200 | 117 | `qa-0aba53b0-bc06-453e-b7b2-80ea10f97679` |
| 3 | `POST /auth` | 200 | 114 | `qa-72d17b62-1034-435d-af83-447d91b186db` |
| 4 | `DELETE /booking/{id}` | 201 | 119 | `qa-e7929ff5-2846-476f-bf2f-6c9c1fb945c9` |
| 5 | `GET /booking/{id}` | 404 | 114 | `qa-061f24f7-1701-4bdd-b97b-bc8b5e40c47c` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-7da08b29-96bf-42b1-93e5-0c8563c32f3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7da08b29-96bf-42b1-93e5-0c8563c32f3d
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-d3757468","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Late check-in"}

--- response: 200 in 116 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:47 GMT
Etag: W/"d2-QYehO4h3qrzxPLP8aQW0eqyuLGY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354387"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354387"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4606,"booking":{"firstname":"Ada","lastname":"Guest-d3757468","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/4606
correlation: qa-0aba53b0-bc06-453e-b7b2-80ea10f97679

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aba53b0-bc06-453e-b7b2-80ea10f97679
Content-Type: application/json

--- response: 200 in 117 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:47 GMT
Etag: W/"b5-6HpX8/e9oCoF9N/aJWdEKosofdQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354387"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354387"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-d3757468","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-72d17b62-1034-435d-af83-447d91b186db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72d17b62-1034-435d-af83-447d91b186db
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 114 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"1b-5XBtLONjQH69q9iBr76xXp/IEUs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4606
correlation: qa-e7929ff5-2846-476f-bf2f-6c9c1fb945c9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e7929ff5-2846-476f-bf2f-6c9c1fb945c9
Content-Type: application/json

--- response: 201 in 119 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4606
correlation: qa-061f24f7-1701-4bdd-b97b-bc8b5e40c47c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-061f24f7-1701-4bdd-b97b-bc8b5e40c47c
Content-Type: application/json

--- response: 404 in 114 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
