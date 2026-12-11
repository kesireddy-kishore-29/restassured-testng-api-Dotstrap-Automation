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
| 1 | `POST /booking` | 200 | 828 | `qa-26b3e8ae-7652-458c-ba37-28f8a23eb0ab` |
| 2 | `PUT /booking/{id}` | 403 | 213 | `qa-1bba2da5-6eda-4e6c-9e1b-0ededa591efc` |
| 3 | `GET /booking/{id}` | 200 | 209 | `qa-101720bd-f274-465e-acd4-53502c16e4c4` |
| 4 | `POST /auth` | 200 | 199 | `qa-8aee67c6-2600-413d-8c3e-a271278ca1a7` |
| 5 | `DELETE /booking/{id}` | 201 | 199 | `qa-1128d5bd-a671-4986-9a0a-106459f02680` |
| 6 | `GET /booking/{id}` | 404 | 208 | `qa-9d522e19-3deb-42f3-872f-0b10365b9504` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-26b3e8ae-7652-458c-ba37-28f8a23eb0ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b3e8ae-7652-458c-ba37-28f8a23eb0ab
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-4334f381","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 200 in 828 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:50 GMT
Etag: W/"cf-CtADDtCMsxBlykrv+dcpecHhgyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=ZB0uAWJu34sF%2F%2BKly1I8eAWy%2FM3abQaYV89541w9fmM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258450"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=ZB0uAWJu34sF%2F%2BKly1I8eAWy%2FM3abQaYV89541w9fmM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258450"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":5067,"booking":{"firstname":"Keep","lastname":"Guest-4334f381","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/5067
correlation: qa-1bba2da5-6eda-4e6c-9e1b-0ededa591efc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bba2da5-6eda-4e6c-9e1b-0ededa591efc
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-cfdb896a","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}

--- response: 403 in 213 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:51 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qJ%2FgWuRT3%2FUpJ8n%2FfokG%2BIsFbAwp2lg6V0OkPxWiVA0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258451"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qJ%2FgWuRT3%2FUpJ8n%2FfokG%2BIsFbAwp2lg6V0OkPxWiVA0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258451"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/5067
correlation: qa-101720bd-f274-465e-acd4-53502c16e4c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-101720bd-f274-465e-acd4-53502c16e4c4
Content-Type: application/json

--- response: 200 in 209 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:51 GMT
Etag: W/"b2-WvI1yEr9iJq18MI30i45SdZ4lEM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=qJ%2FgWuRT3%2FUpJ8n%2FfokG%2BIsFbAwp2lg6V0OkPxWiVA0%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258451"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=qJ%2FgWuRT3%2FUpJ8n%2FfokG%2BIsFbAwp2lg6V0OkPxWiVA0%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258451"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-4334f381","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-02","checkout":"2027-01-05"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-8aee67c6-2600-413d-8c3e-a271278ca1a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aee67c6-2600-413d-8c3e-a271278ca1a7
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 199 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"1b-l0o31FutLkdnLuol7Iazzg2nsLk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/5067
correlation: qa-1128d5bd-a671-4986-9a0a-106459f02680

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1128d5bd-a671-4986-9a0a-106459f02680
Content-Type: application/json

--- response: 201 in 199 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/5067
correlation: qa-9d522e19-3deb-42f3-872f-0b10365b9504

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d522e19-3deb-42f3-872f-0b10365b9504
Content-Type: application/json

--- response: 404 in 208 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 03 Dec 2026 00:40:52 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796258452"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0Jstoql5iXdjAl8m7tGG60ZJhJOLs%2FF3SIxzNaN6wZo%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796258452"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
