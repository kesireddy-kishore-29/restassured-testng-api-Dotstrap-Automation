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
| 1 | `POST /booking` | 200 | 178 | `qa-39d14725-a13a-43b9-a154-c21518ce3bd3` |
| 2 | `PUT /booking/{id}` | 403 | 176 | `qa-e997adaa-8b94-4c15-8c84-f1cc768ecb2a` |
| 3 | `GET /booking/{id}` | 200 | 175 | `qa-8eb9c3be-b811-48e9-a5b0-eb346bd03288` |
| 4 | `DELETE /booking/{id}` | 201 | 174 | `qa-1ad235f6-b284-4b3d-b76e-35aa123fda60` |
| 5 | `GET /booking/{id}` | 404 | 176 | `qa-9d27ae43-e1cd-4e8f-aacd-6c529a27da84` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-39d14725-a13a-43b9-a154-c21518ce3bd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39d14725-a13a-43b9-a154-c21518ce3bd3
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-d3278917","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 200 in 178 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"cf-vHfGJvGVvWtQfCf4+MXjwG18ZHQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3271,"booking":{"firstname":"Keep","lastname":"Guest-d3278917","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3271
correlation: qa-e997adaa-8b94-4c15-8c84-f1cc768ecb2a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e997adaa-8b94-4c15-8c84-f1cc768ecb2a
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-c68109e1","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}

--- response: 403 in 176 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3271
correlation: qa-8eb9c3be-b811-48e9-a5b0-eb346bd03288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eb9c3be-b811-48e9-a5b0-eb346bd03288
Content-Type: application/json

--- response: 200 in 175 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"b2-5mijnMg+PfhzDNBgMhO+QH9RGpI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-d3278917","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3271
correlation: qa-1ad235f6-b284-4b3d-b76e-35aa123fda60

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1ad235f6-b284-4b3d-b76e-35aa123fda60
Content-Type: application/json

--- response: 201 in 174 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3271
correlation: qa-9d27ae43-e1cd-4e8f-aacd-6c529a27da84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d27ae43-e1cd-4e8f-aacd-6c529a27da84
Content-Type: application/json

--- response: 404 in 176 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:12 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451832"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bRm8Vn4qDshzOmEqAthYNapAKTAyIYibUqWsiXaBKbA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451832"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
