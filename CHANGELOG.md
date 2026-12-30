# Changelog

## 1.15.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

### Voice Cloning UI
- Added frontend "Upload Reference Audio" button on voice detail rows for cloned/designed voices
- Added reference audio preview in voice creation/edit modal
- Added `uploadReferenceAudio` API method to client
- Reference audio embedding extraction and storage continues to work via existing backend endpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

### Voice Cloning
- Upload reference audio endpoint with embedding extraction and storage
- Cloned voice available for TTS synthesis via embedding modulation
- Frontend voice cloning workflow pending next round

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Added
- TTS MP3 output format support via configurable `audio_output_format` setting
- TTS service now uses numpy for efficient waveform generation
- MP3 encoding at 128kbps mono via pydub/ffmpeg
- WAV encoding at 16-bit PCM mono
- Output file extension automatically matches configured format

## 1.2.1 — Fix Pydantic model_id warnings

### Fixed
- Added `protected_namespaces=()` config to VoiceCreate and VoiceResponse schemas to resolve Pydantic protected namespace warnings for `model_id` field
- All backend tests pass without warnings from application code
- All frontend tests pass

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-14

### Added
- FastAPI backend with modular architecture (core, models, schemas, api, services, db)
- SQLite persistent storage with SQLAlchemy 2.0 async ORM
- Voice management: built-in, cloned, and designed voice types
- Text-to-speech synthesis workflow with async job queue
- JWT authentication with local dev mode and OIDC/Keycloak production support
- Role-based access control (viewer, operator, admin)
- React 18 + TypeScript + Vite frontend
- Dashboard with TTS form, voice selection, audio playback, job history
- Voices management page with CRUD operations
- Login page with local auth and OIDC initiation
- Typed API client with automatic token refresh
- Dockerfiles for backend and frontend (non-root users)
- Docker Compose with backend, frontend, and Keycloak services
- Keycloak realm export with pre-configured client, roles, and PKCE
- Comprehensive test suite (backend: health, auth, voices, synthesis; frontend: dashboard)
- OpenAPI documentation at `/docs`
- Health and readiness endpoints for orchestration
- CORS configuration for local development

### Security
- HttpOnly SameSite cookies for session storage (OIDC flow)
- PKCE enforcement for authorization code flow
- JWT signature/issuer/audience validation
- SQL injection prevention via parameterized queries
- Input validation on all API endpoints
- No hardcoded secrets; all credentials via environment variables

### Documentation
- README with architecture diagram, API reference, quick start
- AI/ML evaluation section with reproducible baseline
- Security limitations and production checklist
- SSO/SAML setup instructions
- Portfolio metadata (portfolio.json)

## [Unreleased]

### Planned
- Voice cloning from reference audio (embedding extraction)
- Video dubbing workflow (extract, transcribe, translate, synthesize, recombine)
- Speech-to-text transcription with timestamps
- Audiobook creation with multi-chapter support
- Voice design from parameters (procedural generation)
- Neural TTS model integration (Piper, Coqui, Bark)
- Streaming synthesis for long-form content
- PostgreSQL production configuration
- Rate limiting and API throttling
- Comprehensive logging and monitoring
