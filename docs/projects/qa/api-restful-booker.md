# API Testing – Restful-Booker (Postman & Newman)

API testing of [Restful-Booker](https://restful-booker.herokuapp.com), a public hotel booking practice API, using Postman test scripts and Newman reports.

---

## Objective

Check that authentication and booking operations return the correct status codes and data, including when the input is invalid.

## Technology Stack

| Technology      | Purpose                              |
| --------------- | ------------------------------------ |
| Postman         | Requests, test scripts and execution |
| Newman          | Command-line runs                    |
| htmlextra/JUnit | Test reports                         |

## Test Coverage

| Collection folder     | What it checks                        |
| --------------------- | ------------------------------------- |
| Auth                  | Token creation with valid/invalid input |
| Health                | `/ping` availability                  |
| Booking-Create        | `POST /booking`                       |
| Booking-Read          | List, filter and get by ID            |
| Booking-Update        | `PUT /booking/{id}`                   |
| Booking-PartialUpdate | `PATCH /booking/{id}`                 |
| Booking-Delete        | `DELETE /booking/{id}`                |
| Flow&NFR              | End-to-end create–read–update–delete flow |

## Results

Manual execution in Postman: **61 test cases — 38 passed, 23 failed.**

**13 defects** were documented: 7 major and 6 minor. Examples:

- Wrong credentials return `200` instead of `401`.
- Missing mandatory booking fields cause `500` instead of `400`.
- A check-in date later than the check-out date is accepted.
- An invalid `totalprice` type is accepted and stored as `null`.

The latest Newman report in the repository (7 December 2026) covers the `Flow&NFR` folder, with 24 checks and no failures.

!!! note
    Restful-Booker is a shared sandbox with intentional bugs, so data and results can change.

## How to Run

```bash
git clone https://github.com/CodeWithSalma/Postman-RestfulBooker-API.git
cd Postman-RestfulBooker-API
npm install -g newman newman-reporter-htmlextra
newman run RestfulBookerPostman.postman_collection.json -e Local.postman_environment.json -r cli,htmlextra
```

Set the demo credentials as described in the repository README before running.

## Repository

[Postman-RestfulBooker-API](https://github.com/CodeWithSalma/Postman-RestfulBooker-API)
