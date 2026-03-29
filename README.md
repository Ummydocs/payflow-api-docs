# Payflow Payments API Documentation
A REST API for processing and managing online payments 
## Introduction
This API allows developers to create payments, check payment status, and process refunds.
## Base URL
https://api.payflow.com/v1
## Authentication
All endpoints require a Bearer token in the request header. Include your API key as shown below
### Authorization
Authorization: Bearer your_secret_key
## Headers
| Key          | Value             |
|--------------|-------------------|
|Content-Type  |application/json   |
|Authorization | Bearer {token}    |
## Endpoints
### Create Payments
Endpoint: /payments
Method: POST
Description: Creates a new payment transaction
#### Request Body
```json
{
    "amount": 5000,
    "currency": "NGN",
    "email": "customer@email.com"
}
```
#### Response (201 Created)
```json
{
    "id": "pay_001",
    "amount": 5000,
    "currency" : "NGN",
    "createdAt": "2026-03-29T 10:00:00Z"
}
```
### Get Payment Status
Endpoint:/payments/{id}
Method: GET
Description: Retrieves the status of a payment.
#### Example Request
GET /payments/pay_001
#### Response (200 OK)
```json
{
    "id": "pay_001",
    "amount": 5000,
    "currency": "NGN",
    "status": "successful"
}
```
### Refund Payment
Endpoint:/payments/{id}/refund
Method: POST
Description: Refunds a completed payment.
#### Response (200 OK)
```json
{
    "id": "pay_001",
    "status": "refunded"
}
```
## Error Responses
| Status Code | Meaning       |
|-------------|---------------|
|400          | Bad Request   |
|401          | Unauthorized   |
|404          | Not found     |
### 400 Bad Request
```json
{
    "error": "Invalid payment data"
}
```
### 401 Unauthorized
```json
{
    "error": "Invalid API key"
}
```
### 404 Not Found
```json
{
    "error": "Payment not found"
}

    
