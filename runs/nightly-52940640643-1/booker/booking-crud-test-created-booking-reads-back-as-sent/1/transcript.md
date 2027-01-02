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
| 1 | `POST /booking` | 200 | 263 | `qa-c96fbef0-abaf-463c-aee7-e16d4a645e50` |
| 2 | `GET /booking/{id}` | 200 | 257 | `qa-2f23a8dc-639a-4f0b-9a87-94596cacb4a7` |
| 3 | `POST /auth` | 200 | 255 | `qa-b5f57b81-2e3f-4c31-9d42-b3204cb1c523` |
| 4 | `DELETE /booking/{id}` | 201 | 256 | `qa-c673f45f-86d1-48ef-9fea-0cb4050ccc8f` |
| 5 | `GET /booking/{id}` | 404 | 266 | `qa-9f49597e-7e1c-45fe-8325-c939afec116b` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-c96fbef0-abaf-463c-aee7-e16d4a645e50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c96fbef0-abaf-463c-aee7-e16d4a645e50
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-77d3a306","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Late check-in"}

--- response: 200 in 263 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:27 GMT
Etag: W/"d2-gnd/1u70W8VRCZpgYPiKooOsZrk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709727"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709727"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2365,"booking":{"firstname":"Ada","lastname":"Guest-77d3a306","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/2365
correlation: qa-2f23a8dc-639a-4f0b-9a87-94596cacb4a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f23a8dc-639a-4f0b-9a87-94596cacb4a7
Content-Type: application/json

--- response: 200 in 257 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:27 GMT
Etag: W/"b5-PbVHfaP5jihd/D/uRsNVE9BJURc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709727"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=gLMMZgd3ksNPxSIv04%2FZ6kKlfjPkHEF1%2B4a%2FCw0OQl4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709727"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-77d3a306","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-b5f57b81-2e3f-4c31-9d42-b3204cb1c523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5f57b81-2e3f-4c31-9d42-b3204cb1c523
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 255 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"1b-jNurFtfC0KH7t6nGm1JqgtxIYK4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2365
correlation: qa-c673f45f-86d1-48ef-9fea-0cb4050ccc8f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c673f45f-86d1-48ef-9fea-0cb4050ccc8f
Content-Type: application/json

--- response: 201 in 256 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2365
correlation: qa-9f49597e-7e1c-45fe-8325-c939afec116b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f49597e-7e1c-45fe-8325-c939afec116b
Content-Type: application/json

--- response: 404 in 266 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:28 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709728"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JTB1GMMgUTuDz7yfLGqIFon3ZjXg190xpADD3QOq8VQ%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709728"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
