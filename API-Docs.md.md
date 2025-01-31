# AI Chat Widget API Documentation

## Overview

This document provides detailed information about the AI Chat Widget API endpoints, authentication, and usage.

[![API Status](https://img.shields.io/badge/API-Live-brightgreen?style=for-the-badge)](https://jaicalink.netlify.app/demo.html)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)](https://jaicalink.netlify.app/demo.html)

## Base URL

```
https://api.jaicalink.com/v1
```

## Authentication

The API uses JWT (JSON Web Token) authentication along with API keys for secure access.

### Headers Required

```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
X-API-Key: <api_key>
```

## Rate Limiting

- 100 requests per minute per API key
- 1000 requests per hour per API key
- Rate limit headers included in response

## Endpoints

### 1. Token Validation

Validates the JWT token and returns user information along with the active API key.

```http
GET /api/validate-token
```

#### Headers
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
X-API-Key: <api_key>
```

#### Success Response
```json
{
  "valid": true,
  "user_id": "uuid-string",
  "username": "user.name",
  "customer_id": "customer-id",
  "api_key": "active-api-key"
}
```

#### Error Response
```json
{
  "error": "Invalid token"
}
```

**Status Codes:**
- `200`: Success
- `401`: Unauthorized
- `500`: Server Error

### 2. Page Context

Sends the current page context to the AI system.

```http
POST /api/page-context
```

#### Headers
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
X-API-Key: <api_key>
```

#### Request Body
```json
{
  "customerId": "customer-id",
  "apiKey": "api-key",
  "pageUrl": "https://example.com/page",
  "pageContent": {
    "url": "string",
    "title": "string",
    "metaTags": [
      {
        "name": "string",
        "content": "string"
      }
    ],
    "headings": [
      {
        "level": "string",
        "text": "string"
      }
    ],
    "links": [
      {
        "text": "string",
        "href": "string"
      }
    ],
    "mainContent": ["string"],
    "fullText": "string"
  }
}
```

#### Success Response
```json
{
  "success": true,
  "message": "Page context received"
}
```

#### Error Response
```json
{
  "error": "Failed to process page context"
}
```

**Status Codes:**
- `200`: Success
- `400`: Bad Request
- `401`: Unauthorized
- `500`: Server Error

### 3. Send Message

Sends a user message to the AI system and receives a response.

```http
POST /api/send-message
```

#### Headers
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
X-API-Key: <api_key>
```

#### Request Body
```json
{
  "message": "string",
  "customerId": "customer-id",
  "apiKey": "api-key",
  "pageUrl": "https://example.com/page"
}
```

#### Success Response
```json
{
  "response": "AI generated response in markdown format"
}
```

#### Error Response
```json
{
  "error": "Failed to process message"
}
```

**Status Codes:**
- `200`: Success
- `400`: Bad Request
- `401`: Unauthorized
- `500`: Server Error

## Error Handling

All endpoints follow a consistent error response format:

```json
{
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": {
    "field": "Additional information"
  }
}
```

### Common Error Codes

- `INVALID_TOKEN`: JWT token is invalid or expired
- `INVALID_API_KEY`: API key is invalid or inactive
- `RATE_LIMIT_EXCEEDED`: Request limit exceeded
- `INVALID_REQUEST`: Malformed request or missing fields
- `SERVER_ERROR`: Internal server error

## Response Headers

All responses include the following headers:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1625097600
```

## Testing

### Curl Examples

1. Validate Token
```bash
curl -X GET "https://api.jaicalink.com/v1/api/validate-token" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "X-API-Key: YOUR_API_KEY"
```

2. Send Message
```bash
curl -X POST "https://api.jaicalink.com/v1/api/send-message" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{
    "message": "Hello AI!",
    "customerId": "customer-123",
    "apiKey": "api-key-123",
    "pageUrl": "https://example.com"
  }'
```

## Best Practices

1. **Token Management**
   - Store tokens securely
   - Refresh tokens before expiration
   - Clear tokens on logout

2. **Error Handling**
   - Implement proper error handling
   - Retry failed requests with exponential backoff
   - Log errors for debugging

3. **Rate Limiting**
   - Monitor rate limit headers
   - Implement request queuing
   - Handle rate limit errors gracefully

4. **Security**
   - Use HTTPS for all requests
   - Never expose API keys in client-side code
   - Validate all input data

## SDK Support

Official SDKs are available for:
- JavaScript/TypeScript
- Python
- Ruby
- PHP

## Support

For API support, please contact:
- Email: support@jaicalink.com
- Documentation: [https://docs.jaicalink.com](https://docs.jaicalink.com)
- Status Page: [https://status.jaicalink.com](https://status.jaicalink.com)

## Changelog

### v1.0.0 (2025-01-31)
- Initial API release
- JWT authentication
- Page context processing
- AI message handling

---

**Last Updated:** January 2025