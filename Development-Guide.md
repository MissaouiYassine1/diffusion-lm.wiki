# Development Guide

This guide covers setting up the development environment, coding standards, and the Git workflow.

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10 or higher
- Git
- Docker *(optional, for containerized deployment)*

### Clone the Repository

```bash
git clone https://github.com/your-username/diffusion-lm-scrum.git
cd diffusion-lm-scrum
```

### Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
# venv\Scripts\activate    # Windows
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment

```bash
cp .env.example .env
# Edit .env with your settings
```

### Run the API

```bash
uvicorn backend.main:app --reload --port 8000
```

### Run the Frontend *(new terminal)*

```bash
streamlit run frontend/app.py
```

### Access the Application

| Service | URL |
|---|---|
| Frontend | http://localhost:8501 |
| API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |

---

## 🐳 Running with Docker

```bash
# Build and start all services
docker-compose up --build

# Stop all services
docker-compose down

# View logs
docker-compose logs -f
```

---

## 📝 Coding Standards

### Python Style Guide

- Follow **PEP 8**
- Use **4 spaces** for indentation
- Maximum line length: **88 characters** (Black default)
- Use **type hints** for function arguments and return values

### Commit Message Convention

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:** `feat` · `fix` · `docs` · `style` · `refactor` · `test` · `chore`

**Examples:**

```bash
git commit -m "feat(model): add bidirectional attention"
git commit -m "fix(api): correct CORS middleware order"
git commit -m "docs(readme): update installation guide"
git commit -m "refactor(tokenizer): simplify encode method"
```

### Branch Naming Convention

| Branch Type | Format | Example |
|---|---|---|
| Feature | `feature/issue-number-description` | `feature/3-transformer` |
| Bugfix | `bugfix/issue-number-description` | `bugfix/12-cors` |
| Hotfix | `hotfix/description` | `hotfix/api-timeout` |
| Docs | `docs/description` | `docs/readme-update` |

---

## 🔄 Git Workflow (GitHub Flow)

We follow the **GitHub Flow** for collaboration.

### 1. Create a Branch

```bash
git checkout main
git pull origin main
git checkout -b feature/issue-number-description
```

### 2. Make Changes

```bash
# Write code
git add .
git commit -m "feat(scope): description"
```

### 3. Push and Create Pull Request

```bash
git push origin feature/issue-number-description
```

Then create a **Pull Request** on GitHub.

### 4. Review and Merge

- Code review *(even solo, self-review)*
- Run tests locally
- Merge via squash or merge commit
- Delete the branch

---

## 🧪 Testing

### Run Unit Tests

```bash
pytest tests/
```

### Run Specific Test

```bash
pytest tests/test_tokenizer.py
```

### Test API with curl

```bash
# Health check
curl http://localhost:8000/health

# Generate
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "test"}'
```

### Test Deployment

```bash
./scripts/test_deployment.sh
```

---

## 📁 Adding New Features

### Adding a New API Endpoint

1. Create branch: `feature/XX-endpoint-name`
2. Add route in `backend/api/routes/`
3. Create Pydantic models if needed
4. Register route in `backend/main.py`
5. Update documentation
6. Write tests
7. Create pull request

### Adding a New Frontend Page

1. Create branch: `feature/XX-page-name`
2. Add file in `frontend/pages/`
3. Add navigation in sidebar
4. Create components if reusable
5. Test interaction
6. Create pull request

### Modifying the Model

1. Create branch: `feature/XX-model-change`
2. Modify `backend/core/diffusion_model.py`
3. Retrain if necessary
4. Update tests
5. Validate generation quality
6. Create pull request

---

## 🐛 Debugging Tips

### API Not Starting

```bash
# Check if port is in use
lsof -i :8000                      # Linux / Mac
netstat -ano | findstr :8000       # Windows

# Kill process
kill -9 <PID>
```

### Model Not Loading

```bash
# Check model file exists
ls -la models/

# Check Python path
echo $PYTHONPATH

# Run debug
python -c "from backend.core.diffusion_model import DiffusionLM; print('OK')"
```

### Frontend Connection Issues

```bash
# Check API is running
curl http://localhost:8000/health

# Check CORS in browser console
# Look for CORS errors
```

---

## 📚 Useful Commands

```bash
# Format code
black backend/ frontend/

# Check types
mypy backend/

# Run linter
pylint backend/

# View git log
git log --oneline --graph

# List branches
git branch -a

# Delete local branch
git branch -d feature/XX

# Stash changes
git stash
git stash pop
```
