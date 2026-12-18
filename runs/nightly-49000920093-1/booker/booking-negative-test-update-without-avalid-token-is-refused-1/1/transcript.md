# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 39 | `qa-dffb63ee-4154-4283-a176-ad69fc74c451` |
| 2 | `PUT /booking/{id}` | 403 | 41 | `qa-bbee5005-063e-49cb-b3a1-cd8fb65a37fe` |
| 3 | `GET /booking/{id}` | 200 | 42 | `qa-3ee48e6d-eaf9-4c01-b9d4-0dacd0bdf6f1` |
| 4 | `DELETE /booking/{id}` | 201 | 41 | `qa-540f1caa-dd8a-4e94-aa91-08a33aeb033e` |
| 5 | `GET /booking/{id}` | 404 | 47 | `qa-cc5c890b-a135-4c51-baf7-c2b1e5a0b61e` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-dffb63ee-4154-4283-a176-ad69fc74c451

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dffb63ee-4154-4283-a176-ad69fc74c451
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-0ebcf969","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 200 in 39 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"cf-m5WJWRpjdhQ7Ms7U791Ju5++4ew"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4937,"booking":{"firstname":"Keep","lastname":"Guest-0ebcf969","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4937
correlation: qa-bbee5005-063e-49cb-b3a1-cd8fb65a37fe

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-bbee5005-063e-49cb-b3a1-cd8fb65a37fe
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-5418768e","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 403 in 41 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4937
correlation: qa-3ee48e6d-eaf9-4c01-b9d4-0dacd0bdf6f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ee48e6d-eaf9-4c01-b9d4-0dacd0bdf6f1
Content-Type: application/json

--- response: 200 in 42 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"b2-uW4I6QL1lro+9yAXoJLKQfGSJR4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-0ebcf969","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/4937
correlation: qa-540f1caa-dd8a-4e94-aa91-08a33aeb033e

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-540f1caa-dd8a-4e94-aa91-08a33aeb033e
Content-Type: application/json

--- response: 201 in 41 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/4937
correlation: qa-cc5c890b-a135-4c51-baf7-c2b1e5a0b61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5c890b-a135-4c51-baf7-c2b1e5a0b61e
Content-Type: application/json

--- response: 404 in 47 ms ---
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
