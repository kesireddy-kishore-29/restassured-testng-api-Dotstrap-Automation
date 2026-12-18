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
| 1 | `POST /booking` | 200 | 701 | `qa-0300f599-748c-4406-8f1c-215c33f8bdcc` |
| 2 | `PUT /booking/{id}` | 403 | 44 | `qa-38200125-dfdd-486b-83df-edead444440a` |
| 3 | `GET /booking/{id}` | 200 | 52 | `qa-96da1e7a-4093-4ac2-86c9-7fa2d817a0af` |
| 4 | `POST /auth` | 200 | 63 | `qa-a33828b7-ce6d-4c00-a774-94f5155bb67c` |
| 5 | `DELETE /booking/{id}` | 201 | 41 | `qa-bc278281-a7de-4455-8bc7-3637ff228477` |
| 6 | `GET /booking/{id}` | 404 | 42 | `qa-278a01a2-cd6a-48ae-896d-0f392a1adbf9` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-0300f599-748c-4406-8f1c-215c33f8bdcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0300f599-748c-4406-8f1c-215c33f8bdcc
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-1a5bbf7d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 200 in 701 ms ---
Content-Length: 207
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:10 GMT
Etag: W/"cf-FXOoqPVh7WMmuRk1V9VkUnnh86o"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=BVbCMKX4O389Moq%2BdTzRf7r1nSo5IvoD6VpWDWrsjS4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094810"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=BVbCMKX4O389Moq%2BdTzRf7r1nSo5IvoD6VpWDWrsjS4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094810"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":4923,"booking":{"firstname":"Keep","lastname":"Guest-1a5bbf7d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/4923
correlation: qa-38200125-dfdd-486b-83df-edead444440a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38200125-dfdd-486b-83df-edead444440a
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-368405e0","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}

--- response: 403 in 44 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:10 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=BVbCMKX4O389Moq%2BdTzRf7r1nSo5IvoD6VpWDWrsjS4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094810"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=BVbCMKX4O389Moq%2BdTzRf7r1nSo5IvoD6VpWDWrsjS4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094810"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/4923
correlation: qa-96da1e7a-4093-4ac2-86c9-7fa2d817a0af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96da1e7a-4093-4ac2-86c9-7fa2d817a0af
Content-Type: application/json

--- response: 200 in 52 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:10 GMT
Etag: W/"b2-z1v65eTagE+bdsUAlfpVhywfCic"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=BVbCMKX4O389Moq%2BdTzRf7r1nSo5IvoD6VpWDWrsjS4%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094810"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=BVbCMKX4O389Moq%2BdTzRf7r1nSo5IvoD6VpWDWrsjS4%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094810"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-1a5bbf7d","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-11","checkout":"2027-01-14"},"additionalneeds":"Breakfast"}
```

## 4. POST /auth

```text
#4 POST https://restful-booker.herokuapp.com/auth
correlation: qa-a33828b7-ce6d-4c00-a774-94f5155bb67c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a33828b7-ce6d-4c00-a774-94f5155bb67c
Content-Type: application/json

--- request body ---
{"username":"admin","password":"****"}

--- response: 200 in 63 ms ---
Content-Length: 27
Content-Type: application/json; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"1b-5HXLOr84vpB35jyszFjJU2M1xWQ"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"token":"****"}
```

## 5. DELETE /booking/{id}

```text
#5 DELETE https://restful-booker.herokuapp.com/booking/4923
correlation: qa-bc278281-a7de-4455-8bc7-3637ff228477

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-bc278281-a7de-4455-8bc7-3637ff228477
Content-Type: application/json

--- response: 201 in 41 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 6. GET /booking/{id}

```text
#6 GET https://restful-booker.herokuapp.com/booking/4923
correlation: qa-278a01a2-cd6a-48ae-896d-0f392a1adbf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-278a01a2-cd6a-48ae-896d-0f392a1adbf9
Content-Type: application/json

--- response: 404 in 42 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sat, 12 Dec 2026 17:00:11 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797094811"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=fYckA%2FZjOvd4L0xj67fQ%2FramigFk090yYE5GNpg9VOU%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797094811"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
