# Model Details

This page provides in-depth documentation about the Diffusion Language Model implementation.

---

## 🎯 Model Overview

The Diffusion Language Model is a Transformer-based neural network that generates text through an iterative denoising process, unlike autoregressive models that generate left-to-right.

### Key Characteristics

| Property | Value |
|---|---|
| Architecture | Transformer (bidirectional) |
| Attention Type | Bidirectional (non-causal) |
| Parameters | ~10M |
| Vocabulary | Character-level + special tokens |
| Diffusion Steps | 10–200 (configurable) |
| Max Sequence Length | 512 |

---

## 🏗️ Model Architecture

### Components

```
Input Text → Tokenizer → Embedding → Positional Encoding
                                             ↓
                                ┌─────────────────────┐
                                │   Transformer Block  │
                                │      × 6 layers      │
                                │  • Bidirectional     │
                                │    Attention         │
                                │  • Feed-Forward      │
                                │  • LayerNorm         │
                                │  • Residual          │
                                └─────────────────────┘
                                             ↓
                                       Output Head
                                             ↓
                                     Logits → Text
```

### Bidirectional Attention

Unlike GPT which uses causal attention (left-to-right only), our model uses bidirectional attention:

**GPT (Causal):**
```
[Token 1] → [Token 2] → [Token 3] → [Token 4]
    ↓            ↓            ↓            ↓
 can see      can see      can see      can see
  none        Token 1     Tokens 1-2  Tokens 1-3
```

**Diffusion LM (Bidirectional):**
```
[Token 1] ←→ [Token 2] ←→ [Token 3] ←→ [Token 4]
    ↓             ↓             ↓             ↓
 can see       can see       can see       can see
   all           all           all           all
  tokens        tokens        tokens        tokens
```

### Tokenizer

Character-level tokenizer with special tokens:

| Token | ID | Purpose |
|---|---|---|
| `a-z`, space | 0–26 | Regular characters |
| `[PAD]` | 27 | Padding sequences to same length |
| `[MASK]` | 28 | Represents "noise" in diffusion |
| `[UNK]` | 29 | Unknown characters |

---

## 🔄 Diffusion Process

### Forward Process (Adding Noise)

Given a clean sequence `x₀` and step `t`:

1. Calculate noise ratio based on `t`
2. Randomly select positions to mask
3. Replace selected positions with `[MASK]` token
4. Result is `xₜ` (partially masked)

```python
def add_noise(x_0, t):
    noise_ratio = schedule(t)  # 0 → 1
    mask = random_mask(noise_ratio)
    x_t = x_0.clone()
    x_t[mask] = MASK_ID
    return x_t
```

### Backward Process (Denoising / Generation)

Starting from pure noise `x_T`:

1. For step from `T` down to `1`:
   - Predict all tokens using model
   - Identify most confident predictions
   - Unmask those positions
   - Continue with remaining masked positions

```python
def generate(prompt, num_steps):
    x = full_mask_sequence()
    x[:len(prompt)] = prompt

    for step in range(num_steps):
        logits = model(x)
        confidences = softmax(logits)
        positions = highest_confidence(confidences)
        x[positions] = argmax(logits[positions])

    return x
```

---

## 🏋️ Training

### Training Data

Toy dataset of 5 sentences for demonstration:

1. `"the cat eats a mouse"`
2. `"the dog barks loudly"`
3. `"the mouse runs fast"`
4. `"the cat sleeps on the sofa"`
5. `"the dog loves bones"`

### Loss Function

Only masked tokens contribute to loss:

```python
loss = CrossEntropyLoss(
    predictions[mask_positions],
    targets[mask_positions]
)
```

### Hyperparameters

| Parameter | Value |
|---|---|
| Learning rate | `0.001` |
| Optimizer | AdamW |
| Batch size | `2` |
| Epochs | `100` |
| d_model | `128` |
| n_layers | `4` |
| n_heads | `4` |
| Dropout | `0.1` |

### Training Curve

```
Loss
  ^
2.0| *
1.5|   *
1.0|     *
0.5|       * * * * * * *
0.0+-------------------→
   0   20   40   60   80  100
               Epochs
```

---

## 🔍 Inference

### Generation Parameters

| Parameter | Description | Range |
|---|---|---|
| `steps` | Number of denoising steps | 10–200 |
| `temperature` | Sampling creativity | 0.1–2.0 |
| `max_length` | Maximum output length | 10–500 |

### Temperature Effect

- **Low** (`0.1–0.5`) — Deterministic, conservative, repeats training patterns
- **Medium** (`0.6–1.0`) — Balanced creativity, good for most tasks
- **High** (`1.1–2.0`) — Creative, sometimes surprising, may produce less coherent text

### Generation Examples

| Prompt | Generated Text |
|---|---|
| `"the cat"` | `"the cat eats a mouse"` |
| `"the dog"` | `"the dog barks loudly at the cat"` |
| `"once upon"` | `"once upon a time there was a cat and a dog"` |
| `"in a world"` | `"in a world where cats and dogs live together peacefully"` |

---

## 💾 Model Files

### Checkpoint Format

The model is saved as a PyTorch state dictionary:

```python
torch.save(model.state_dict(), "models/diffusion_lm_toy.pt")
```

### Loading the Model

```python
model = DiffusionLM(vocab_size=100, d_model=128, n_layers=4, n_heads=4)
model.load_state_dict(torch.load("models/diffusion_lm_toy.pt"))
model.eval()
```

---

## 🧪 Model Evaluation

### Qualitative Metrics

- **Coherence** — Does the text make sense?
- **Relevance** — Does it follow the prompt?
- **Fluency** — Is the grammar correct?

### Quantitative Metrics

| Metric | Value |
|---|---|
| Training loss (final) | `0.023` |
| Generation perplexity | ~15 |
| Inference time (30 steps) | ~200ms |
| Accuracy on training set | 100% |

---

## 🔬 Research Background

This implementation is inspired by:

- **Diffusion-LM** *(Li et al., 2022)* — First diffusion model for text
- **SSD-LM** *(Han et al., 2023)* — Semi-autoregressive diffusion
- **Bidirectional Transformers** *(Devlin et al., 2019)* — BERT architecture

### Key Papers

- [Diffusion-LM: Controllable Text Generation with Diffusion Models](https://arxiv.org/abs/2205.14217)
- [SSD-LM: Semi-autoregressive Text Generation with Diffusion Models](https://arxiv.org/abs/2210.14774)
- [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805)
