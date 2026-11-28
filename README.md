# ReqRes API Testing – Postman

## Project Overview
This project focuses on testing RESTful APIs using **Postman** and the [ReqRes API](https://reqres.in/). It covers different HTTP methods, API endpoints, and response validation using automated test scripts.

## Test Coverage
The collection includes the following API operations:

- **GET** – List Users, Single User, List Resources, and Generic Resource.
- **POST** – Register and Login.
- **PUT** – Update User.
- **DELETE** – Delete User.

## Testing & Validation
Postman test scripts are used to validate:

- HTTP response status codes.
- Response body structure and required fields.
- Pagination information.
- User data validation (e.g., checking for a specific user).
- Random user ID generation using environment variables.
- API response time (less than 3 seconds).

## Tools & Technologies
- Postman
- REST API
- JavaScript (Postman Tests)
- ReqRes API

## How to Run
1. Clone or download this repository.
2. Import the Postman collection into Postman.
3. Configure the required environment variable `Base_URL`.
4. Add the required API key in the request headers.
5. Run the collection using Collection Runner.

## Project Objective
To practice API testing fundamentals, understand HTTP methods, validate API responses, and automate test scenarios using Postman.

---
**Author:** Ahmed Bilal
