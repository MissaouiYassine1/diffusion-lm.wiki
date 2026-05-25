# API Reference

Complete documentation for the Diffusion Language Model REST API.

---

## Base URL

```
http://localhost:8000
```

---

## Authentication

This API does not require authentication for local development. For production, add authentication as needed.

---

## Endpoints

### GET `/health`

Check if the API is running and the model is loaded.

**Response**

```json
{
  "status": "healthy",
  "uptime_seconds": 125.3,
  "model_loaded": true,
  "timestamp": "2026-05-25 10:30:00"
}
```

**Status Codes**

| Code | Description |
|---|---|
| `200 OK` | API is healthy |
| `503 Service Unavailable` | Model not loaded |

---

### POST `/generate`

Generate text from a prompt using the diffusion model.

**Request Body**

```json
{
  "prompt": "the cat",
  "steps": 30,
  "temperature": 0.8,
  "max_length": 100,
  "verbose": false
}
```

**Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `prompt` | string | required | Input text (1–200 chars) |
| `steps` | integer | `30` | Diffusion steps (10–200) |
| `temperature` | float | `0.8` | Creativity (0.1–2.0) |
| `max_length` | integer | `100` | Max tokens (10–500) |
| `verbose` | boolean | `false` | Return intermediate steps |

**Response** (`verbose=false`)

```json
{
  "generated_text": "the cat eats a mouse",
  "inference_time_ms": 245.3,
  "steps_used": 30,
  "length": 5
}
```

**Response** (`verbose=true`)

```json
{
  "generated_text": "the cat eats a mouse",
  "inference_time_ms": 245.3,
  "steps_used": 30,
  "length": 5,
  "diffusion_steps": [
    {
      "step": 0,
      "noise_ratio": 0.95,
      "num_masked": 28,
      "partial_text": "[MASK] [MASK] [MASK] ..."
    }
  ]
}
```

**Status Codes**

| Code | Description |
|---|---|
| `200 OK` | Generation successful |
| `422 Unprocessable Entity` | Invalid parameters |
| `429 Too Many Requests` | Rate limit exceeded |
| `503 Service Unavailable` | Model not loaded |

---

### POST `/batch_generate`

Generate text for multiple prompts in one request.

**Request Body**

```json
{
  "prompts": ["the cat", "the dog", "the bird"],
  "steps": 30,
  "temperature": 0.8,
  "max_length": 100
}
```

**Parameters**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `prompts` | array | required | List of prompts (1–10 items) |
| `steps` | integer | `30` | Diffusion steps (10–200) |
| `temperature` | float | `0.8` | Creativity (0.1–2.0) |
| `max_length` | integer | `100` | Max tokens (10–500) |

**Response**

```json
{
  "results": [
    {
      "prompt": "the cat",
      "generated_text": "the cat eats a mouse",
      "inference_time_ms": 245.3
    },
    {
      "prompt": "the dog",
      "generated_text": "the dog barks loudly",
      "inference_time_ms": 198.7
    }
  ],
  "total_time_ms": 444.0,
  "num_requests": 2
}
```

---

### GET `/docs`

Interactive Swagger UI documentation.

**Response:** HTML page with interactive API explorer.

---

### GET `/openapi.json`

OpenAPI specification in JSON format.

**Response:** Complete OpenAPI 3.0 schema.

---

## Rate Limiting

| Limit | Value |
|---|---|
| Requests per minute | `10` |
| Burst limit | `20` |
| Response header | `X-RateLimit-Remaining` |

> When the rate limit is exceeded, the API returns HTTP `429`.

---

## Error Responses

### 422 Validation Error

```json
{
  "detail": [
    {
      "loc": ["body", "steps"],
      "msg": "ensure this value is greater than or equal to 10",
      "type": "value_error.number.not_ge"
    }
  ]
}
```

### 429 Rate Limit Error

```json
{
  "detail": "Rate limit exceeded: 10 per minute"
}
```

### 503 Model Not Loaded

```json
{
  "detail": "Model not loaded yet"
}
```

---

## Example Usage

### cURL

**Health Check**

```bash
curl http://localhost:8000/health
```

**Generate Text**

```bash
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "the cat", "steps": 30, "temperature": 0.8}'
```

**Batch Generate**

```bash
curl -X POST http://localhost:8000/batch_generate \
  -H "Content-Type: application/json" \
  -d '{"prompts": ["the cat", "the dog"], "steps": 20}'
```

---

### Python

```python
import requests

response = requests.post(
    "http://localhost:8000/generate",
    json={
        "prompt": "the cat",
        "steps": 30,
        "temperature": 0.8
    }
)

result = response.json()
print(result["generated_text"])
```

---

### JavaScript

```javascript
const response = await fetch('http://localhost:8000/generate', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    prompt: 'the cat',
    steps: 30,
    temperature: 0.8
  })
});

const data = await response.json();
console.log(data.generated_text);
```
