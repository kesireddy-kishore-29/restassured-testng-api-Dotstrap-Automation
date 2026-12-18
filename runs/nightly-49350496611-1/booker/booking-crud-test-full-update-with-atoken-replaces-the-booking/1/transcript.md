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
| 1 | `POST /booking` | 200 | 191 | `qa-09d0730f-cbfe-49b1-afa5-4f9e4ac8a501` |
| 2 | `PUT /booking/{id}` | 200 | 192 | `qa-da6b7411-b5a1-4974-b0eb-24cc6a133cf8` |
| 3 | `DELETE /booking/{id}` | 201 | 192 | `qa-361cca90-e6e7-4f0d-974e-ca7dcb8de4a4` |
| 4 | `GET /booking/{id}` | 404 | 191 | `qa-56b2f96b-addc-4e4a-b6e4-ae32e71c10c5` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-09d0730f-cbfe-49b1-afa5-4f9e4ac8a501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09d0730f-cbfe-49b1-afa5-4f9e4ac8a501
Content-Type: application/json

--- request body ---
{"firstname":"QA","lastname":"Guest-9977d04d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 200 in 191 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"cd-GUQz9FaCK+Fn8u8GzykOk8VU4Dg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5128,"booking":{"firstname":"QA","lastname":"Guest-9977d04d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/5128
correlation: qa-da6b7411-b5a1-4974-b0eb-24cc6a133cf8

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-da6b7411-b5a1-4974-b0eb-24cc6a133cf8
Content-Type: application/json

--- request body ---
{"firstname":"Grace","lastname":"Guest-28380c39","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}

--- response: 200 in 192 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"b3-m6EM8v2xEyoO5i7W31+DiTNBoaU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Grace","lastname":"Guest-28380c39","totalprice":99,"depositpaid":false,"bookingdates":{"checkin":"2027-01-13","checkout":"2027-01-16"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/5128
correlation: qa-361cca90-e6e7-4f0d-974e-ca7dcb8de4a4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-361cca90-e6e7-4f0d-974e-ca7dcb8de4a4
Content-Type: application/json

--- response: 201 in 192 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/5128
correlation: qa-56b2f96b-addc-4e4a-b6e4-ae32e71c10c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56b2f96b-addc-4e4a-b6e4-ae32e71c10c5
Content-Type: application/json

--- response: 404 in 191 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Mon, 14 Dec 2026 17:40:37 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797270037"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZMUlTbKI%2FSujnbB84O%2BbcJz45snF7mgoRTpTk2ik95Q%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797270037"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
