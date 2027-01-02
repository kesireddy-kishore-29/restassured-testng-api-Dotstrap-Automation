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
| 1 | `POST /booking` | 200 | 961 | `qa-6163f3f4-c7f4-46f2-ae78-d2ff00c9dc4f` |
| 2 | `PUT /booking/{id}` | 403 | 235 | `qa-0a088920-2853-40e4-ac0d-7b99a5f4faa0` |
| 3 | `GET /booking/{id}` | 200 | 244 | `qa-c09bf8ab-5d53-477c-b493-aa4657ea3ae4` |
| 4 | `POST /auth` | 200 | 226 | `qa-4540cce8-9cda-48f5-aa4f-daf28dcc4895` |
| 5 | `DELETE /booking/{id}` | 201 | 226 | `qa-2f08a2c8-64ba-43ad-b1eb-73ef85254126` |
| 6 | `GET /booking/{id}` | 404 | 229 | `qa-741bc2f2-b5b8-457b-a068-f53f02aab73f` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6163f3f4-c7f4-46f2-ae78-d2ff00c9dc4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6163f3f4-c7f4-46f2-ae78-d2ff00c9dc4f
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-6d3490ba","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 200 in 961 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:13 GMT
Etag: W/"cf-uGsHTE61rc8YFd/K2owintrWI5A"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=AEEFIAXpMUIAdFBLJ3VDbE64b%2FRtQj48nEllwteuB%2Bc%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102753"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=AEEFIAXpMUIAdFBLJ3VDbE64b%2FRtQj48nEllwteuB%2Bc%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102753"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4404,"booking":{"firstname":"Keep","lastname":"Guest-6d3490ba","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4404
correlation: qa-0a088920-2853-40e4-ac0d-7b99a5f4faa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a088920-2853-40e4-ac0d-7b99a5f4faa0
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-2e01df3a","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}

--- response: 403 in 235 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:14 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sfqo137i1AYCCqiiJRuaAY5rTN%2BpkF9h%2BoGd69X3NwU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102754"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sfqo137i1AYCCqiiJRuaAY5rTN%2BpkF9h%2BoGd69X3NwU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102754"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4404
correlation: qa-c09bf8ab-5d53-477c-b493-aa4657ea3ae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c09bf8ab-5d53-477c-b493-aa4657ea3ae4
Content-Type: application/json

--- response: 200 in 244 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:14 GMT
Etag: W/"b2-CSM/3ldavRHd4E4Sd0k9Q0ygWOk"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=sfqo137i1AYCCqiiJRuaAY5rTN%2BpkF9h%2BoGd69X3NwU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102754"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=sfqo137i1AYCCqiiJRuaAY5rTN%2BpkF9h%2BoGd69X3NwU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102754"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-6d3490ba","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-23","checkout":"2027-01-26"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-4540cce8-9cda-48f5-aa4f-daf28dcc4895

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4540cce8-9cda-48f5-aa4f-daf28dcc4895
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 226 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:15 GMT
Etag: W/"1b-JLWlmpVF4CR+2+AnCb14YdAmyCM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102755"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102755"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/4404
correlation: qa-2f08a2c8-64ba-43ad-b1eb-73ef85254126

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-2f08a2c8-64ba-43ad-b1eb-73ef85254126
Content-Type: application/json

--- response: 201 in 226 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:15 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102755"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102755"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/4404
correlation: qa-741bc2f2-b5b8-457b-a068-f53f02aab73f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-741bc2f2-b5b8-457b-a068-f53f02aab73f
Content-Type: application/json

--- response: 404 in 229 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 24 Dec 2026 08:59:15 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798102755"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=5Tc8iJQUgttaCoMXuq0qu5B8WpHs1b%2BKw2xfeVkS1oM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798102755"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
