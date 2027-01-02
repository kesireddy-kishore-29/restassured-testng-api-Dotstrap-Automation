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
| 1 | `POST /booking` | 200 | 101 | `qa-6dbf44da-f079-4721-80a5-59f2b7f6ca5a` |
| 2 | `PUT /booking/{id}` | 403 | 111 | `qa-1fb7177f-2d39-4b5e-90f3-758bff8fc62d` |
| 3 | `GET /booking/{id}` | 200 | 115 | `qa-c0bcbbf6-f8d6-4210-842b-88558badd665` |
| 4 | `DELETE /booking/{id}` | 201 | 96 | `qa-ebc10c94-583b-4549-8a46-091ac93dacda` |
| 5 | `GET /booking/{id}` | 404 | 112 | `qa-efb66e6d-4d3f-4b8a-8789-392a3255f41a` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-6dbf44da-f079-4721-80a5-59f2b7f6ca5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dbf44da-f079-4721-80a5-59f2b7f6ca5a
Content-Type: application/json

--- request body ---
{"firstname":"Keep","lastname":"Guest-f6b9f133","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 200 in 101 ms ---
Content-Length: 205
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"cd-jMMC/Yul2Ck3ZSgBtI6+J6o10T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":89,"booking":{"firstname":"Keep","lastname":"Guest-f6b9f133","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}}
```

## 2. PUT /booking/{id}

```text
#2 PUT https://restful-booker.herokuapp.com/booking/89
correlation: qa-1fb7177f-2d39-4b5e-90f3-758bff8fc62d

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1fb7177f-2d39-4b5e-90f3-758bff8fc62d
Content-Type: application/json

--- request body ---
{"firstname":"Changed","lastname":"Guest-0a8a4916","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}

--- response: 403 in 111 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"9-PatfYBLj4Um1qTm5zrukoLhNyPU"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Forbidden
```

## 3. GET /booking/{id}

```text
#3 GET https://restful-booker.herokuapp.com/booking/89
correlation: qa-c0bcbbf6-f8d6-4210-842b-88558badd665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0bcbbf6-f8d6-4210-842b-88558badd665
Content-Type: application/json

--- response: 200 in 115 ms ---
Content-Length: 178
Content-Type: application/json; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"b2-pH5Gr93FRbmPMDMSSryRdqcg65w"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Keep","lastname":"Guest-f6b9f133","totalprice":120,"depositpaid":true,"bookingdates":{"checkin":"2027-01-24","checkout":"2027-01-27"},"additionalneeds":"Breakfast"}
```

## 4. DELETE /booking/{id}

```text
#4 DELETE https://restful-booker.herokuapp.com/booking/89
correlation: qa-ebc10c94-583b-4549-8a46-091ac93dacda

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-ebc10c94-583b-4549-8a46-091ac93dacda
Content-Type: application/json

--- response: 201 in 96 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:07 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189867"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=2KQ0uYPPzczb%2BCj98XH3BMfoCVPYOHBM0t8PetOxwZY%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189867"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 5. GET /booking/{id}

```text
#5 GET https://restful-booker.herokuapp.com/booking/89
correlation: qa-efb66e6d-4d3f-4b8a-8789-392a3255f41a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efb66e6d-4d3f-4b8a-8789-392a3255f41a
Content-Type: application/json

--- response: 404 in 112 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Fri, 25 Dec 2026 09:11:08 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798189868"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=pbqeVwJxJedooOGt0oEM66ABcReJaACMBsFo%2Fi%2FR3WA%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798189868"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
