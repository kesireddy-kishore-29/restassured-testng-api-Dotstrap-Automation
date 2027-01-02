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
| 1 | `POST /booking` | 200 | 101 | `qa-d856f22d-cbd2-46ae-8fbd-690a4b14abaf` |
| 2 | `PUT /booking/{id}` | 200 | 103 | `qa-c8fe2c95-d33f-4db7-8b14-34abfbb4a73a` |
| 3 | `DELETE /booking/{id}` | 201 | 94 | `qa-81ec8dc8-43a2-4fc4-b1b5-73193a081040` |
| 4 | `GET /booking/{id}` | 404 | 99 | `qa-6f27aaa1-5bcb-46da-bf8d-113900071e01` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-d856f22d-cbd2-46ae-8fbd-690a4b14abaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d856f22d-cbd2-46ae-8fbd-690a4b14abaf
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-8e843dd8","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 200 in 101 ms ---
Content-Length: 203
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"cb-kgpyOUJk9Kb5zCkuW1YZ9z4JB50"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":97,"booking":{"firstname":"QA","lastname":"Guest-8e843dd8","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/97
correlation: qa-c8fe2c95-d33f-4db7-8b14-34abfbb4a73a

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-c8fe2c95-d33f-4db7-8b14-34abfbb4a73a
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-48f6633b","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 200 in 103 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"b3-E/IAVZjQgDsmONV0N+uAiuMoy1M"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-48f6633b","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/97
correlation: qa-81ec8dc8-43a2-4fc4-b1b5-73193a081040

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-81ec8dc8-43a2-4fc4-b1b5-73193a081040
Content-Type: application/json

--- response: 201 in 94 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/97
correlation: qa-6f27aaa1-5bcb-46da-bf8d-113900071e01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f27aaa1-5bcb-46da-bf8d-113900071e01
Content-Type: application/json

--- response: 404 in 99 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
