# Transcript: A deleted booking is gone (404 on read)

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#deletedBookingIsGone` |
| Features | FEAT-BOOK-04 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 34 | `qa-347d4fd6-578d-4798-a018-c68c500be4dc` |
| 2 | `DELETE /booking/{id}` | 201 | 38 | `qa-f5b1c7f0-b119-477a-a0c3-a34058db4a80` |
| 3 | `GET /booking/{id}` | 404 | 49 | `qa-a660b67a-ae7a-4e2c-98bd-1313cdd0039a` |
| 4 | `GET /booking/{id}` | 404 | 33 | `qa-f44dafa4-b199-4d0c-a1fd-0a4ecde036f2` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-347d4fd6-578d-4798-a018-c68c500be4dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-347d4fd6-578d-4798-a018-c68c500be4dc
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-9a42ae39","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 200 in 34 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"cd-8Mri8axn9Kdg2C1GTEk2ZfD3Wv0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4938,"booking":{"firstname":"QA","lastname":"Guest-9a42ae39","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}}
```

## 2. DELETE /booking/{id}

```text
#2 DELETE https://restful-booker.herokuapp.com/booking/4938
correlation: qa-f5b1c7f0-b119-477a-a0c3-a34058db4a80

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-f5b1c7f0-b119-477a-a0c3-a34058db4a80
Content-Type: application/json

--- response: 201 in 38 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4938
correlation: qa-a660b67a-ae7a-4e2c-98bd-1313cdd0039a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a660b67a-ae7a-4e2c-98bd-1313cdd0039a
Content-Type: application/json

--- response: 404 in 49 ms ---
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

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/4938
correlation: qa-f44dafa4-b199-4d0c-a1fd-0a4ecde036f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f44dafa4-b199-4d0c-a1fd-0a4ecde036f2
Content-Type: application/json

--- response: 404 in 33 ms ---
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
