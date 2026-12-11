# Transcript: An update without a valid token is refused and changes nothing [Optional[not-a-real-token]]

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#updateWithoutAValidTokenIsRefused[1]` |
| Features | FEAT-AUTH-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 17 | `qa-624d6419-1cf9-42c6-8ca4-4a2aa6fd16e1` |
| 2 | `PUT /booking/{id}` | 403 | 16 | `qa-203ce4fb-40a3-4b95-9095-b6bf14200f40` |
| 3 | `GET /booking/{id}` | 200 | 17 | `qa-51ca0d43-f215-4278-a07e-c26e00acee32` |
| 4 | `DELETE /booking/{id}` | 201 | 18 | `qa-d14a3125-ccbd-4d96-9257-0366c20a20a3` |
| 5 | `GET /booking/{id}` | 404 | 16 | `qa-3ef12a00-0cd3-4520-b17c-19986e00a993` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-624d6419-1cf9-42c6-8ca4-4a2aa6fd16e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-624d6419-1cf9-42c6-8ca4-4a2aa6fd16e1
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-5a7ac4eb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}

--- response: 200 in 17 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"cf-Ot5j//3aBEU7owsw3ww1RYoLjsA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":3850,"booking":{"firstname":"Keep","lastname":"Guest-5a7ac4eb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/3850
correlation: qa-203ce4fb-40a3-4b95-9095-b6bf14200f40

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-203ce4fb-40a3-4b95-9095-b6bf14200f40
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-736a5a69","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}

--- response: 403 in 16 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/3850
correlation: qa-51ca0d43-f215-4278-a07e-c26e00acee32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51ca0d43-f215-4278-a07e-c26e00acee32
Content-Type: application/json

--- response: 200 in 17 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:18 GMT
Etag: W/"b2-mJLkaKJr7lIUetjid0PRN1AuPgM"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921898"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=WDNtL%2B2080G3v8uh2KyZ3pefu%2BKB2F%2FqqaMOz6Z7ZgU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921898"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-5a7ac4eb","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-09","checkout":"2027-01-12"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/3850
correlation: qa-d14a3125-ccbd-4d96-9257-0366c20a20a3

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-d14a3125-ccbd-4d96-9257-0366c20a20a3
Content-Type: application/json

--- response: 201 in 18 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:19 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0RDL4cCh5m97VLN20ibbB5BwHGc6%2F9yHNrT48YIltuM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921899"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0RDL4cCh5m97VLN20ibbB5BwHGc6%2F9yHNrT48YIltuM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921899"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/3850
correlation: qa-3ef12a00-0cd3-4520-b17c-19986e00a993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ef12a00-0cd3-4520-b17c-19986e00a993
Content-Type: application/json

--- response: 404 in 16 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Thu, 10 Dec 2026 16:58:19 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=0RDL4cCh5m97VLN20ibbB5BwHGc6%2F9yHNrT48YIltuM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1796921899"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=0RDL4cCh5m97VLN20ibbB5BwHGc6%2F9yHNrT48YIltuM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1796921899"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
