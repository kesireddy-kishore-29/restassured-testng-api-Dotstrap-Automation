# Transcript: An update without a valid token is refused and changes nothing [Optional.empty]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[0]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 543 | `qa-bf95eaf3-9712-4027-80a1-e5ce988cc0c5` |
| 2 | `PUT /booking/{id}` | 403 | 182 | `qa-b7981133-d56f-4b63-8d10-b630896a77b2` |
| 3 | `GET /booking/{id}` | 200 | 186 | `qa-3a3addb6-ced3-4c51-97e9-78e0d8e8e347` |
| 4 | `POST /auth` | 200 | 181 | `qa-62822a24-afb2-43c8-8556-ca5b3f15e186` |
| 5 | `DELETE /booking/{id}` | 201 | 179 | `qa-88079078-26e0-4012-9a19-a97baa1234f8` |
| 6 | `GET /booking/{id}` | 404 | 180 | `qa-1b1840c7-698b-4ef6-9948-852218a3ea1a` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-bf95eaf3-9712-4027-80a1-e5ce988cc0c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf95eaf3-9712-4027-80a1-e5ce988cc0c5
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-de1dc243","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 200 in 543 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:10 GMT
Etag: W/"cf-VYxNedfCl6XFpz/AWJ3xnoX1UGI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=KNqY9nUnyj7wc1Km4zaVLBVfBi4uhLODX7HknDqJ380%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451830"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=KNqY9nUnyj7wc1Km4zaVLBVfBi4uhLODX7HknDqJ380%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451830"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3261,"booking":{"firstname":"Keep","lastname":"Guest-de1dc243","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3261
correlation: qa-b7981133-d56f-4b63-8d10-b630896a77b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7981133-d56f-4b63-8d10-b630896a77b2
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-317b8e76","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 403 in 182 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:10 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=KNqY9nUnyj7wc1Km4zaVLBVfBi4uhLODX7HknDqJ380%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451830"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=KNqY9nUnyj7wc1Km4zaVLBVfBi4uhLODX7HknDqJ380%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451830"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3261
correlation: qa-3a3addb6-ced3-4c51-97e9-78e0d8e8e347

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a3addb6-ced3-4c51-97e9-78e0d8e8e347
Content-Type: application/json

--- response: 200 in 186 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:10 GMT
Etag: W/"b2-MHNCGZ1vDTEzOy0vYx5pzwoNaWw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=KNqY9nUnyj7wc1Km4zaVLBVfBi4uhLODX7HknDqJ380%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451830"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=KNqY9nUnyj7wc1Km4zaVLBVfBi4uhLODX7HknDqJ380%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451830"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-de1dc243","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-62822a24-afb2-43c8-8556-ca5b3f15e186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62822a24-afb2-43c8-8556-ca5b3f15e186
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 181 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"1b-4BRYJcFZnMOY9mQiTVuChtHskZs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/3261
correlation: qa-88079078-26e0-4012-9a19-a97baa1234f8

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-88079078-26e0-4012-9a19-a97baa1234f8
Content-Type: application/json

--- response: 201 in 179 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/3261
correlation: qa-1b1840c7-698b-4ef6-9948-852218a3ea1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b1840c7-698b-4ef6-9948-852218a3ea1a
Content-Type: application/json

--- response: 404 in 180 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
