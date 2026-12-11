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
| 1 | `POST /booking` | 200 | 184 | `qa-2b94676d-5733-4346-805b-443119bdf2bc` |
| 2 | `GET /booking/{id}` | 200 | 187 | `qa-b0b1d960-dee7-43a8-81a9-c0b83e1edeb5` |
| 3 | `POST /auth` | 200 | 186 | `qa-932d146d-5b6b-4811-b973-6e58ef7bab47` |
| 4 | `DELETE /booking/{id}` | 201 | 184 | `qa-9c028bdd-5720-40ce-a1c5-24b0dd6137c0` |
| 5 | `GET /booking/{id}` | 404 | 182 | `qa-5fb606f3-d68c-4bbc-8552-50328b5717a2` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-2b94676d-5733-4346-805b-443119bdf2bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b94676d-5733-4346-805b-443119bdf2bc
Content-Type: application/json

--- request body ---
{"firstname":"Ada","lastname":"Guest-db6b0364","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Late check-in"}

--- response: 200 in 184 ms ---
Content-Length: 209
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"d1-uPIyqWR47jlN0wJD6eOBn3JnRtg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":695,"booking":{"firstname":"Ada","lastname":"Guest-db6b0364","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Late check-in"}}
```

## 2. GET /booking/{id}

```text
#2 GET https://restful-booker.herokuapp.com/booking/695
correlation: qa-b0b1d960-dee7-43a8-81a9-c0b83e1edeb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0b1d960-dee7-43a8-81a9-c0b83e1edeb5
Content-Type: application/json

--- response: 200 in 187 ms ---
Content-Length: 181
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"b5-/7e3Yfdyg+TX4EJeK7e77QuPYZQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Ada","lastname":"Guest-db6b0364","totalprice":240,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Late check-in"}
```

## 3. POST /auth

```text
#3 POST https://restful-booker.herokuapp.com/auth
correlation: qa-932d146d-5b6b-4811-b973-6e58ef7bab47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-932d146d-5b6b-4811-b973-6e58ef7bab47
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 186 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"1b-VM/NxSmzoL3ONFW05tEglMv4NYw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/695
correlation: qa-9c028bdd-5720-40ce-a1c5-24b0dd6137c0

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-9c028bdd-5720-40ce-a1c5-24b0dd6137c0
Content-Type: application/json

--- response: 201 in 184 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/695
correlation: qa-5fb606f3-d68c-4bbc-8552-50328b5717a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fb606f3-d68c-4bbc-8552-50328b5717a2
Content-Type: application/json

--- response: 404 in 182 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
