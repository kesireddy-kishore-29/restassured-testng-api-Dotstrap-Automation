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
| 1 | `POST /booking` | 200 | 181 | `qa-7bfc969b-90dc-45b2-9045-f436097c8da1` |
| 2 | `PUT /booking/{id}` | 403 | 187 | `qa-e8408e54-371a-449d-b27c-4e57ee64efc9` |
| 3 | `GET /booking/{id}` | 200 | 180 | `qa-ccb5447e-5f1b-4b0c-9eff-8a1ac0b1b1fa` |
| 4 | `DELETE /booking/{id}` | 201 | 179 | `qa-fb744fbe-b2c0-4cbd-be38-ff93394c11f4` |
| 5 | `GET /booking/{id}` | 404 | 185 | `qa-93686bb8-1fad-4df1-97bd-356921b854f4` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-7bfc969b-90dc-45b2-9045-f436097c8da1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bfc969b-90dc-45b2-9045-f436097c8da1
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-9d06bf36","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 200 in 181 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"ce-ENc3IV9E2qezQ6JXqKTzRGnO6s0"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":700,"booking":{"firstname":"Keep","lastname":"Guest-9d06bf36","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/700
correlation: qa-e8408e54-371a-449d-b27c-4e57ee64efc9

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-e8408e54-371a-449d-b27c-4e57ee64efc9
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-9af1968c","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}

--- response: 403 in 187 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:14 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013334"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=21uRaZ3WoGZtV%2Ft5kSgF6vgnKA5L9lmd3F7S7PRN%2BSA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013334"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/700
correlation: qa-ccb5447e-5f1b-4b0c-9eff-8a1ac0b1b1fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb5447e-5f1b-4b0c-9eff-8a1ac0b1b1fa
Content-Type: application/json

--- response: 200 in 180 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"b2-8591RW7Wpx2SClls0I+50zZeHHs"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-9d06bf36","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-10","checkout":"2027-01-13"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/700
correlation: qa-fb744fbe-b2c0-4cbd-be38-ff93394c11f4

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-fb744fbe-b2c0-4cbd-be38-ff93394c11f4
Content-Type: application/json

--- response: 201 in 179 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/700
correlation: qa-93686bb8-1fad-4df1-97bd-356921b854f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93686bb8-1fad-4df1-97bd-356921b854f4
Content-Type: application/json

--- response: 404 in 185 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 11 Dec 2026 18:22:15 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797013335"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=YZBPO0TSMMdUVNc9u%2Fj4ig3JEJ3fHn%2B0XQ8gEmb7jRM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797013335"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
