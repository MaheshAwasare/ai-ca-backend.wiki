# AI Chat Widget Deployment Guide

[![Deployment Status](https://img.shields.io/badge/Deployment-Active-brightgreen?style=for-the-badge)](https://jaicalink.netlify.app/demo.html)
[![Python](https://img.shields.io/badge/Python-3.9+-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.3.3-red?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com/)

## Table of Contents
- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
- [Database Configuration](#database-configuration)
- [Deployment Options](#deployment-options)
- [Monitoring](#monitoring)
- [Maintenance](#maintenance)

## Prerequisites

### System Requirements
- Python 3.9+
- PostgreSQL 13+
- Redis 5.0+
- Node.js 16+ (for frontend integration)

### Required Dependencies
```plaintext
flask==2.3.3
flask-cors==4.0.0
Flask-JWT-Extended==4.5.2
Flask-Limiter==3.5.0
python-dotenv==1.0.0
bcrypt==4.0.1
ollama==0.1.6
huggingface-hub==0.19.4
pytest==7.4.3
redis==5.0.1
psycopg2-binary==2.9.9
SQLAlchemy==2.0.23
cachetools==5.3.2
```

## Environment Setup

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/ai-chat-widget.git
cd ai-chat-widget
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\activate   # Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create `.env` file:
```env
JWT_SECRET_KEY=your-super-secret-key-change-this-in-production
MODE=remote
PORT=5000
HF_API_TOKEN=your-huggingface-token

# Database Configuration
DB_NAME=aica
DB_USER=aica_user
DB_PASSWORD=your-secure-password
DB_HOST=your-db-host
DB_SCHEMA=aica_schema,public
```

## Database Configuration

### 1. Create Database
```sql
CREATE DATABASE aica;
```

### 2. Create User
```sql
CREATE USER aica_user WITH PASSWORD 'your-secure-password';
```

### 3. Apply Schema
```bash
psql -U aica_user -d aica -f migrations/20250131034606_noisy_lantern.sql
psql -U aica_user -d aica -f migrations/20250131035307_scarlet_cottage.sql
psql -U aica_user -d aica -f migrations/20250131035502_odd_summit.sql
```

### 4. Verify Setup
```sql
\dt aica_schema.*
```

## Deployment Options

### 1. Docker Deployment

#### Dockerfile
```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["gunicorn", "app:app", "--bind", "0.0.0.0:5000", "--workers", "4"]
```

#### Docker Compose
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "5000:5000"
    env_file:
      - .env
    depends_on:
      - db
      - redis

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: aica
      POSTGRES_USER: aica_user
      POSTGRES_PASSWORD: your-secure-password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:6
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### 2. Cloud Platform Deployment

#### Heroku
```bash
# Install Heroku CLI
heroku create ai-chat-widget
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create heroku-redis:hobby-dev
git push heroku main
```

#### AWS Elastic Beanstalk
```bash
# Install EB CLI
eb init -p python-3.9 ai-chat-widget
eb create ai-chat-widget-env
eb deploy
```

## Monitoring

### 1. Health Check Endpoint
```python
@app.route('/health')
def health_check():
    return jsonify({
        'status': 'healthy',
        'timestamp': datetime.utcnow().isoformat()
    })
```

### 2. Logging Configuration
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

### 3. Metrics Collection
- Request latency
- Error rates
- API key usage
- Database connection pool status
- Redis cache hit/miss ratio

## Maintenance

### Daily Tasks
- Monitor error logs
- Check system health
- Review API usage
- Verify database backups

### Weekly Tasks
- Review security alerts
- Update dependencies
- Analyze performance metrics
- Backup configuration

### Monthly Tasks
- Rotate credentials
- Update SSL certificates
- Review access logs
- Performance optimization

## Scaling Considerations

### 1. Application Scaling
- Use gunicorn workers
- Implement caching
- Optimize database queries
- Use connection pooling

### 2. Database Scaling
- Read replicas
- Connection pooling
- Query optimization
- Regular maintenance

### 3. Cache Scaling
- Redis cluster
- Cache invalidation
- Memory optimization
- Monitoring

## Backup and Recovery

### 1. Database Backups
```bash
# Daily backup
pg_dump -U aica_user aica > backup_$(date +%Y%m%d).sql

# Restore
psql -U aica_user aica < backup_20250131.sql
```

### 2. Configuration Backups
- Environment variables
- Nginx configuration
- SSL certificates
- Application settings

## SSL Configuration

### 1. Generate Certificate
```bash
certbot certonly --nginx -d api.jaicalink.com
```

### 2. Nginx Configuration
```nginx
server {
    listen 443 ssl;
    server_name api.jaicalink.com;

    ssl_certificate /etc/letsencrypt/live/api.jaicalink.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.jaicalink.com/privkey.pem;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## Troubleshooting

### Common Issues

1. **Database Connection**
```bash
# Check connection
psql -U aica_user -d aica -h localhost
```

2. **Redis Connection**
```bash
redis-cli ping
```

3. **Application Logs**
```bash
tail -f /var/log/ai-chat-widget/app.log
```

## Support

### Contact Information
- Technical Support: support@jaicalink.com
- Emergency: +1-XXX-XXX-XXXX
- Documentation: https://docs.jaicalink.com
- Status Page: https://status.jaicalink.com

---

**Last Updated:** January 2025

*Note: Keep this document updated with any changes to deployment procedures or requirements.*