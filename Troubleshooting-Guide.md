# Troubleshooting Guide

Common issues and their solutions for the Diffusion Language Model project.

---

## 🚨 API Issues

### Issue: API won't start — "Address already in use"

**Error:**
```
ERROR: [Errno 48] Address already in use
```

**Solution:**
```bash
# Find process using port 8000
lsof -i :8000

# Kill the process
kill -9 <PID>

# Or change port in .env
API_PORT=8001
```

---

### Issue: Model fails to load — "File not found"

**Error:**
```
FileNotFoundError: models/diffusion_lm_toy.pt
```

**Solution:**
```bash
# Train the model first
python scripts/train.py

# Or check if models directory exists
ls -la models/

# Create directory if missing
mkdir -p models
```

---

### Issue: Rate limit exceeded

**Error:**
```
Rate limit exceeded: 10 per minute
```

**Solution:**
```bash
# Wait 1 minute and retry

# Or increase rate limit in .env
RATE_LIMIT_PER_MINUTE=50
```

---

### Issue: CORS error from frontend

**Error:**
```
Access to fetch at 'http://localhost:8000/generate' from origin
'http://localhost:8501' has been blocked by CORS policy
```

**Solution:**
```bash
# Check CORS configuration in backend/main.py
# Ensure localhost:8501 is in allow_origins list

# Restart API after changes
uvicorn backend.main:app --reload
```

---

## 🎨 Frontend Issues

### Issue: Streamlit won't start — "Port already in use"

**Error:**
```
Port 8501 is already in use
```

**Solution:**
```bash
# Use different port
streamlit run frontend/app.py --server.port 8502

# Or kill existing Streamlit process
lsof -i :8501
kill -9 <PID>
```

---

### Issue: API connection failed

**Error:**
```
❌ API indisponible
Connection refused
```

**Solution:**
```bash
# Ensure API is running
curl http://localhost:8000/health

# Check API_URL in .streamlit/secrets.toml
cat .streamlit/secrets.toml
# Should be: API_URL = "http://localhost:8000"

# Restart API
uvicorn backend.main:app --reload --port 8000
```

---

### Issue: History not saving

**Symptoms:** History clears after page refresh.

**Solution:**
```bash
# Session state persists automatically within a session
# History is stored in session — not persistent across browser sessions

# To save permanently, uncomment file saving in state_manager.py
```

---

### Issue: Visualizations not showing

**Symptoms:** Plotly charts are blank.

**Solution:**
```bash
# Reinstall Plotly
pip install --upgrade plotly

# Check browser console for JavaScript errors
# Try a different browser (Chrome recommended)

# Clear browser cache
```

---

## 🧠 Model Issues

### Issue: Model generates garbage text

**Symptoms:** Output is random characters or repetitive.

**Solutions:**
```bash
# 1. Retrain the model
python scripts/train.py --epochs 200

# 2. Lower temperature
#    In UI, set temperature to 0.5

# 3. Check training data
#    Ensure training texts are diverse

# 4. Increase model size
#    Edit d_model and n_layers in config
```

---

### Issue: Training loss not decreasing

**Symptoms:** Loss stays high (>1.0) after many epochs.

**Solutions:**
```bash
# 1. Check learning rate — default 0.001, try 0.0005

# 2. Increase model capacity
#    More layers or larger d_model

# 3. Check data preprocessing
#    Ensure tokenizer fits on all texts

# 4. Check loss calculation
#    Only masked tokens should contribute
```

---

### Issue: Generation is very slow

**Symptoms:** Takes >5 seconds for 50 steps.

**Solutions:**
```bash
# 1. Reduce number of steps (e.g. steps=20)

# 2. Use GPU if available
#    Install CUDA version of PyTorch
#    Model automatically uses GPU if detected

# 3. Reduce model size
#    Edit d_model and n_layers in config

# 4. Use batch generation for multiple prompts
```

---

## 🐳 Docker Issues

### Issue: Docker container exits immediately

**Error:**
```
exited with code 1
```

**Solution:**
```bash
# View logs
docker-compose logs api

# Common causes:
# - Missing model file
# - Environment variables not set
# - Port conflict

# Rebuild with no cache
docker-compose build --no-cache
```

---

### Issue: Permission denied on volumes

**Error:**
```
PermissionError: [Errno 13] Permission denied
```

**Solution:**
```bash
# Fix permissions
sudo chown -R $USER:$USER ./models
sudo chown -R $USER:$USER ./logs

# Or use named volumes instead of bind mounts
```

---

### Issue: Docker Compose version error

**Error:**
```
version '3.8' is invalid
```

**Solution:**
```bash
# Update Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Or downgrade version in docker-compose.yml to '3.7'
```

---

## 🔧 Git Issues

### Issue: Merge conflict

**Error:**
```
Automatic merge failed; fix conflicts
```

**Solution:**
```bash
# 1. See conflicting files
git status

# 2. Open files and resolve conflicts
#    Look for <<<<<<<, =======, >>>>>>> markers

# 3. After resolving
git add <file>
git commit -m "merge: resolve conflicts"
```

---

### Issue: Can't push to remote

**Error:**
```
! [rejected] main -> main (fetch first)
```

**Solution:**
```bash
# Pull latest changes first
git pull origin main

# Resolve any conflicts, then push
git push origin main
```

---

### Issue: Changes committed on wrong branch

**Solution:**
```bash
# Create new branch with current changes
git checkout -b feature/correct-branch

# Reset original branch
git checkout main
git reset --hard origin/main
```

---

## 📦 Installation Issues

### Issue: PyTorch installation fails

**Solution:**
```bash
# Install CPU version (lighter)
pip install torch --index-url https://download.pytorch.org/whl/cpu

# Or visit https://pytorch.org for platform-specific instructions
```

---

### Issue: Streamlit import error

**Error:**
```
ModuleNotFoundError: No module named 'streamlit'
```

**Solution:**
```bash
# Activate virtual environment first
source venv/bin/activate   # Linux / Mac
# venv\Scripts\activate    # Windows

# Then install
pip install -r requirements.txt
```

---

### Issue: FastAPI import error

**Error:**
```
ModuleNotFoundError: No module named 'fastapi'
```

**Solution:**
```bash
# Install missing packages
pip install fastapi uvicorn pydantic python-multipart

# Verify installation
pip list | grep fastapi
```

---

## 🆘 Getting Help

If none of these solutions work:

1. **Check GitHub Issues** — Search for similar problems
2. **Create a New Issue** — Include the error message and steps to reproduce
3. **Check Logs** — `docker-compose logs > debug.log`
4. **Reproduce Minimal Case** — Isolate the problem
5. **Contact the Maintainer** — via GitHub

### Debug Information to Include

```bash
# Collect system info
python --version
pip list | grep -E "torch|fastapi|streamlit"
docker --version
docker-compose --version

# Collect logs
docker-compose logs --tail=100 > debug.log
```
