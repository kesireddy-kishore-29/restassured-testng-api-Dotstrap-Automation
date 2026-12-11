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
| 1 | `POST /booking` | 200 | 935 | `qa-59ab5832-89a3-4c6d-be26-7dcdf476edec` |
| 2 | `PUT /booking/{id}` | 403 | 154 | `qa-199dce3a-3024-47d6-8681-411d7560e616` |
| 3 | `GET /booking/{id}` | 200 | 273 | `qa-fd4c9991-eb82-4aed-8825-96ab93e985b7` |
| 4 | `POST /auth` | 200 | 161 | `qa-9845d855-9461-421d-8fc9-381388566371` |
| 5 | `DELETE /booking/{id}` | 201 | 272 | `qa-00dafa4a-2fa1-424d-b24a-fb5ff1da0998` |
| 6 | `GET /booking/{id}` | 404 | 148 | `qa-a94eb97f-7685-4744-b7bb-22e7fb7d15db` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-59ab5832-89a3-4c6d-be26-7dcdf476edec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59ab5832-89a3-4c6d-be26-7dcdf476edec
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-508dbed5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 200 in 935 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:37 GMT
Etag: W/"ce-zMPizTaj6N6/Bqfj/VsD4/kljPw"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QJHbRVxi62gEMyDmchBWHhuNfdZPwQ%2F%2FC3xKk7uEKd0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153497"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QJHbRVxi62gEMyDmchBWHhuNfdZPwQ%2F%2FC3xKk7uEKd0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153497"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":262,"booking":{"firstname":"Keep","lastname":"Guest-508dbed5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/262
correlation: qa-199dce3a-3024-47d6-8681-411d7560e616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-199dce3a-3024-47d6-8681-411d7560e616
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-9be3b284","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}

--- response: 403 in 154 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:37 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QJHbRVxi62gEMyDmchBWHhuNfdZPwQ%2F%2FC3xKk7uEKd0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153497"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QJHbRVxi62gEMyDmchBWHhuNfdZPwQ%2F%2FC3xKk7uEKd0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153497"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/262
correlation: qa-fd4c9991-eb82-4aed-8825-96ab93e985b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd4c9991-eb82-4aed-8825-96ab93e985b7
Content-Type: application/json

--- response: 200 in 273 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:37 GMT
Etag: W/"b2-567Vqi7G91ZnUiRJiD6C9sfFqU8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=QJHbRVxi62gEMyDmchBWHhuNfdZPwQ%2F%2FC3xKk7uEKd0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153497"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=QJHbRVxi62gEMyDmchBWHhuNfdZPwQ%2F%2FC3xKk7uEKd0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153497"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-508dbed5","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2026-12-31","checkout":"2027-01-03"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-9845d855-9461-421d-8fc9-381388566371

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9845d855-9461-421d-8fc9-381388566371
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 161 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:38 GMT
Etag: W/"1b-garndPFuIg2uAe8pxe4Kaql7fvI"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153498"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153498"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/262
correlation: qa-00dafa4a-2fa1-424d-b24a-fb5ff1da0998

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-00dafa4a-2fa1-424d-b24a-fb5ff1da0998
Content-Type: application/json

--- response: 201 in 272 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:38 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153498"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5xHoqzLdnm9poEFwAZ5Azng%2FA7as58ZecAe2YKE%2BqEM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153498"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/262
correlation: qa-a94eb97f-7685-4744-b7bb-22e7fb7d15db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a94eb97f-7685-4744-b7bb-22e7fb7d15db
Content-Type: application/json

--- response: 404 in 148 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Tue, 01 Dec 2026 19:31:39 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796153499"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=McGoAMvCnFXWZZBZhYhV3ubIm%2BjF42DfdJpeYX5NPAk%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796153499"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
