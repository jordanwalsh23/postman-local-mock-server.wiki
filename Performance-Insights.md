Below are some metrics gained through executing simple performance tests to validate how this project handles load.

## Test Setup

### Load Profile

* 500 Virtual Users
* 60s Ramp Period
* 5 minute test duration

### Collection Under Test

Simple collection with 2 requests:
1. A GET request with a JSON response, and
2. A POST request with a JSON response

### Server Specs

This test was run on an Amazon t2.2xlarge server (8 CPU, 32 Gb RAM). 

## Result

Overall the system performed well with an average of 232 transactions per/second for each endpoint.

<img width="1523" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/ceee8721-772b-419f-a66f-33999abc70ca">

### Transactions Per Second

<img width="1530" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/ca88d1d0-1fe7-4c3d-bd26-191b09b134fe">

### Response Times Breakdown

<img width="1531" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/8b2582d8-8b10-4fe2-824f-a1579e0d957c">

### Response Time vs Threads

<img width="1527" alt="image" src="https://github.com/jordanwalsh23/postman-local-mock-server/assets/1388936/666c359e-7730-46df-b30d-1d32e0aac53f">

## Insights

The Post Request uses an `x-mock-match` header that skips a large part of the request matching logic. This is clearly visible in the response-time vs threads result.

The Get request iterates through the response options to find the result. This could benefit from some kind of caching layer to improve performance, however an average of ~232 tps is acceptable from a single server.

In the event we want to get this into the 1000s of tps we would need to optimise the code to cache similar responses and return these immediately.


