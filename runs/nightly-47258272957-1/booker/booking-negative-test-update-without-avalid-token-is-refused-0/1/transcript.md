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
| 1 | `POST /booking` | 200 | 473 | `qa-6273813f-e195-491a-b4cf-94572488ff6f` |
| 2 | `PUT /booking/{id}` | 403 | 118 | `qa-5af651e4-6c5a-49ba-9a9f-185be91702d6` |
| 3 | `GET /booking/{id}` | 200 | 135 | `qa-ade88cc2-9d45-433a-91a6-b8bb5ed386f0` |
| 4 | `POST /auth` | 200 | 126 | `qa-93ff3b79-3464-4648-a2ca-286902fe8825` |
| 5 | `DELETE /booking/{id}` | 201 | 113 | `qa-cd6be5e4-0989-46ad-a7a1-146f1ef960a5` |
| 6 | `GET /booking/{id}` | 404 | 113 | `qa-15d71b68-a407-4809-9445-9adecda27aab` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6273813f-e195-491a-b4cf-94572488ff6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6273813f-e195-491a-b4cf-94572488ff6f
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-ee9a7609","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 200 in 473 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:46 GMT
Etag: W/"cf-7nN+4IYmrlqKxQjfTn0J39efuuo"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=JLFYQarGCqHmJoMKa5w8QZ0cFiCKeviZi4ufyIQemlk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354386"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=JLFYQarGCqHmJoMKa5w8QZ0cFiCKeviZi4ufyIQemlk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354386"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4594,"booking":{"firstname":"Keep","lastname":"Guest-ee9a7609","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4594
correlation: qa-5af651e4-6c5a-49ba-9a9f-185be91702d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5af651e4-6c5a-49ba-9a9f-185be91702d6
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-fa1d5ea0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}

--- response: 403 in 118 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:47 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354387"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354387"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4594
correlation: qa-ade88cc2-9d45-433a-91a6-b8bb5ed386f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ade88cc2-9d45-433a-91a6-b8bb5ed386f0
Content-Type: application/json

--- response: 200 in 135 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:47 GMT
Etag: W/"b2-T7frelJlFrfYhmu8MIU5/VnzRfE"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354387"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354387"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-ee9a7609","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-03","checkout":"2027-01-06"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-93ff3b79-3464-4648-a2ca-286902fe8825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93ff3b79-3464-4648-a2ca-286902fe8825
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 126 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:47 GMT
Etag: W/"1b-5jTMt+onrSK48HOLLZeCwbrJ8a4"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354387"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354387"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/4594
correlation: qa-cd6be5e4-0989-46ad-a7a1-146f1ef960a5

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-cd6be5e4-0989-46ad-a7a1-146f1ef960a5
Content-Type: application/json

--- response: 201 in 113 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:47 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354387"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=3VQw%2BZuzdgoi1JvsGyc1hShyc0js9BdI4SiToKLmMng%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354387"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/4594
correlation: qa-15d71b68-a407-4809-9445-9adecda27aab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15d71b68-a407-4809-9445-9adecda27aab
Content-Type: application/json

--- response: 404 in 113 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2026 03:19:48 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796354388"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0XpwMb4TzzcZ7e7Gw1Eb%2FukiAgEC9rzozLGxi4tQz%2BY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796354388"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
