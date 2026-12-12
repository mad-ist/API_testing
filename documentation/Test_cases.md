# API Test Case Documentation

**Project:** REST API Testing Suite – Postman  
**Base URL:** `https://jsonplaceholder.typicode.com/`  
**API:** JSONPlaceholder

## TC01 – Get All Posts

- **Method:** GET
- **Endpoint:** `/posts`
- **Objective:** Verify that the API returns a list of posts.
- **Expected status:** 200 OK

**Validations:**
1. Response status is 200.
2. Response time is below 2000 ms.
3. Response body is an array.
4. Response array is not empty.
5. First post contains the required fields.

## TC02 – Get Single Post

- **Method:** GET
- **Endpoint:** `/posts/1`
- **Objective:** Verify retrieval of a specific post.
- **Expected status:** 200 OK

**Validations:**
1. Response status is 200.
2. Returned post ID is 1.
3. `userId` is numeric.
4. `title` is not empty.
5. `body` is not empty.

## TC03 – Invalid Post ID

- **Method:** GET
- **Endpoint:** `/posts/9999`
- **Objective:** Verify the API response for a post ID that does not exist.
- **Expected status:** 404 NOT FOUND with an empty JSON object.

**Validations:**
1. Response status is 404.
2. Response body is an empty object.

**Observation:** JSONPlaceholder returns an empty object with HTTP 404 for this request rather than a 200 response.

## TC04 – Create Post

- **Method:** POST
- **Endpoint:** `/posts`
- **Objective:** Verify that the API accepts a new post payload.
- **Expected status:** 201 Created

**Request body:**

```json
{
  "title": "Jar SDET Testing",
  "body": "Testing API functionality using Postman",
  "userId": 1
}
```

**Validations:**
1. Response status is 201.
2. Response contains a generated ID.
3. Returned title matches the submitted title.
4. Returned `userId` matches the submitted value.

## TC05 – Update Post

- **Method:** PUT
- **Endpoint:** `/posts/1`
- **Objective:** Verify that the API accepts an updated post payload.
- **Expected status:** 200 OK

**Request body:**

```json
{
  "id": 1,
  "title": "Updated Jar SDET Project",
  "body": "Validating PUT request functionality",
  "userId": 1
}
```

**Validations:**
1. Response status is 200.
2. Returned ID is 1.
3. Returned title matches the updated title.
4. Returned body matches the updated body.
5. Returned `userId` matches the submitted value.

## TC06 – Delete Post

- **Method:** DELETE
- **Endpoint:** `/posts/1`
- **Objective:** Verify the API response to a delete request.
- **Expected status:** 200 OK with an empty JSON object.

**Validations:**
1. Response status is 200.
2. Response body is a JSON object.
3. Response object is empty.

## Execution Summary

| Metric | Result |
|---|---:|
| Total requests | 6 |
| Requests passed | 6 |
| Requests failed | 0 |
| Overall result | PASS |

All six requests were executed successfully using Postman Collection Runner.

## Scope and Limitations

This project validates API response behaviour using JSONPlaceholder. It does not verify persistent database changes because JSONPlaceholder simulates write operations rather than permanently storing them.
