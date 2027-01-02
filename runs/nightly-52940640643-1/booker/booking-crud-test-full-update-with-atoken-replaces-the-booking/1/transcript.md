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
| 1 | `POST /booking` | 200 | 255 | `qa-6cac605f-99a4-4fe8-ad5d-faa8cfa72cbf` |
| 2 | `PUT /booking/{id}` | 200 | 255 | `qa-1c357800-2681-4339-9789-1f9cecffb44f` |
| 3 | `DELETE /booking/{id}` | 201 | 254 | `qa-5674040c-e691-4734-84f0-d7b8dbbd2b13` |
| 4 | `GET /booking/{id}` | 404 | 255 | `qa-f4378c42-2359-47a6-814f-34adff2f75b3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6cac605f-99a4-4fe8-ad5d-faa8cfa72cbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cac605f-99a4-4fe8-ad5d-faa8cfa72cbf
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-b1a8a8e2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 200 in 255 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"cd-lNKk46A7g6fhwXV8QBBB0XpPro4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2395,"booking":{"firstname":"QA","lastname":"Guest-b1a8a8e2","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2395
correlation: qa-1c357800-2681-4339-9789-1f9cecffb44f

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1c357800-2681-4339-9789-1f9cecffb44f
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-f8f4f4af","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}

--- response: 200 in 255 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:29 GMT
Etag: W/"b3-WjoSwbWCHJHlauOd5AfOtmSSuYQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709729"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=tamvXARvBW64McvrOAN%2Fwz8PRbXJndlI3UAzCMZ7T44%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709729"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-f8f4f4af","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-30","checkout":"2027-02-02"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/2395
correlation: qa-5674040c-e691-4734-84f0-d7b8dbbd2b13

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-5674040c-e691-4734-84f0-d7b8dbbd2b13
Content-Type: application/json

--- response: 201 in 254 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:30 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709730"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709730"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/2395
correlation: qa-f4378c42-2359-47a6-814f-34adff2f75b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4378c42-2359-47a6-814f-34adff2f75b3
Content-Type: application/json

--- response: 404 in 255 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 31 Dec 2026 09:35:30 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798709730"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=lP5pN2Ke6ga8A1T4aUZ2p2n1YiMVlHjyREvWCTCvSzI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798709730"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
