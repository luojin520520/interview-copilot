# Interview Copilot

AI-powered real-time interview assistant with speech recognition, intent analysis, and answer generation.

## Features

- **Real-time Speech Recognition**: Dual-track audio capture for both interviewer and candidate
- **NLU Intent Analysis**: Automatic question type classification (behavioral, technical, design, etc.)
- **AI Answer Generation**: Context-aware answers based on resume and job description
- **Strategy Generation**: Pre-interview preparation with personalized Q&A suggestions
- **Interview Reports**: Post-interview analysis with performance scores and improvement recommendations
- **Hidden Admin Console**: Full system configuration and management

## Tech Stack

### Frontend
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Zustand (State Management)
- Socket.IO Client
- Framer Motion

### Backend
- Node.js / Express
- TypeScript
- Prisma (PostgreSQL)
- Redis (Caching & Pub/Sub)
- Socket.IO
- OpenAI API (ASR & LLM)

### Infrastructure
- Docker Compose
- PostgreSQL
- Redis
- MinIO (S3-compatible storage)
- Qdrant (Vector Database)

## Quick Start

### Prerequisites

- Node.js >= 18
- Docker & Docker Compose
- OpenAI API Key

### 1. Clone and Install

```bash
cd C:\interview-copilot

# Install dependencies
npm install

# Install workspace dependencies
cd frontend && npm install && cd ..
cd backend && npm install && cd ..
```

### 2. Environment Setup

```bash
# Copy environment template
copy env.example .env

# Edit .env with your API keys
# Required: OPENAI_API_KEY, JWT_SECRET, ADMIN_JWT_SECRET
```

### 3. Start Infrastructure

```bash
# Start PostgreSQL, Redis, MinIO, Qdrant
docker-compose up -d

# Wait for services to be ready
docker-compose ps
```

### 4. Database Setup

```bash
cd backend

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev

# Seed initial data (admin user, billing plans, prompts)
npm run db:seed
```

### 5. Start Development Servers

```bash
# From root directory
npm run dev

# Or start separately:
# Terminal 1: npm run dev:backend
# Terminal 2: npm run dev:frontend
```

### 6. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **WebSocket**: ws://localhost:3001/ws
- **Admin Console**: http://localhost:3000/admin-console (Ctrl+Shift+A)

## Default Accounts

### Test User
- Email: `test@example.com`
- Password: `test123`

### Admin User
- Email: `admin@interview-copilot.com`
- Password: `admin123`

## Admin Console Access

The admin console is intentionally hidden. Access methods:

1. **Direct URL**: `/admin-console`
2. **Keyboard Shortcut**: Press `Ctrl+Shift+A` on any page
3. **URL Parameter**: `?admin=true` (requires login)

Non-admin users receive a 404 response for security.

## API Documentation

### REST Endpoints

#### Authentication
```
POST /api/auth/register      - Register new user
POST /api/auth/login         - Login user
GET  /api/auth/me           - Get current user profile
POST /api/auth/admin/login  - Admin login
```

#### Strategy
```
POST /api/strategy/upload-resume  - Upload resume (multipart)
POST /api/strategy/generate       - Generate interview strategy
GET  /api/strategy                - List strategies
GET  /api/strategy/:id            - Get strategy details
```

#### Interview
```
POST /api/interview/start   - Start interview session
POST /api/interview/end     - End interview session
GET  /api/interview/history - Get interview history
```

#### Report
```
GET  /api/report/:id        - Get interview report
POST /api/report/:id/generate - Regenerate report
```

#### Billing
```
GET  /api/billing/quota     - Get user quota
GET  /api/billing/plans     - Get available plans
POST /api/billing/checkout  - Create Stripe checkout
```

#### Admin (requires admin token)
```
GET  /api/admin/config       - Get system configs
POST /api/admin/config       - Update configs
GET  /api/admin/prompts      - Get prompt templates
POST /api/admin/prompts      - Update prompt
GET  /api/admin/billing      - Get billing config
POST /api/admin/billing      - Update billing config
GET  /api/admin/system-status - Get system health
```

### WebSocket Protocol

See `backend/tests/ws_samples.json` for complete message examples.

#### Client → Server
```json
{"type": "start_interview", "session_id": "...", "resume_id": "..."}
{"type": "stop_interview", "session_id": "..."}
{"type": "pause_interview", "session_id": "..."}
{"type": "resume_interview", "session_id": "..."}
{"type": "heartbeat", "session_id": "..."}
```

#### Server → Client
```json
{"type": "asr_partial", "track": "interviewer", "partial_text": "..."}
{"type": "asr_final_nlu", "track": "interviewer", "transcript": "...", "nlu": {...}}
{"type": "answer_partial", "segment_id": "...", "partial": "..."}
{"type": "answer_final", "segment_id": "...", "short_answer": "...", "bullets": [...]}
{"type": "interview_end", "duration_seconds": 3600, "report_available": true}
```

## Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection URL | Yes |
| `REDIS_URL` | Redis connection URL | Yes |
| `JWT_SECRET` | User JWT signing secret | Yes |
| `ADMIN_JWT_SECRET` | Admin JWT signing secret | Yes |
| `OPENAI_API_KEY` | OpenAI API key for ASR/LLM | Yes |
| `STRIPE_SECRET_KEY` | Stripe secret key | For payments |
| `S3_ENDPOINT` | MinIO/S3 endpoint | Yes |

### Third-Party Service Replacement

#### ASR Provider
Default: OpenAI Whisper API

To use Deepgram:
1. Set `ASR_PROVIDER=deepgram` in admin console
2. Add `DEEPGRAM_API_KEY` to environment

#### LLM Provider
Default: OpenAI GPT-4

Models configurable via admin console:
- `LLM_FAST_MODEL`: For real-time answers (default: gpt-4o-mini)
- `LLM_DEEP_MODEL`: For detailed analysis (default: gpt-4o)

#### Vector Database
Default: Qdrant (local)

To use Pinecone:
1. Set `VECTOR_DB_PROVIDER=pinecone` in admin console
2. Configure `PINECONE_API_KEY` and `PINECONE_INDEX`

## Performance Targets

| Metric | Target |
|--------|--------|
| ASR partial → display | < 400ms |
| Question → short answer | < 1.5s |
| Final answer generation | < 3s |
| NLU intent accuracy | ≥ 90% |
| Entity extraction recall | ≥ 95% |

## Testing

```bash
cd backend

# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run specific test file
npx jest tests/integration/nlu.test.ts
```

## Project Structure

```
interview-copilot/
├── frontend/                 # Next.js frontend
│   ├── src/
│   │   ├── app/             # App Router pages
│   │   ├── components/      # React components
│   │   ├── hooks/           # Custom hooks
│   │   ├── lib/             # Utilities
│   │   └── stores/          # Zustand stores
│   └── package.json
├── backend/                  # Express backend
│   ├── src/
│   │   ├── config/          # Configuration
│   │   ├── middleware/      # Express middleware
│   │   ├── routes/          # API routes
│   │   ├── services/        # Business logic
│   │   └── websocket/       # WebSocket handlers
│   ├── prisma/              # Database schema
│   └── tests/               # Test files
├── shared/                   # Shared TypeScript types
├── docker-compose.yml
└── README.md
```

## Development Workflow

1. **Strategy Generation Flow**
   - User uploads resume → Parse and vectorize
   - User inputs JD → Generate strategy via LLM
   - Store strategy for interview reference

2. **Interview Session Flow**
   - Request permissions (mic + system audio)
   - Establish WebSocket connection
   - Stream audio to ASR service
   - NLU classifies questions → Retrieve context → Generate answer
   - Display real-time transcripts and suggestions

3. **Admin Management Flow**
   - Configure API providers dynamically
   - Update prompt templates (hot reload)
   - Monitor system health

## Troubleshooting

### System Audio Not Working
- Ensure you check "Share audio" when sharing screen
- Chrome/Edge on Windows works best
- Some virtual meeting apps may block system audio

### ASR Timeouts
- Check OpenAI API key and rate limits
- Enable stub mode for development: Set `ASR_STUB_MODE=true`

### Database Connection Issues
- Verify PostgreSQL is running: `docker-compose ps`
- Check `DATABASE_URL` format

## License

MIT License - See LICENSE file for details.

## Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request
