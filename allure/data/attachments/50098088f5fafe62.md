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
| 1 | `POST /booking` | 200 | 859 | `qa-ae913389-1d7f-4214-9b49-038b9516a016` |
| 2 | `PUT /booking/{id}` | 403 | 190 | `qa-41dc1b24-b4f6-4dc1-9828-f3ec4561f633` |
| 3 | `GET /booking/{id}` | 200 | 195 | `qa-49ae98a7-ca56-44e7-afec-df36c11da84f` |
| 4 | `POST /auth` | 200 | 192 | `qa-48fd83ff-6bfc-4886-8106-5490ab144c5e` |
| 5 | `DELETE /booking/{id}` | 201 | 190 | `qa-8f6fc480-2765-4a10-aa43-845b757f7689` |
| 6 | `GET /booking/{id}` | 404 | 187 | `qa-a7129b64-cf44-423b-983e-9a2991e7eada` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-ae913389-1d7f-4214-9b49-038b9516a016

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae913389-1d7f-4214-9b49-038b9516a016
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-0bc572ea","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 200 in 859 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:12 GMT
Etag: W/"ce-eZqhCAsmUrfmurj4XxCW7LRfeIg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=aLa8atHtmy2i1mKUgqanwS6QIu7TYCDrDwr9mP5%2Bjmk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013332"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=aLa8atHtmy2i1mKUgqanwS6QIu7TYCDrDwr9mP5%2Bjmk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013332"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":683,"booking":{"firstname":"Keep","lastname":"Guest-0bc572ea","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/683
correlation: qa-41dc1b24-b4f6-4dc1-9828-f3ec4561f633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41dc1b24-b4f6-4dc1-9828-f3ec4561f633
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-0950db0b","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 403 in 190 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:13 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=eQlPRztUvZm35L4FNXFMlqfiEvt4NjwPM%2Fcu%2BsuwUMs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013333"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=eQlPRztUvZm35L4FNXFMlqfiEvt4NjwPM%2Fcu%2BsuwUMs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013333"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/683
correlation: qa-49ae98a7-ca56-44e7-afec-df36c11da84f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49ae98a7-ca56-44e7-afec-df36c11da84f
Content-Type: application/json

--- response: 200 in 195 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:13 GMT
Etag: W/"b2-S0ox9zoQTyMUeXxneEFf99KbVtc"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=eQlPRztUvZm35L4FNXFMlqfiEvt4NjwPM%2Fcu%2BsuwUMs%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013333"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=eQlPRztUvZm35L4FNXFMlqfiEvt4NjwPM%2Fcu%2BsuwUMs%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013333"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-0bc572ea","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-48fd83ff-6bfc-4886-8106-5490ab144c5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48fd83ff-6bfc-4886-8106-5490ab144c5e
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 192 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"1b-Q7PGtQcAWnmBYXCUHPwJa0csn2E"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/683
correlation: qa-8f6fc480-2765-4a10-aa43-845b757f7689

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-8f6fc480-2765-4a10-aa43-845b757f7689
Content-Type: application/json

--- response: 201 in 190 ms ---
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

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/683
correlation: qa-a7129b64-cf44-423b-983e-9a2991e7eada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7129b64-cf44-423b-983e-9a2991e7eada
Content-Type: application/json

--- response: 404 in 187 ms ---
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
