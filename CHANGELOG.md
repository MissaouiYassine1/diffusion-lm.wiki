# Changelog

All notable changes to the Diffusion Language Model project.

## [1.0.0] - 2026-05-25

### Added
- Complete Diffusion Language Model implementation
- Bidirectional Transformer architecture
- Character-level tokenizer with special tokens
- Forward diffusion process (noise addition)
- Backward diffusion process (denoising generation)
- Training script for toy dataset

### API Features
- `/health` endpoint for service monitoring
- `/generate` endpoint for text generation
- `/batch_generate` endpoint for multiple prompts
- Pydantic request/response validation
- Rate limiting (10 requests per minute)
- CORS middleware configuration
- Automatic Swagger/OpenAPI documentation

### Frontend Features
- Streamlit-based interactive interface
- Generation page with parameter controls
- Step-by-step diffusion visualization
- Session history with persistence
- Metrics dashboard with Plotly charts
- Lottie animations
- Professional CSS styling

### Infrastructure
- Docker containers for API and frontend
- Docker Compose orchestration
- Environment variables configuration
- Nginx reverse proxy (optional)
- Deployment test script

### Documentation
- Complete README with installation guide
- API reference documentation
- Architecture overview
- Development guide
- Troubleshooting guide
- Wiki pages (9 pages total)

### Development
- Scrum board on GitHub Projects
- 32 issues planned across 5 sprints
- Pull request template
- Issue templates
- GitHub Actions CI/CD (basic)

---

## [0.5.0] - 2026-05-20

### Added
- Streamlit base interface
- API client for frontend-backend communication
- Generation history tracking

### Changed
- Improved error handling in API
- Better logging throughout application

### Fixed
- CORS configuration for local development
- Tokenizer edge cases with special characters

---

## [0.4.0] - 2026-05-18

### Added
- FastAPI backend structure
- Health check endpoint
- Generate endpoint with Pydantic models
- Rate limiting middleware

### Changed
- Restructured project for better modularity
- Moved model to backend/core/

---

## [0.3.0] - 2026-05-15

### Added
- Backward diffusion generation
- Temperature sampling for creativity
- Step-by-step generation logging

### Fixed
- Off-by-one error in mask ratio calculation
- Device placement issues (CPU/GPU)

---

## [0.2.0] - 2026-05-13

### Added
- Forward diffusion process
- Noise schedules (linear, cosine, sqrt)
- Training loop with toy dataset

### Changed
- Simplified model architecture for faster training

---

## [0.1.0] - 2026-05-10

### Added
- Initial project setup
- GitHub repository with README
- Project structure (backend/, frontend/, scripts/)
- Character-level tokenizer
- Bidirectional Transformer model skeleton

### Planned
- Complete diffusion implementation
- API development
- Frontend interface
- Docker deployment
- Final presentation materials

---

## Legend

- **Added**: New features
- **Changed**: Changes to existing functionality
- **Deprecated**: Soon-to-be removed features
- **Removed**: Removed features
- **Fixed**: Bug fixes
- **Security**: Security updates

---

## Version History

| Version | Date | Status |
|---------|------|--------|
| 1.0.0 | 2026-05-25 | Current |
| 0.5.0 | 2026-05-20 | Archived |
| 0.4.0 | 2026-05-18 | Archived |
| 0.3.0 | 2026-05-15 | Archived |
| 0.2.0 | 2026-05-13 | Archived |
| 0.1.0 | 2026-05-10 | Archived |

---

## Upcoming (Next Release)

### Planned for v1.1.0
- [ ] Subword tokenization (BPE)
- [ ] Pre-trained model weights
- [ ] Faster sampling algorithms
- [ ] More comprehensive test suite
- [ ] Performance benchmarks
