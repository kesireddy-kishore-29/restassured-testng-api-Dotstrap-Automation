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
| 1 | `POST /booking` | 200 | 178 | `qa-1b34375e-e3ae-4af9-badd-7118226cab81` |
| 2 | `GET /booking/{id}` | 200 | 177 | `qa-a707611e-e369-4154-a148-d44b9ce880ec` |
| 3 | `POST /auth` | 200 | 175 | `qa-524270da-9d0e-4147-89d8-598e16fc7e3e` |
| 4 | `DELETE /booking/{id}` | 201 | 180 | `qa-42a99bfd-96ed-44b6-8d25-e32b6f5d38a2` |
| 5 | `GET /booking/{id}` | 404 | 174 | `qa-b3e7da8b-2f27-4bed-be11-cc7b398923e3` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-1b34375e-e3ae-4af9-badd-7118226cab81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b34375e-e3ae-4af9-badd-7118226cab81
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-a1dc7b71","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Late check-in"}

--- response: 200 in 178 ms ---
Content-Length: 210
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"d2-HIgic2pEOj9jTtRxAs+yz93lQnc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3268,"booking":{"firstname":"Ada","lastname":"Guest-a1dc7b71","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/3268
correlation: qa-a707611e-e369-4154-a148-d44b9ce880ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a707611e-e369-4154-a148-d44b9ce880ec
Content-Type: application/json

--- response: 200 in 177 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"b5-1iUVxvqu5xBBK5t9/dugFb5suGw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-a1dc7b71","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-27","checkout":"2027-01-30"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-524270da-9d0e-4147-89d8-598e16fc7e3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-524270da-9d0e-4147-89d8-598e16fc7e3e
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 175 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Mon, 28 Dec 2026 09:57:11 GMT
Etag: W/"1b-2XW/OHcT/xyiTOt32FfAfff7sL8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798451831"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=bgJb07lOQXvtpKMDisVxTQ4oOCRVac8%2FMcR8vcCLRBs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798451831"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3268
correlation: qa-42a99bfd-96ed-44b6-8d25-e32b6f5d38a2

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-42a99bfd-96ed-44b6-8d25-e32b6f5d38a2
Content-Type: application/json

--- response: 201 in 180 ms ---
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

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3268
correlation: qa-b3e7da8b-2f27-4bed-be11-cc7b398923e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3e7da8b-2f27-4bed-be11-cc7b398923e3
Content-Type: application/json

--- response: 404 in 174 ms ---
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
