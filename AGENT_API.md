# Bank Agent API Documentation

## Agent Dashboard

**GET** `/api/agent/dashboard`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No body Needed
```
### Response (200 OK)

```http
{
  "totalUsers": 2,
  "totalLoans": 3,
  "draftLoans": 1,
  "pendingLoans": 0,
  "approvedLoans": 1,
  "rejectedLoans": 1,
  "homeLoans": 2,
  "personalLoans": 0,
  "educationLoans": 0,
  "vehicleLoans": 0,
  "businessLoans": 0,
  "recentLoans": [
    {
      "_id": "69b5016743bfd732729e80b6",
      "loanId": "LOAN0006"
    },
    ...
  ]
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Create User

**POST** `/api/users/create-user`

### Headers

```http
Content-Type: application/json
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
{
 "name": "User.",
 "email": "user12@example.com",
 "phone": "9876543210",
 "panNumber": "ABCDE1234F",
 "aadharNumber": "123412341234",
 "address": "Guntur, Andhra Pradesh"
}
```
### Response (200 OK)

```http
{
  "message": "User created successfully",
  "user": {
    "id": "69bcefb6f30336efaee5a07e",
    "userId": "USR0005",
    "name": "User.",
    "email": "user12@example.com",
    "phone": "9876543210",
    "panNumber": "ABCDE1234F",
    "aadharNumber": "123412341234",
    "address": "Guntur, Andhra Pradesh",
    "role": "user"
  },
  "password": "4GUC6FMAFg3x"
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```
### Error Response (400)

```http
{
  "message": "Email already exists"
}
```

## Get Agent Users

**GET** `/api/agent/users`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "_id": "699fed0474e0522950c7fde6",
    "name": "User1",
    "email": "user1@bank.com",
    "role": "user",
    "createdBy": "699fd764dd531d0dcaf9ab66",
    "isDeleted": false,
    "isActive": true,
    "userId": "USR0001",
    "...": "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```
### Error Response (404)

```http
{
  "message": "Agent not found"
}
```

## Get Agent Users

**GET** `/api/agent/users`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "_id": "699fed0474e0522950c7fde6",
    "name": "User1",
    "email": "user1@bank.com",
    "role": "user",
    "createdBy": "699fd764dd531d0dcaf9ab66",
    "isDeleted": false,
    "isActive": true,
    "userId": "USR0001",
    "...": "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```
### Error Response (404)

```http
{
  "message": "User not found"
}
```

## Get Active Users

**GET** `/api/agent/users?status=active`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "_id": "699fed0474e0522950c7fde6",
    "name": "User1",
    "email": "user1@bank.com",
    "role": "user",
    "createdBy": "699fd764dd531d0dcaf9ab66",
    "isDeleted": false,
    "isActive": true,
    "userId": "USR0001",
    "...": "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```
### Error Response (404)

```http
{
  "message": "User not found"
}
```

## Get InActive Users

**GET** `/api/agent/users?status=inactive`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "_id": "69a034ad4c789227ce41330a",
    "name": "User2",
    "email": "user2@bank.com",
    "role": "user",
    "createdBy": "699fd764dd531d0dcaf9ab66",
    "isDeleted": true,
    "isActive": false,
    "userId": "USR0002",
    "...": "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```
### Error Response (404)

```http
{
  "message": "User not found"
}
```

## Get Agent Loans

**GET** `/api/agent/loans`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "createdBy": null,
    "_id": "699feebf74e0522950c7fdfb",
    "loanId": "LOAN0001",
    "userId": "USR0001",
    "userObjectId": {
      "_id": "699fed0474e0522950c7fde6",
      "name": "User1",
      "isDeleted": false,
      "userId": "USR0001"
    },
    "...": "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```
### Error Response (404)

```http
{
  "message": "Loans not found"
}
```

## Get Agent Draft Loans

**GET** `/api/agent/loans?status=draft`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  "message": "No loans found",
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Pending Loans

**GET** ` /api/agent/loans?status=pending`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  "message": "No loans found",
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Approved Loans

**GET** ` /api/agent/loans?status=approved`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "_id": "69a14b6042d252708a5b01d5",
    "loanId": "LOAN0003",
    "userObjectId": {
      "_id": "699fed0474e0522950c7fde6",
      "name": "User1...",
      "userId": "USR0001"
    },
    "agentId": {
      "_id": "699fd764dd531d0dcaf9ab66",
      "name": "Agent 1111"
    },
    "status": "approved",
    ...: "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Rejected Loans

**GET** `/api/agent/loans?status=rejected`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "createdBy": null,
    "_id": "699feebf74e0522950c7fdfb",
    "loanId": "LOAN0001",
    "userObjectId": {
      "_id": "699fed0474e0522950c7fde6",
      "name": "User1...",
      "userId": "USR0001"
    },
    "agentId": {
      "_id": "699fd764dd531d0dcaf9ab66",
      "name": "Agent 1111"
    },
    "status": "rejected",
    ...: "..."
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Home Loans

**GET** `/api/agent/loans?type=Home%20Loan`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  {
    "_id": "699feebf74e0522950c7fdfb",
    "loanId": "LOAN0001",
    "userObjectId": {
      "_id": "699fed0474e0522950c7fde6",
      "name": "User1...",
      "userId": "USR0001"
    },
    "agentId": {
      "_id": "699fd764dd531d0dcaf9ab66",
      "name": "Agent 1111"
    },
    "loanType": "Home Loan"
  },
  ...
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Personal Loans

**GET** `/api/agent/loans?type=Personal%20Loan`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  "message": "No loans found",
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Education Loans

**GET** `/api/agent/loans?type=Education%20Loan`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  "message": "No loans found",
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Business Loans

**GET** `/api/agent/loans?type=Business%20Loan`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  "message": "No loans found",
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get Agent Vehicle Loans

**GET** `/api/agent/loans?type=Vehicle%20Loan`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed
```
### Response (200 OK)

```http
[
  "message": "No loans found",
]
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Update Agent Profile

**PUT** `/api/agent/profile`

### Headers

```http
Content-Type: application/json
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
{
 "name": "Agent 1111",
 "phone": "8341791657"
}
```
### Response (200 OK)

```http
{
  "message": "Profile updated successfully"
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Reset User Password

**PUT** `/api/agent/users/:userId/reset-password`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No body needed

```
### Response (200 OK)

```http
{
  "message": "Password reset successfully",
  "newPassword": "DQDZ$KO_t^%1",
  "user": {
    "id": "699fed0474e0522950c7fde6",
    "userId": "USR0001",
    "name": "User1",
    "email": "user1@bank.com"
  }
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Get User Details

**GET** `/api/agent/users/:id/details`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No body needed

```
### Response (200 OK)

```http
{
  [
    "_id": "699fed0474e0522950c7fde6",
    "name": "User1",
    "email": "user1@bank.com",
    "role": "user",
    "createdBy": "699fd764dd531d0dcaf9ab66",
    "isDeleted": false,
    "isActive": true,
    "userId": "USR0001",
    "location": "",
    "pincode": "",
    "phone": "+918888888888",
    "aadharNumber": "777788889999",
    "address": "Brodipet 6/13, Guntur",
    "panNumber": "EJPA458H2",
    "firebaseUid": "SkdkJZgwBFS68ZO7ATzot1R2s382"
  ],
  ...
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Update User 

**PUT** `/api/agent/users/:id`

### Headers

```http
Content-Type: application/json
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
{
 "name": "User1...",
 "email": "user1@example.com",
 "phone": "8888888888",
 "panNumber": "ABCDE1234F",
 "aadharNumber": "123412341234",
 "address": "Vijayawada"
}

```
### Response (200 OK)

```http
{
  "message": "User updated successfully",
  "user": {
    "_id": "699fed0474e0522950c7fde6",
    "name": "User1...",
    "email": "user1@example.com",
    "password": "$2b$10$QARno.Mx....",
    "role": "user",
    "createdBy": "699fd764dd531d0dcaf9ab66",
    "isActive": true,
    "userId": "USR0001",
    "createdAt": "2026-02-26T06:49:40.811Z",
    "updatedAt": "2026-03-20T11:52:27.874Z",
    "location": "",
    "pincode": "",
    "phone": "8888888888",
    "aadharNumber": "123412341234",
    "address": "Vijayawada",
    "panNumber": "ABCDE1234F",
    "firebaseUid": "SkdkJZgwBFS68ZO7ATzot1R2s382"
  }
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Delete User 

**PUT** `/api/users/:id/delete`

### Headers

```http

Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed

```
### Response (200 OK)

```http
{
 "message": "User removed successfully"
}

```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

## Restore User 

**PUT** `/api/users/:id/restore`

### Headers

```http

Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
No Body Needed

```
### Response (200 OK)

```http
{
  "message": "User restored successfully"
}

```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

