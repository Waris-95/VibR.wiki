# 📋 Route Planning

## 🌐 Websockets Requirement
For this project, Websockets are required. Refer to the official [Flask-SocketIO documentation](https://flask-socketio.readthedocs.io/en/latest/).

## 🌍 Base URL
All routes begin with: `/api/...`

---

## Table of Contents
1. [Authentication](#authentication)
    - [Get Current User](#get-current-user)
    - [Sign Up](#sign-up)
    - [Log In](#log-in)
    - [Log Out](#log-out)
2. [Messages](#messages)
    - [Send Message](#send-message)
    - [Get Messages](#get-messages)
3. [Users](#users)
    - [Get Users for Sidebar](#get-users-for-sidebar)

## Authentication

### Get Current User
- **URL:** `/api/auth/me`
- **Method:** `GET`
- **Protected:** Yes
- **Description:** Retrieves the current authenticated user's information.
- **Headers:**
  - `Cookie`: `jwt` (JWT token)
- **Response:**
  - `200 OK`:
    ```json
    {
      "id": "string",
      "fullName": "string",
      "username": "string",
      "profilePic": "string"
    }
    ```
  - `401 Unauthorized`:
    ```json
    {
      "error": "Unauthorized - No token provided"
    }
    ```
  - `404 Not Found`:
    ```json
    {
      "error": "User not found"
    }
    ```

### Sign Up
- **URL:** `/api/auth/signup`
- **Method:** `POST`
- **Description:** Creates a new user account.
- **Request Body:**
    ```json
    {
      "fullName": "string",
      "username": "string",
      "password": "string",
      "confirmPassword": "string",
      "gender": "male" | "female"
    }
    ```
- **Response:**
  - `201 Created`:
    ```json
    {
      "id": "string",
      "fullName": "string",
      "username": "string",
      "profilePic": "string"
    }
    ```
  - `400 Bad Request`:
    ```json
    {
      "error": "Please fill in all fields"
    }
    ```
    ```json
    {
      "error": "Passwords don't match"
    }
    ```
    ```json
    {
      "error": "Username already exists"
    }
    ```
  - `500 Internal Server Error`:
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

### Log In
- **URL:** `/api/auth/login`
- **Method:** `POST`
- **Description:** Logs in an existing user.
- **Request Body:**
    ```json
    {
      "username": "string",
      "password": "string"
    }
    ```
- **Response:**
  - `200 OK`:
    ```json
    {
      "id": "string",
      "fullName": "string",
      "username": "string",
      "profilePic": "string"
    }
    ```
  - `400 Bad Request`:
    ```json
    {
      "error": "Invalid credentials"
    }
    ```
  - `500 Internal Server Error`:
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

### Log Out
- **URL:** `/api/auth/logout`
- **Method:** `POST`
- **Description:** Logs out the current user.
- **Response:**
  - `200 OK`:
    ```json
    {
      "message": "Logged out successfully"
    }
    ```
  - `500 Internal Server Error`:
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

## Messages

### Send Message
- **URL:** `/api/messages/:receiverId`
- **Method:** `POST`
- **Protected:** Yes
- **Description:** Sends a message to a specified user.
- **Request Body:**
    ```json
    {
      "message": "string"
    }
    ```
- **Response:**
  - `201 Created`:
    ```json
    {
      "id": "string",
      "senderId": "string",
      "body": "string",
      "conversationId": "string",
      "createdAt": "timestamp",
      "updatedAt": "timestamp"
    }
    ```
  - `500 Internal Server Error`:
    ```json
    {
      "error": "Internal server error"
    }
    ```

### Get Messages
- **URL:** `/api/messages/:userToChatId`
- **Method:** `GET`
- **Protected:** Yes
- **Description:** Retrieves messages from a conversation with a specified user.
- **Response:**
  - `200 OK`:
    ```json
    [
      {
        "id": "string",
        "senderId": "string",
        "body": "string",
        "conversationId": "string",
        "createdAt": "timestamp",
        "updatedAt": "timestamp"
      }
    ]
    ```
  - `500 Internal Server Error`:
    ```json
    {
      "error": "Internal server error"
    }
    ```

## Users

### Get Users for Sidebar
- **URL:** `/api/users/sidebar`
- **Method:** `GET`
- **Protected:** Yes
- **Description:** Retrieves a list of users for the sidebar, excluding the authenticated user.
- **Response:**
  - `200 OK`:
    ```json
    [
      {
        "id": "string",
        "fullName": "string",
        "profilePic": "string"
      }
    ]
    ```
  - `500 Internal Server Error`:
    ```json
    {
      "error": "Internal server error"
    }
    ```
