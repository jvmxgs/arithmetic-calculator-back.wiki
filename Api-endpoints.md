# Arithmetic Calculator API Endpoints

## 1. Division
- **URL:** `http://localhost:3001/api/v1/division`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
  ```json
  {
    "first_number": "78",
    "second_number": "8"
  }
  ```
- **Description:** Performs division between two numbers.

## 2. Addition
- **URL:** `http://localhost:3001/api/v1/addition`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
  ```json
  {
    "first_number": "80",
    "second_number": "60"
  }
  ```
- **Description:** Adds two numbers.

## 3. Division (Large Numbers)
- **URL:** `http://localhost:3001/api/v1/division`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "first_number": "123",
    "second_number": "144"
  }
  ```
- **Description:** Performs division between two numbers.

## 4. Create User
- **URL:** `http://localhost:3001/api/v1/users`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
  ```json
  {
    "first_name": "Victor",
    "last_name": "Frakenstein",
    "email": "victor@example.com",
    "password": "secret"
  }
  ```
- **Description:** Creates a new user.

## 5. Get Users
- **URL:** `http://localhost:3001/api/v1/users`
- **Method:** `GET`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Description:** Retrieves a list of users.

## 6. Get Records
- **URL:** `http://localhost:3001/api/v1/records`
- **Method:** `GET`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Description:** Retrieves a list of records.

## 7. Square Root
- **URL:** `http://localhost:3001/api/v1/sqrt`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
  ```json
  {
    "first_number": "9"
  }
  ```
- **Description:** Calculates the square root of a number.

## 8. Random String
- **URL:** `http://localhost:3001/api/v1/random-string`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
- **Description:** Generates a random string based on the given number.

## 9. Multiplication
- **URL:** `http://localhost:3001/api/v1/multiplication`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
  ```json
  {
    "first_number": "56",
    "second_number": "9"
  }
  ```
- **Description:** Multiplies two numbers.

## 10. Subtraction
- **URL:** `http://localhost:3001/api/v1/subtraction`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Authorization:** Bearer token required
- **Request Body:**
  ```json
  {
    "first_number": "8.6",
    "second_number": "8"
  }
  ```
- **Description:** Subtracts one number from another.

## 11. Login
- **URL:** `http://localhost:3001/api/v1/login`
- **Method:** `POST`
- **Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "email": "admin@example.com",
    "password": "secret"
  }
  ```
- **Description:** Authenticates a user and returns a token.
