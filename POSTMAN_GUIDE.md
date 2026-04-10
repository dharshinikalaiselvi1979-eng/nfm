# 📘 Postman API Guide – Creator’s Platform

---

## 📌 Overview

This Postman collection is designed to test and validate the Creator’s Platform API. It demonstrates authentication, environment variable usage, and full CRUD operations on content.

---

## ⚙️ Setup Instructions

1. Open Postman Desktop App
2. Import the collection file:

   * `postman_collection.json`
3. Import the environment file:

   * `local_environment.json`
4. Select the environment:

   * **Local Development**

---

## 🌐 Environment Variables

| Variable  | Description                                           |
| --------- | ----------------------------------------------------- |
| baseURL   | Base API URL (e.g., http://localhost:5000/api)        |
| authToken | JWT token for authentication (auto-saved after login) |
| creatorId | Stored after creating a creator                       |
| postId    | Stored after creating a post                          |

### 🔎 Why use variables?

Environment variables help avoid hardcoding values and allow easy switching between environments.

---

## 🔐 Authentication

Protected routes require:

Authorization: Bearer {{authToken}}

The token is automatically stored using test scripts after successful login.

---

## 📂 Collection Structure

```
Creator's Platform API
├── Health
│   └── Health Check
│
├── Auth
│   ├── Register User
│   └── Login User
│
└── Posts
    ├── Create Creator
    ├── Get All Posts
    ├── Create Post
    ├── Update Post
    └── Delete Post
```

---

## ▶️ Execution Order

Run requests in this order to ensure proper data flow:

1. Register User
2. Login User
3. Create Creator
4. Get All Posts
5. Create Post
6. Update Post
7. Delete Post

### ⚠️ Important:

* Do not skip steps
* Do not restart the server in between
* Token and IDs are generated dynamically

---

## 🧪 Test Scripts

Test scripts are added to validate API functionality and automate checks.

### ✔ What is validated?

* Status codes (200, 201, 204)
* Response format (JSON / Array)
* Automatic saving of variables:

  * `authToken`
  * `creatorId`
  * `postId`

### ✔ Example Test:

```javascript
pm.test("Status is 200", function () {
    pm.response.to.have.status(200);
});
```

---

## 💡 Key Features Demonstrated

* API testing using Postman
* JWT Authentication handling
* Environment variable usage
* Automated test scripts
* Organized request structure

---

## 📦 Exported Files

The following files are included:

* `postman_collection.json` → Contains all API requests
* `local_environment.json` → Contains environment variables
* `POSTMAN_GUIDE.md` → Documentation

### 🔎 Why export?

Exporting ensures the collection can be shared, reused, and evaluated easily.

---

## 🚀 Conclusion

This Postman collection provides a complete workflow for testing the Creator’s Platform API, including authentication and CRUD operations. It ensures reliability through structured requests and automated test validation.

---
this is my project
