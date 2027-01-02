# Transcript: A partial update changes only the named fields

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingCrudTest#partialUpdateChangesOnlyNamedFields` |
| Features | FEAT-BOOK-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 4 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /booking` | 200 | 258 | `qa-8bde1a5d-8a9a-4b0c-8cb9-3cfb5a7c710c` |
| 2 | `PATCH /booking/{id}` | 200 | 258 | `qa-72c78d9d-ed19-4990-af20-933d83df0d28` |
| 3 | `DELETE /booking/{id}` | 201 | 264 | `qa-1c6f6e29-4b05-40ad-b7ac-589d4f37cdb7` |
| 4 | `GET /booking/{id}` | 404 | 239 | `qa-c605d6ec-97df-446d-ae9c-4857eb3e0f88` |

## 1. POST /booking

```text
#1 POST https://restful-booker.herokuapp.com/booking
correlation: qa-8bde1a5d-8a9a-4b0c-8cb9-3cfb5a7c710c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bde1a5d-8a9a-4b0c-8cb9-3cfb5a7c710c
Content-Type: application/json

--- request body ---
{"firstname":"Linus","lastname":"Guest-9a69c4c3","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}

--- response: 200 in 258 ms ---
Content-Length: 206
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:13 GMT
Etag: W/"ce-kUJMlAM+TFXhgQLMPV0X5Bg691s"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623073"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=x0tGse5Fp110lGN6jm6YzuN8sN9umEwEnXvLwRRg1yM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623073"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"bookingid":72,"booking":{"firstname":"Linus","lastname":"Guest-9a69c4c3","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}}
```

## 2. PATCH /booking/{id}

```text
#2 PATCH https://restful-booker.herokuapp.com/booking/72
correlation: qa-72c78d9d-ed19-4990-af20-933d83df0d28

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-72c78d9d-ed19-4990-af20-933d83df0d28
Content-Type: application/json

--- request body ---
{"totalprice":175}

--- response: 200 in 258 ms ---
Content-Length: 179
Content-Type: application/json; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:14 GMT
Etag: W/"b3-rWeJgsjRqaZrnhPyfRAwxZaq2UA"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623074"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623074"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

{"firstname":"Linus","lastname":"Guest-9a69c4c3","totalprice":175,"depositpaid":true,"bookingdates":{"checkin":"2027-01-29","checkout":"2027-02-01"},"additionalneeds":"Breakfast"}
```

## 3. DELETE /booking/{id}

```text
#3 DELETE https://restful-booker.herokuapp.com/booking/72
correlation: qa-1c6f6e29-4b05-40ad-b7ac-589d4f37cdb7

--- request headers ---
Accept: application/json
Cookie: ****
X-Correlation-Id: qa-1c6f6e29-4b05-40ad-b7ac-589d4f37cdb7
Content-Type: application/json

--- response: 201 in 264 ms ---
Content-Length: 7
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:14 GMT
Etag: W/"7-rM9AyJuqT6iOan/xHh+AW+7K/T8"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623074"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623074"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Created
```

## 4. GET /booking/{id}

```text
#4 GET https://restful-booker.herokuapp.com/booking/72
correlation: qa-c605d6ec-97df-446d-ae9c-4857eb3e0f88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c605d6ec-97df-446d-ae9c-4857eb3e0f88
Content-Type: application/json

--- response: 404 in 239 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Wed, 30 Dec 2026 09:31:14 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1798623074"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=iJZdZLknDKquv30OZnOXTQLrrw0eGVaw5PwUJIsxG%2FI%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1798623074"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
