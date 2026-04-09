# Bank Customer API Documentation

## Apply Loan

**POST** `/api/loans/apply`

### Headers

```http
Authorization: Bearer <eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ...>
```

### Request Body

```http
Fields : value

```
### Response (200 OK)

```http
{
  "message": "Loan application submitted successfully",
  "loan": {
    "loanId": "LOAN0009",
    "userId": "USR0001",
    "userObjectId": "699fed0474e0522950c7fde6",
    "agentId": null,
    "createdBy": "699fed0474e0522950c7fde6",
    "createdByRole": "user",
    "loanDetails": {
      "loanType": "Home Loan",
      "amount": 60000
    },
    ...: "..."
  }
}
```
### Error Response (500 Internal Server error)

```http
{
  "message": "Server error"
}
```

