# Deployment Guide

This guide covers deploying the Diffusion Language Model application in various environments.

---

## 🐳 Docker Deployment *(Recommended)*

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+

### Quick Start

```bash
# Clone the repository
git clone https://github.com/MissaouiYassine1/diffusion-lm.git
cd diffusion-lm-scrum

# Start all services
docker-compose up -d

# Check services are running
docker-compose ps

# View logs
docker-compose logs -f
```

### Services

| Service | Port | URL |
|---|---|---|
| API | `8000` | http://localhost:8000 |
| Streamlit | `8501` | http://localhost:8501 |
| Nginx *(optional)* | `80` | http://localhost |
| Redis *(optional)* | `6379` | internal |

### Stop Services

```bash
docker-compose down
```

### Rebuild After Changes

```bash
docker-compose up -d --build
```

### View Resource Usage

```bash
docker stats
```

---

## 🖥️ Local Deployment (Manual)

### Prerequisites

- Python 3.10+
- pip

### Step 1 — Clone and Setup

```bash
git clone https://github.com/MissaouiYassine1/diffusion-lm.git
cd diffusion-lm-scrum
python -m venv venv
source venv/bin/activate   # Linux / Mac
# venv\Scripts\activate    # Windows
pip install -r requirements.txt
```

### Step 2 — Configure Environment

```bash
cp .env.example .env
# Edit .env with your settings
```

### Step 3 — Start Backend *(Terminal 1)*

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

### Step 4 — Start Frontend *(Terminal 2)*

```bash
streamlit run frontend/app.py --server.port 8501 --server.address 0.0.0.0
```

### Step 5 — Access Application

| Service | URL |
|---|---|
| Frontend | http://localhost:8501 |
| API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |

---

## ☁️ Cloud Deployment

### Deploy to AWS EC2

```bash
# SSH into EC2 instance
ssh -i key.pem ec2-user@instance-ip

# Install Docker
sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo usermod -a -G docker ec2-user

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Clone and run
git clone https://github.com/MissaouiYassine1/diffusion-lm.git
cd diffusion-lm-scrum
docker-compose up -d
```

### Deploy to Google Cloud Run

```bash
# Build and push image
gcloud builds submit --tag gcr.io/project-id/diffusion-lm-api

# Deploy
gcloud run deploy diffusion-lm-api \
  --image gcr.io/project-id/diffusion-lm-api \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --memory 1Gi
```

### Deploy to Heroku

```bash
# Create heroku.yml
echo 'build:
  docker:
    api: docker/Dockerfile.api
run:
  api: uvicorn backend.main:app --host 0.0.0.0 --port $PORT' > heroku.yml

# Deploy
heroku create diffusion-lm-api
heroku stack:set container
git push heroku main
```

---

## 🔧 Environment Configuration

### Production Environment Variables

```bash
# .env.production
API_HOST=0.0.0.0
API_PORT=8000
API_WORKERS=4
API_RELOAD=false

MODEL_PATH=/app/models/diffusion_lm_toy.pt

DEFAULT_STEPS=50
DEFAULT_TEMPERATURE=0.8
MAX_LENGTH=200

RATE_LIMIT_PER_MINUTE=100
RATE_LIMIT_BURST=200

LOG_LEVEL=WARNING
```

### Security Considerations for Production

- **Authentication** — Use API keys or JWT tokens
- **HTTPS** — Use Let's Encrypt or a cloud load balancer
- **CORS** — Specify exact origins, not `"*"`
- **Rate Limiting** — Adjust based on expected traffic
- **Resource Limits** — Set memory/CPU limits in Docker
- **Monitoring** — Add Prometheus/Grafana
- **Logging** — Centralized logging with ELK stack

---

## 📊 Monitoring

### Health Check Endpoint

```bash
curl http://localhost:8000/health
```

### Metrics with Prometheus

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'diffusion-lm'
    static_configs:
      - targets: ['localhost:8000']
```

### Access Metrics

```bash
curl http://localhost:8000/metrics
```

### Logging

Logs are output to stdout/stderr. For production, configure in `config.py`:

```python
LOG_FILE  = "/var/log/diffusion-lm/app.log"
LOG_LEVEL = "INFO"
```

---

## 🧪 Deployment Testing

### Run Deployment Test Script

```bash
./scripts/test_deployment.sh
```

### Manual Verification

```bash
# 1. Check API health
curl http://localhost:8000/health

# 2. Test generation
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "test"}'

# 3. Check frontend
curl http://localhost:8501

# 4. Check Docker containers
docker ps

# 5. Check logs
docker-compose logs --tail=50
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker images
        run: docker-compose build
      - name: Run tests
        run: docker-compose run api pytest
      - name: Deploy to server
        run: |
          ssh user@server 'cd /app && docker-compose pull && docker-compose up -d'
```

---

## 📋 Deployment Checklist

- [ ] Code pushed to `main` branch
- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Docker images built successfully
- [ ] Containers starting without errors
- [ ] Health check passes
- [ ] Generation endpoint returns valid results
- [ ] Frontend accessible
- [ ] Logs show no errors
- [ ] Monitoring configured

---

## 🐛 Troubleshooting

### Container Exits Immediately

```bash
# Check logs
docker-compose logs api

# Common issue: model file not found
# Solution: Ensure models/ directory contains diffusion_lm_toy.pt
```

### Port Already in Use

```bash
# Find process using port
lsof -i :8000

# Kill process or change port in .env
```

### API Returns 503

```bash
# Check if model loaded
curl http://localhost:8000/health

# Check logs for model loading errors
docker-compose logs api | grep -i error
```

### Frontend Cannot Reach API

```bash
# Check CORS configuration
# Check API_URL in .streamlit/secrets.toml

# Docker:  API_URL = "http://api:8000"
# Local:   API_URL = "http://localhost:8000"
```
