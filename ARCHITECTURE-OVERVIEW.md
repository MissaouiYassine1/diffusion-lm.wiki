# Architecture Overview

This page describes the complete system architecture of the Diffusion Language Model project.

---

## 🏛️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER BROWSER                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│               STREAMLIT FRONTEND (Port 8501)                    │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │  Generation  │    │   Metrics    │    │   History    │      │
│  │    Page      │    │  Dashboard   │    │    Page      │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTP / REST API
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                FASTAPI BACKEND (Port 8000)                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   /health    │    │  /generate   │    │  /batch_gen  │      │
│  │   Endpoint   │    │   Endpoint   │    │   Endpoint   │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Pydantic   │    │ Rate Limiter │    │     CORS     │      │
│  │  Validation  │    │  (SlowAPI)   │    │  Middleware  │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│               DIFFUSION LM CORE (PyTorch)                       │
│  ┌──────────────┐    ┌───────────────┐    ┌──────────────┐     │
│  │  Tokenizer   │    │  Transformer  │    │  Diffusion   │     │
│  │ (Character)  │    │(Bidirectional)│    │   Process    │     │
│  └──────────────┘    └───────────────┘    └──────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
diffusion-lm-scrum/
│
├── backend/                        # FastAPI Backend
│   ├── main.py                     # Application entry point
│   ├── config.py                   # Configuration settings
│   ├── core/                       # Core model code
│   │   ├── diffusion_model.py      # Transformer + diffusion
│   │   └── tokenizer.py            # Character tokenizer
│   ├── api/                        # API routes
│   │   └── routes/
│   │       ├── health.py           # /health endpoint
│   │       └── generation.py       # /generate endpoints
│   ├── models/                     # Pydantic schemas
│   └── services/                   # Business logic
│
├── frontend/                       # Streamlit Frontend
│   ├── app.py                      # Main application
│   ├── pages/                      # Multi-page UI
│   │   ├── 2_Metrics.py            # Metrics dashboard
│   │   └── 3_History.py            # History page
│   ├── components/                 # Reusable components
│   ├── utils/                      # Helper functions
│   └── assets/                     # CSS, images, animations
│
├── models/                         # Trained model weights
│   └── diffusion_lm_toy.pt         # PyTorch model file
│
├── docker/                         # Docker configuration
│   ├── Dockerfile.api
│   ├── Dockerfile.streamlit
│   └── nginx.conf
│
├── scripts/                        # Utility scripts
│   ├── train.py                    # Training script
│   └── test_deployment.sh          # Deployment test
│
├── tests/                          # Unit tests
├── docker-compose.yml              # Multi-container orchestration
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

---

## 🔄 Data Flow

### Generation Flow

```
1. User enters prompt in Streamlit
2. Streamlit sends POST request to FastAPI /generate
3. FastAPI validates input with Pydantic
4. Rate limiter checks request quota
5. Generation service loads model
6. Model tokenizes prompt
7. Diffusion backward process runs (T steps)
8. Generated tokens are decoded to text
9. Response returns to Streamlit
10. Streamlit displays result and updates metrics
```

### Training Flow

```
1. Load text dataset
2. Initialize tokenizer and fit on texts
3. Create DiffusionLM model
4. For each epoch:
   a. Encode batch of texts
   b. Sample random noise level t
   c. Add noise to inputs (mask tokens)
   d. Model predicts masked tokens
   e. Calculate loss on masked positions only
   f. Backpropagate and update weights
5. Save model checkpoint
```

---

## 🛠 Technology Stack

| Layer | Technology | Version |
|---|---|---|
| **Frontend** | Streamlit | 1.28+ |
| **Backend** | FastAPI | 0.104+ |
| **Server** | Uvicorn | 0.24+ |
| **Model** | PyTorch | 2.0+ |
| **Validation** | Pydantic | 2.4+ |
| **Container** | Docker | 20.10+ |
| **Orchestration** | Docker Compose | 2.0+ |
| **Visualization** | Plotly | 5.17+ |
| **Data** | Pandas, NumPy | Latest |

---

## 🔐 Environment Variables

| Variable | Default | Description |
|---|---|---|
| `API_HOST` | `0.0.0.0` | API binding address |
| `API_PORT` | `8000` | API port |
| `MODEL_PATH` | `models/diffusion_lm_toy.pt` | Path to model weights |
| `DEFAULT_STEPS` | `30` | Default diffusion steps |
| `DEFAULT_TEMPERATURE` | `0.8` | Default temperature |
| `MAX_LENGTH` | `100` | Max generation length |
| `RATE_LIMIT_PER_MINUTE` | `10` | API rate limit |

---

## 📈 Performance Characteristics

| Metric | Value |
|---|---|
| Model Parameters | ~10M |
| Inference Time (30 steps) | ~200ms |
| Memory Usage | <500MB |
| Batch Size | 1–10 |
| Max Sequence Length | 512 |
| Vocabulary Size | ~100 |
