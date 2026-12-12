# REST API Testing Suite – Postman

## Project Overview

This project demonstrates REST API testing using Postman and JavaScript-based test assertions. The test suite uses the public JSONPlaceholder API to validate HTTP methods, response status codes, response payloads, data types, and basic response-time behaviour.

The collection contains six test scenarios covering GET, POST, PUT, and DELETE operations.

## Tools and Technologies

- Postman
- REST APIs
- JavaScript (Postman test scripts)
- JSON
- JSONPlaceholder API
- GitHub

## API Under Test

**Base URL:** https://jsonplaceholder.typicode.com/

JSONPlaceholder is a free fake REST API intended for testing and prototyping.

## Test Scenarios

| Test ID | Scenario | HTTP Method | Expected Result |
|---|---|---|---|
| TC01 | Retrieve all posts | GET | 200 OK; response is a non-empty array |
| TC02 | Retrieve a single post | GET | 200 OK; expected post fields are present |
| TC03 | Retrieve an invalid post ID | GET | 404 NOT FOUND; response is an empty object |
| TC04 | Create a post | POST | 201 Created; response contains submitted data and an ID |
| TC05 | Update a post | PUT | 200 OK; response contains updated post data |
| TC06 | Delete a post | DELETE | 200 OK; response is an empty object |

## Validation and Assertions

The Postman collection includes JavaScript test scripts to validate:

- HTTP response status codes
- Response payload structure
- Required JSON fields
- Data types and field values
- Empty response objects for the invalid-resource and delete scenarios
- Response time for the all-posts request

## Execution

1. Install and open Postman.
2. Import `collection/Jar_SDET_API_Testing.postman_collection.json`.
3. Open the imported collection.
4. Select **Run** to execute the collection.
5. Review the results in Collection Runner.

**Execution result:** All six requests passed in the Collection Runner during project validation.

## Project Structure

- `collection/` – Exported Postman collection.
- `documentation/` – Test-case documentation.
- `evidence/` – Screenshots of individual test results and collection execution.

## Important Note

JSONPlaceholder is a simulated API. POST, PUT, and DELETE requests return representative responses, but changes are not permanently stored on the server. The tests validate the returned API responses rather than persistent database changes.

## Learning Outcomes

- Understanding REST API request methods.
- Creating and organizing API test collections in Postman.
- Writing JavaScript assertions in Postman.
- Designing positive and negative API test scenarios.
- Validating HTTP responses and JSON payloads.
- Executing a collection-level regression run.
- Documenting test cases and execution evidence.
