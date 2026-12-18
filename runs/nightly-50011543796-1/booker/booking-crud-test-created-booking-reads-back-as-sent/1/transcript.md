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
| 1 | `POST /booking` | 200 | 124 | `qa-e9b5bb7f-a088-4a77-9ca8-6bfa126084ab` |
| 2 | `GET /booking/{id}` | 200 | 113 | `qa-09c33c85-e81a-4524-a15a-b4e5e7b82bac` |
| 3 | `POST /auth` | 200 | 109 | `qa-c2cca673-c958-4ab4-a09a-df329e14229e` |
| 4 | `DELETE /booking/{id}` | 201 | 116 | `qa-19d77ea3-cad6-4dbb-8a35-de4435a73464` |
| 5 | `GET /booking/{id}` | 404 | 114 | `qa-b582cd1f-f723-446c-a0a9-2c90d6db73c8` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-e9b5bb7f-a088-4a77-9ca8-6bfa126084ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9b5bb7f-a088-4a77-9ca8-6bfa126084ab
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-8c1b5910","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Late check-in"}

--- response: 200 in 124 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"d2-3WS0aDbiRWWHFcI12LVyhfaf0l0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":2497,"booking":{"firstname":"Ada","lastname":"Guest-8c1b5910","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/2497
correlation: qa-09c33c85-e81a-4524-a15a-b4e5e7b82bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c33c85-e81a-4524-a15a-b4e5e7b82bac
Content-Type: application/json

--- response: 200 in 113 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"b5-jON1JK6LM5jSDWxC+webDsbThl0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-8c1b5910","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-16","checkout":"2027-01-19"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-c2cca673-c958-4ab4-a09a-df329e14229e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2cca673-c958-4ab4-a09a-df329e14229e
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 109 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 17 Dec 2026 08:35:42 GMT
Etag: W/"1b-dEMHzKD7OXDIQy+BS5NrLV8Wv6s"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797496542"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0beQ556ImZGeQQj3Ow68HL1gHft%2FB92ZtziayYvmMxM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797496542"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/2497
correlation: qa-19d77ea3-cad6-4dbb-8a35-de4435a73464

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-19d77ea3-cad6-4dbb-8a35-de4435a73464
Content-Type: application/json

--- response: 201 in 116 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/2497
correlation: qa-b582cd1f-f723-446c-a0a9-2c90d6db73c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b582cd1f-f723-446c-a0a9-2c90d6db73c8
Content-Type: application/json

--- response: 404 in 114 ms ---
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
