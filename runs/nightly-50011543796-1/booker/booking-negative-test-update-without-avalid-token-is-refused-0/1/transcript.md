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
| 1 | `POST /booking` | 200 | 579 | `qa-5f98b4fb-a4b1-4a9d-9896-f7a4ba86bf69` |
| 2 | `PUT /booking/{id}` | 403 | 114 | `qa-237c8013-1c4f-4b02-8376-77451e3d98d4` |
| 3 | `GET /booking/{id}` | 200 | 114 | `qa-1d196d4f-79bc-448e-a0fb-c7094cec72e9` |
| 4 | `POST /auth` | 200 | 122 | `qa-ffcbd174-eb68-4371-a01b-326e68836dc2` |
| 5 | `DELETE /booking/{id}` | 201 | 113 | `qa-503aef6c-ea98-467c-8ee6-9e2659a5aa90` |
| 6 | `GET /booking/{id}` | 404 | 101 | `qa-5c537c80-5095-4d8d-8056-84b018926de6` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-5f98b4fb-a4b1-4a9d-9896-f7a4ba86bf69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f98b4fb-a4b1-4a9d-9896-f7a4ba86bf69
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-509c58e9","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}

--- response: 200 in 579 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:41 GMT
Etag: W/"cf-IhdYYv9fJDN2nbgAIN/FwALUEdw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=i1jxJ96ouF44q%2F78Nx%2F9fB0gFn5lJaUgZXnHOjY7oBg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496541"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=i1jxJ96ouF44q%2F78Nx%2F9fB0gFn5lJaUgZXnHOjY7oBg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496541"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2491,"booking":{"firstname":"Keep","lastname":"Guest-509c58e9","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/2491
correlation: qa-237c8013-1c4f-4b02-8376-77451e3d98d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237c8013-1c4f-4b02-8376-77451e3d98d4
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-99098e0c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}

--- response: 403 in 114 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:41 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=i1jxJ96ouF44q%2F78Nx%2F9fB0gFn5lJaUgZXnHOjY7oBg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496541"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=i1jxJ96ouF44q%2F78Nx%2F9fB0gFn5lJaUgZXnHOjY7oBg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496541"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/2491
correlation: qa-1d196d4f-79bc-448e-a0fb-c7094cec72e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d196d4f-79bc-448e-a0fb-c7094cec72e9
Content-Type: application/json

--- response: 200 in 114 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:41 GMT
Etag: W/"b2-TkNBAmk9TWmreDRGm167Emp1i98"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=i1jxJ96ouF44q%2F78Nx%2F9fB0gFn5lJaUgZXnHOjY7oBg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496541"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=i1jxJ96ouF44q%2F78Nx%2F9fB0gFn5lJaUgZXnHOjY7oBg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496541"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-509c58e9","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-ffcbd174-eb68-4371-a01b-326e68836dc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffcbd174-eb68-4371-a01b-326e68836dc2
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 122 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"1b-ZWznIK3wQYKIIlZW1hiAOVSq5Gw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/2491
correlation: qa-503aef6c-ea98-467c-8ee6-9e2659a5aa90

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-503aef6c-ea98-467c-8ee6-9e2659a5aa90
Content-Type: application/json

--- response: 201 in 113 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/2491
correlation: qa-5c537c80-5095-4d8d-8056-84b018926de6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c537c80-5095-4d8d-8056-84b018926de6
Content-Type: application/json

--- response: 404 in 101 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
