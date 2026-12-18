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
| 1 | `POST /booking` | 200 | 36 | `qa-43f5cf45-e3ec-4f6e-a345-096adea8f6b0` |
| 2 | `PUT /booking/{id}` | 200 | 38 | `qa-65c14364-89fe-426f-94e2-8c1c701881bf` |
| 3 | `DELETE /booking/{id}` | 201 | 35 | `qa-1e97e443-4e8e-491b-934d-d39f6cc56c44` |
| 4 | `GET /booking/{id}` | 404 | 38 | `qa-192a2096-47d9-4bfd-8b16-9615e5f969af` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-43f5cf45-e3ec-4f6e-a345-096adea8f6b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43f5cf45-e3ec-4f6e-a345-096adea8f6b0
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-9504c950","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 200 in 36 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:12 GMT
Etag: W/"cd-pyCWjbJY5i0v60QXi+jt8o1Cwqg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094812"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094812"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4941,"booking":{"firstname":"QA","lastname":"Guest-9504c950","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4941
correlation: qa-65c14364-89fe-426f-94e2-8c1c701881bf

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-65c14364-89fe-426f-94e2-8c1c701881bf
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-3f12e546","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 200 in 38 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:12 GMT
Etag: W/"b3-o8rM7KqKvdoCj/errLhKWbTFnGQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094812"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094812"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-3f12e546","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4941
correlation: qa-1e97e443-4e8e-491b-934d-d39f6cc56c44

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1e97e443-4e8e-491b-934d-d39f6cc56c44
Content-Type: application/json

--- response: 201 in 35 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:12 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094812"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094812"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4941
correlation: qa-192a2096-47d9-4bfd-8b16-9615e5f969af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-192a2096-47d9-4bfd-8b16-9615e5f969af
Content-Type: application/json

--- response: 404 in 38 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:12 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094812"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094812"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
