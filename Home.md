# AI Chat Widget Backend API Wiki

Welcome to the AI Chat Widget Backend API documentation! This wiki provides detailed information about the backend architecture, setup, and usage.

## Table of Contents
- [Architecture Overview](#architecture-overview)
- [Database Schema](#database-schema)
- [Authentication Flow](#authentication-flow)
- [API Reference](#api-reference)
- [Environment Setup](#environment-setup)
- [Troubleshooting](#troubleshooting)

## Architecture Overview

The backend is built using Flask and implements a secure API with JWT authentication. Key components include:

### Core Components
- **Flask Server**: Handles HTTP requests and routing
- **JWT Authentication**: Manages user sessions and security
- **PostgreSQL Database**: Stores user and API key data
- **Redis Cache**: Optional caching layer for performance
- **HuggingFace Integration**: AI model integration
- **Local Ollama**: Optional local model support

### System Flow
```mermaid
graph LR
    A[Client] --> B[Flask API]
    B --> C[JWT Auth]
    B --> D[Database]
    B --> E[HuggingFace API]
    B -.-> F[Local Ollama]
    D --> G[User Data]
    D --> H[API Keys]
```

## Database Schema

The database uses PostgreSQL with the following schema:

### Users Table
```sql
CREATE TABLE users (
    id uuid PRIMARY KEY,
    username TEXT UNIQUE,
    password_hash TEXT,
    customer_id TEXT,
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ
)
```

### API Keys Table
```sql
CREATE TABLE api_keys (
    id uuid PRIMARY KEY,
    customer_id TEXT,
    api_key TEXT UNIQUE,
    created_at TIMESTAMPTZ,
    is_active BOOLEAN
)
```

## Authentication Flow

1. **Initial Authentication**
   - Client sends credentials
   - Server validates and returns JWT token
   - Token includes user and customer information

2. **Token Validation**
   ```python
   @app.route('/api/validate-token', methods=['GET'])
   @jwt_required()
   def validate_token():
       # Validates token and returns user info
       # Also returns active API key
   ```

3. **API Key Management**
   - Each customer has unique API keys
   - Keys can be activated/deactivated
   - System automatically uses most recent active key

## API Reference

### Token Validation Endpoint

**Request:**
```http
GET /api/validate-token
Headers:
  Authorization: Bearer <token>
  Content-Type: application/json
  X-API-Key: <api_key>
```

**Response:**
```json
{
  "valid": true,
  "user_id": "uuid",
  "username": "string",
  "customer_id": "string",
  "api_key": "string"
}
```

**Error Response:**
```json
{
  "error": "Error message"
}
```

## Environment Setup

### Required Environment Variables
```env
JWT_SECRET_KEY=<secret>
MODE=remote
PORT=5000
HF_API_TOKEN=<token>

# Database
DB_NAME=aica
DB_USER=aica_user
DB_PASSWORD=<password>
DB_HOST=<host>
DB_SCHEMA=aica_schema,public
```

### Installation Steps
1. Clone repository
2. Set up virtual environment
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure environment variables
5. Initialize database
6. Start server:
   ```bash
   python app.py
   ```

## Troubleshooting

### Common Issues

1. **Token Validation Fails**
   - Check JWT secret key
   - Verify token expiration
   - Ensure API key is active

2. **Database Connection Issues**
   - Verify database credentials
   - Check network connectivity
   - Confirm schema permissions

3. **API Key Problems**
   - Ensure customer has active key
   - Check key format
   - Verify key permissions

### Logging

The system uses Python's logging module:
```python
logger.info("Processing token validation request")
logger.warning("Token validation failed: Invalid token")
logger.error("Token validation error: {str(e)}")
```

### Performance Monitoring

Key metrics to monitor:
- Token validation response time
- Database connection pool status
- API key rotation events
- Error rates and types

---

## Additional Resources

- [Live Demo](https://jaicalink.netlify.app/demo.html)
- [API Documentation](./API-Docs.md)
- [Security Guidelines](./Security.md)
- [Deployment Guide](./Deployment.md)

---

**Last Updated:** January 2025