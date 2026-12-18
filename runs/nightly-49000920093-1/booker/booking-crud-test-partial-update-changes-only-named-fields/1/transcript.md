# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 36 | `qa-635ab7db-e614-4b37-af96-3174efd9f621` |
| 2 | `PATCH /booking/{id}` | 200 | 41 | `qa-1f923627-bb46-44a2-9227-98eeddcfe947` |
| 3 | `DELETE /booking/{id}` | 201 | 33 | `qa-34fa31ce-4639-4ef3-b7a5-bb7aacfba58b` |
| 4 | `GET /booking/{id}` | 404 | 45 | `qa-db2dd9e0-7dbe-49be-9783-cfc38ff11373` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-635ab7db-e614-4b37-af96-3174efd9f621

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-635ab7db-e614-4b37-af96-3174efd9f621
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-7d530782","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 200 in 36 ms ---
Content-Length: 208
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:12 GMT
Etag: W/"d0-Dapiy+dnxdL7eYG1PFzbi561Ue0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094812"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094812"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4943,"booking":{"firstname":"Linus","lastname":"Guest-7d530782","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/4943
correlation: qa-1f923627-bb46-44a2-9227-98eeddcfe947

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1f923627-bb46-44a2-9227-98eeddcfe947
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 41 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:12 GMT
Etag: W/"b3-0gb7bRHvYvFVRFAAXtWa0fiFtqI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094812"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=wPWQa1Pk7WD8xEJnjmqb42S1yVzXS0A%2FCFIlbyD2ewo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094812"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-7d530782","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/4943
correlation: qa-34fa31ce-4639-4ef3-b7a5-bb7aacfba58b

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-34fa31ce-4639-4ef3-b7a5-bb7aacfba58b
Content-Type: application/json

--- response: 201 in 33 ms ---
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
#4 GET https://restful-booker.herokuapp.com/booking/4943
correlation: qa-db2dd9e0-7dbe-49be-9783-cfc38ff11373

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db2dd9e0-7dbe-49be-9783-cfc38ff11373
Content-Type: application/json

--- response: 404 in 45 ms ---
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
