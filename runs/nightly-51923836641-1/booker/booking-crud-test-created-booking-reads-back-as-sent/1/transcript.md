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
| 1 | `POST /booking` | 200 | 66 | `qa-695d23b8-ff8c-42f9-882b-7d3f86d0cee9` |
| 2 | `GET /booking/{id}` | 200 | 65 | `qa-83c9d617-77ff-4e64-95c2-bd2ca6b206fd` |
| 3 | `POST /auth` | 200 | 66 | `qa-65474048-507c-4bc2-a22f-d6b857ee1988` |
| 4 | `DELETE /booking/{id}` | 201 | 74 | `qa-c9ffbeb0-e739-47fa-a611-3e598c7b03ce` |
| 5 | `GET /booking/{id}` | 404 | 65 | `qa-752bf4d0-503e-47bb-a6d3-d9e7db591115` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-695d23b8-ff8c-42f9-882b-7d3f86d0cee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-695d23b8-ff8c-42f9-882b-7d3f86d0cee9
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-8c0df948","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Late check-in"}

--- response: 200 in 66 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"d2-jy+drnS+8XFU2expBwKCSAKwKTU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3489,"booking":{"firstname":"Ada","lastname":"Guest-8c0df948","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/3489
correlation: qa-83c9d617-77ff-4e64-95c2-bd2ca6b206fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83c9d617-77ff-4e64-95c2-bd2ca6b206fd
Content-Type: application/json

--- response: 200 in 65 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"b5-6kVvIHjXHBazo3X47CmpkiLFxvI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-8c0df948","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-65474048-507c-4bc2-a22f-d6b857ee1988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65474048-507c-4bc2-a22f-d6b857ee1988
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 66 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"1b-HTp4NRykAPJa/+I42/7D/QiaGqc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3489
correlation: qa-c9ffbeb0-e739-47fa-a611-3e598c7b03ce

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c9ffbeb0-e739-47fa-a611-3e598c7b03ce
Content-Type: application/json

--- response: 201 in 74 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3489
correlation: qa-752bf4d0-503e-47bb-a6d3-d9e7db591115

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-752bf4d0-503e-47bb-a6d3-d9e7db591115
Content-Type: application/json

--- response: 404 in 65 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:35 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274855"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=GSOEGHu6SlaMaf%2BgyJZgscMXkQubRGc1aRBMZuuS8RM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274855"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
