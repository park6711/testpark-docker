# TestPark Docker Deployment

Full-stack application with Django backend, React frontend, and webhook automation.

## 🚀 Quick Start

```bash
# Pull and run all services
docker-compose -f docker-compose-testpark.yml up -d
```

## 📦 Docker Hub Images

- **Backend**: `7171man/testpark:latest`
- **Frontend**: `7171man/testpark-frontend:latest` 
- **Webhook**: `7171man/testpark-webhook:latest`

## 🔧 Services

### 1. Django Backend (Port 8000)
- REST API server
- SQLite database
- Health check endpoint

### 2. React Frontend (Port 3000)
- Modern UI interface
- Real-time updates
- API integration

### 3. Webhook Server (Port 8080)
- GitHub webhook handler
- Docker Hub webhook support
- Automated deployment

## 📝 Environment Variables

```yaml
# Backend
DJANGO_DEBUG: False
ALLOWED_HOSTS: "*"

# Frontend  
REACT_APP_API_URL: http://localhost:8000

# Webhook
NODE_ENV: production
WEBHOOK_PORT: 8080
```

## 🔗 Webhook Endpoints

- `/health` - Health check
- `/webhook/github` - GitHub webhook
- `/webhook/dockerhub` - Docker Hub webhook
- `/deploy` - Manual deployment

## 📁 Volume Mounts

- `testpark_data:/app/data` - Persistent data
- `/var/run/docker.sock` - Docker socket for webhook

## 🌐 Network

All services communicate through `testpark-network` bridge network.

## 📊 Health Checks

Each service includes health monitoring with 30s intervals.

## 🛠️ Development

```bash
# View logs
docker-compose logs -f

# Restart services
docker-compose restart

# Stop all services
docker-compose down
```

## 📄 License

MIT

---
Built with ❤️ by 7171man
