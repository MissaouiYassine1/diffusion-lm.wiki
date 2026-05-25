# Project Roadmap

This page tracks the project's progress using Scrum methodology. Each sprint represents one week of development.

## 📅 Sprint 1: Core Model (Days 1-3)

**Goal**: Implement a working Diffusion Language Model on toy data

| Issue | Task | Status |
|-------|------|--------|
| #1 | Initialize GitHub project structure | ✅ Done |
| #2 | Implement character-level tokenizer | ✅ Done |
| #3 | Create bidirectional transformer model | ✅ Done |
| #4 | Implement forward diffusion (noise addition) | ✅ Done |
| #5 | Implement backward diffusion (generation) | ✅ Done |
| #6 | Train on toy dataset | ✅ Done |
| #7 | Test generation with examples | ✅ Done |

**Deliverable**: Working model that can generate "the cat eats a mouse"

---

## 📅 Sprint 2: FastAPI Backend (Days 4-6)

**Goal**: Build a production-ready REST API

| Issue | Task | Status |
|-------|------|--------|
| #8 | Create /health endpoint | ✅ Done |
| #9 | Create /generate endpoint | ✅ Done |
| #10 | Add Pydantic validation | ✅ Done |
| #11 | Implement rate limiting (10 req/min) | ✅ Done |
| #12 | Configure CORS middleware | ✅ Done |
| #13 | Create /batch_generate endpoint | ✅ Done |
| #14 | Generate Swagger documentation | ✅ Done |

**Deliverable**: Fully documented API at http://localhost:8000/docs

---

## 📅 Sprint 3: Streamlit Frontend (Days 7-9)

**Goal**: Create an interactive user interface

| Issue | Task | Status |
|-------|------|--------|
| #15 | Create Streamlit base interface | ✅ Done |
| #16 | Connect to API with client | ✅ Done |
| #17 | Add diffusion step visualization | ✅ Done |
| #18 | Implement session history | ✅ Done |
| #19 | Create metrics dashboard | ✅ Done |
| #20 | Add Lottie animations | ✅ Done |
| #21 | Professional CSS styling | ✅ Done |

**Deliverable**: Interactive UI at http://localhost:8501

---

## 📅 Sprint 4: Docker & Deployment (Days 10-11)

**Goal**: Containerize the entire application

| Issue | Task | Status |
|-------|------|--------|
| #22 | Create Dockerfile for API | ✅ Done |
| #23 | Create Dockerfile for Streamlit | ✅ Done |
| #24 | Configure Docker Compose | ✅ Done |
| #25 | Add environment variables | ✅ Done |
| #26 | Test local deployment | ✅ Done |

**Deliverable**: One-command deployment with `docker-compose up`

---

## 📅 Sprint 5: Content & Delivery (Days 12-14)

**Goal**: Prepare final deliverables

| Issue | Task | Status |
|-------|------|--------|
| #27 | Generate 5+ AI images | 🔄 In Progress |
| #28 | Generate 2+ AI videos | 🔄 In Progress |
| #29 | Create 50-slide PowerPoint | 🔄 In Progress |
| #30 | Record 20-minute video | 🔄 In Progress |
| #31 | Write complete README | 🔄 In Progress |
| #32 | Submit to Classroom | ⏳ Pending |

**Deliverable**: Complete project submission

---

## 📊 Sprint Velocity Chart

| Sprint | Planned Points | Completed Points | Velocity |
|--------|---------------|------------------|----------|
| Sprint 1 | 14 | 14 | 100% |
| Sprint 2 | 11 | 11 | 100% |
| Sprint 3 | 14 | 14 | 100% |
| Sprint 4 | 8 | 8 | 100% |
| Sprint 5 | 13 | In Progress | - |

---

## 🎯 Next Milestones

- [ ] Complete all 5 AI images for presentation
- [ ] Generate 2 videos showing diffusion process
- [ ] Finalize 50-slide PowerPoint presentation
- [ ] Record 20-minute video with live demo
- [ ] Submit all deliverables to Classroom