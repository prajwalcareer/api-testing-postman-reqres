# API Testing using Postman - ReqRes API

## Project Overview
Tested REST API endpoints on ReqRes dummy API
using Postman with all HTTP methods.

## What This Project Covers
- GET request to fetch all users
- GET request to fetch single user by ID
- POST request to create a new user
- PUT request to update existing user
- DELETE request to delete a user
- Validated status codes for all requests
- Validated response body and data

## Tools & Technologies
- Postman
- REST API
- JSON
- ReqRes API (reqres.in)

## Test Results
| Request | Method | Status Code | Result |
|---------|--------|-------------|--------|
| Get All Users | GET | 200 OK | ✅ Pass |
| Get Single User | GET | 200 OK | ✅ Pass |
| Create User | POST | 201 Created | ✅ Pass |
| Update User | PUT | 200 OK | ✅ Pass |
| Delete User | DELETE | 204 No Content | ✅ Pass |

## Key Concepts Learned
- HTTP methods GET POST PUT DELETE
- Status codes 200 201 204 401 403
- Request headers and API authentication
- JSON request body and response validation
- API key authentication using headers

## How to Use This Collection
- Download the JSON file from this repository
- Open Postman
- Click Import
- Select the downloaded JSON file
- All requests will be ready to run
