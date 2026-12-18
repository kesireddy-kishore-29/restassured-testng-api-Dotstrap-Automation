# Transcript: An unknown booking is a 404

| | |
|---|---|
| Test | `com.qaautomation.tests.booker.BookingNegativeTest#unknownBookingIsA404` |
| Features | FEAT-NEG-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 1 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `GET /booking/{id}` | 404 | 843 | `qa-94850a0e-a30d-422b-b166-8076ea5b5c1b` |

## 1. GET /booking/{id}

```text
#1 GET https://restful-booker.herokuapp.com/booking/999999999
correlation: qa-94850a0e-a30d-422b-b166-8076ea5b5c1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94850a0e-a30d-422b-b166-8076ea5b5c1b
Content-Type: application/json

--- response: 404 in 843 ms ---
Content-Length: 9
Content-Type: text/plain; charset=utf-8
Date: Sun, 13 Dec 2026 16:11:32 GMT
Etag: W/"9-0gXL1ngzMqISxa6S1zx3F4wtLyg"
Nel: {"report_to":"heroku-nel","response_headers":["Via"],"max_age":3600,"success_fraction":0.01,"failure_fraction":0.1}
Report-To: {"group":"heroku-nel","endpoints":[{"url":"https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D\u0026sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add\u0026ts=1797178292"}],"max_age":3600}
Reporting-Endpoints: heroku-nel="https://nel.heroku.com/reports?s=FGAOm7r1HU3Q324FrNdJTAiWVwHgu1z3kVena6E3oNM%3D&sid=c46efe9b-d3d2-4a0c-8c76-bfafa16c5add&ts=1797178292"
Server: Heroku
Via: 1.1 heroku-router
X-Powered-By: Express

Not Found
```
