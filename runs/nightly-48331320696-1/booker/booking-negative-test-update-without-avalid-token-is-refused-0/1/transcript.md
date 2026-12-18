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
| 1 | `POST /booking` | 200 | 608 | `qa-f51009c3-f494-4829-bd53-7268eee73f16` |
| 2 | `PUT /booking/{id}` | 403 | 41 | `qa-733d3067-8404-4ec0-990d-93d9644517f8` |
| 3 | `GET /booking/{id}` | 200 | 42 | `qa-4309337b-788b-434e-83f1-27e8c254ea67` |
| 4 | `POST /auth` | 200 | 41 | `qa-8a5e8ca2-5d83-4cf5-8236-ec73134c2d95` |
| 5 | `DELETE /booking/{id}` | 201 | 38 | `qa-e9bb9d2d-430b-45cc-a9b7-cb8ea8c85623` |
| 6 | `GET /booking/{id}` | 404 | 39 | `qa-47af6a01-e60f-4efc-b675-714907b1e96a` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-f51009c3-f494-4829-bd53-7268eee73f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f51009c3-f494-4829-bd53-7268eee73f16
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-22b4ee12","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 200 in 608 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:29 GMT
Etag: W/"cf-opptrK7Yl0iucgl4nV9plyFDJaY"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=SVupgJZt5lVnKQVqjKmNaa9ednFquY69b1BPaCRtGGg%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828609"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=SVupgJZt5lVnKQVqjKmNaa9ednFquY69b1BPaCRtGGg%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828609"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":1120,"booking":{"firstname":"Keep","lastname":"Guest-22b4ee12","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/1120
correlation: qa-733d3067-8404-4ec0-990d-93d9644517f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-733d3067-8404-4ec0-990d-93d9644517f8
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-fcaa8479","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}

--- response: 403 in 41 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:30 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828610"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828610"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/1120
correlation: qa-4309337b-788b-434e-83f1-27e8c254ea67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4309337b-788b-434e-83f1-27e8c254ea67
Content-Type: application/json

--- response: 200 in 42 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:30 GMT
Etag: W/"b2-bZPiJpa8Usg9HnmnDKBUC0MOWk0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828610"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828610"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-22b4ee12","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-08","checkout":"2027-01-11"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-8a5e8ca2-5d83-4cf5-8236-ec73134c2d95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a5e8ca2-5d83-4cf5-8236-ec73134c2d95
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 41 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:30 GMT
Etag: W/"1b-yj2FMjMt+OWy6q9cvrimUvvhVJo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828610"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828610"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/1120
correlation: qa-e9bb9d2d-430b-45cc-a9b7-cb8ea8c85623

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e9bb9d2d-430b-45cc-a9b7-cb8ea8c85623
Content-Type: application/json

--- response: 201 in 38 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:30 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828610"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=t3E2H8OhCJD7vaScbk95fWOJtY0EkqZdCGqjBXce3jE%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828610"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/1120
correlation: qa-47af6a01-e60f-4efc-b675-714907b1e96a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47af6a01-e60f-4efc-b675-714907b1e96a
Content-Type: application/json

--- response: 404 in 39 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 09 Dec 2026 15:03:31 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796828611"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3HYOaRNH0wOlVw%2FlyS1VIKnWL%2B43u9lPmP%2BpVE1E%2BQU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796828611"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
