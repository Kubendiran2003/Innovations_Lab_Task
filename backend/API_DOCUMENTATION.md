# User Management API Documentation

URL for published documentation: https://documenter.getpostman.com/view/44150102/2sB3BLkTSx

Base URL: `http://localhost:5000`

## Authentication

All protected routes require a Bearer token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

---

## Users & Authentication

### Register User

```http
POST /api/user/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "123456",
  "phone": "9876543210",
  "address": "123 Main St, NY",
  "avatar": "https://example.com/avatar.jpg"
}
```

### Login User

```http
POST /api/user/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "123456"
}
```

### Get All Users (Admin Only)

```http
GET /api/user
Authorization: Bearer <token>
```

### Get User by ID

```http
GET /api/user/:id
Authorization: Bearer <token>
```

### Update User

```http
PUT /api/user/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "John Doe Updated",
  "email": "johnupdated@example.com",
  "phone": "1231231234",
  "address": "456 New St, LA",
  "avatar": "https://example.com/new-avatar.jpg",
  "password": "newpassword123"
}
```

### Delete User

```http
DELETE /api/user/:id
Authorization: Bearer <token>
```

---

## Response Formats

### Success Response

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {}
}
```

### Error Response

```json
{
  "success": false,
  "message": "Error message"
}
```
