# Transcript: A full update with a token replaces the booking

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#fullUpdateWithATokenReplacesTheBooking` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 63 | `qa-bd27ab1e-aa78-415c-b16b-9be93a4878a5` |
| 2 | `PUT /booking/{id}` | 200 | 65 | `qa-d9ce7f56-0b8d-4e00-ab9e-8c4db4890ce5` |
| 3 | `DELETE /booking/{id}` | 201 | 61 | `qa-4f16b6f5-0c75-4c02-8f17-600f7dc7eed3` |
| 4 | `GET /booking/{id}` | 404 | 63 | `qa-f6fa5ad4-40e6-4256-8966-98ad801d6456` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bd27ab1e-aa78-415c-b16b-9be93a4878a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd27ab1e-aa78-415c-b16b-9be93a4878a5
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-a44ebe20","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 200 in 63 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"cd-m1riWdkw2Ueb/kFVjMJ3Y+A4bIo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3497,"booking":{"firstname":"QA","lastname":"Guest-a44ebe20","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3497
correlation: qa-d9ce7f56-0b8d-4e00-ab9e-8c4db4890ce5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d9ce7f56-0b8d-4e00-ab9e-8c4db4890ce5
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-693d2071","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}

--- response: 200 in 65 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"b3-xe/dvMitjkPjAN4LbaJyslY1yDM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-693d2071","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-25","checkout":"2027-01-28"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/3497
correlation: qa-4f16b6f5-0c75-4c02-8f17-600f7dc7eed3

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-4f16b6f5-0c75-4c02-8f17-600f7dc7eed3
Content-Type: application/json

--- response: 201 in 61 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/3497
correlation: qa-f6fa5ad4-40e6-4256-8966-98ad801d6456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6fa5ad4-40e6-4256-8966-98ad801d6456
Content-Type: application/json

--- response: 404 in 63 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 26 Dec 2026 08:47:36 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798274856"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=OW%2FJ6JKii0iXmm02QDgBndFQ2RSezjp%2FBmGoLruqCv0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798274856"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
