# Selfie AGI Assistant Platform

A comprehensive, enterprise-ready AGI Assistant platform built to compete with ChatGPT, Claude, and Perplexity. Features custom JWT authentication, multi-model AI integration, and real-time conversation management.

## Features

### Core Functionality
- **Custom Authentication System**: JWT-based auth with bcrypt password hashing
- **Multi-Model AI Integration**: OpenAI GPT-4, Anthropic Claude, Google Gemini, Ollama
- **Conversation Management**: Projects, conversations, and message threading
- **Real-time Chat Interface**: Beautiful, responsive chat UI with markdown support
- **Message History**: Full conversation history with token usage tracking
- **Enterprise Security**: Bcrypt hashing, JWT tokens, session management, audit logs

### Technical Stack

**Backend:**
- Express.js + TypeScript
- PostgreSQL (via Supabase)
- Custom JWT Authentication
- bcryptjs for password hashing
- Multi-AI provider integration

**Frontend:**
- React 18 + TypeScript
- Vite build tool
- TailwindCSS styling
- Zustand state management
- React Router v6
- React Markdown for message rendering

**Database:**
- Comprehensive PostgreSQL schema
- 10+ tables with relationships
- Indexes and constraints
- Audit logging
- Session management

## Getting Started

### Prerequisites

- Node.js 18+ 
- PostgreSQL database (Supabase recommended)
- AI API keys (OpenAI, Anthropic, or Google)
- pnpm (recommended) or npm

### Installation

1. **Clone and setup**
   ```bash
   cd selfie-agi-assistant
   ```

2. **Backend Setup**
   ```bash
   cd backend
   pnpm install
   cp .env.example .env
   ```

3. **Frontend Setup**
   ```bash
   cd ..
   pnpm install
   cp .env.example .env
   ```

4. **Configure Environment Variables**
   
   Edit `backend/.env`:
   ```env
   PORT=3001
   NODE_ENV=development
   
   # Database (Supabase PostgreSQL)
   DB_HOST=your-supabase-host.supabase.co
   DB_PORT=5432
   DB_NAME=postgres
   DB_USER=postgres
   DB_PASSWORD=your-database-password
   DB_SSL=true
   
   # JWT Secrets (generate secure random strings!)
   JWT_ACCESS_SECRET=your-very-long-random-secret-here
   JWT_REFRESH_SECRET=your-very-long-random-refresh-secret-here
   
   # CORS
   CORS_ORIGIN=http://localhost:5173
   
   # AI Model API Keys (at least one required)
   OPENAI_API_KEY=sk-...
   ANTHROPIC_API_KEY=sk-ant-...
   GOOGLE_API_KEY=...
   OLLAMA_BASE_URL=http://localhost:11434
   ```
   
   Edit frontend `.env`:
   ```env
   VITE_API_URL=http://localhost:3001/api
   ```

5. **Initialize Database**
   
   Connect to your PostgreSQL database and run:
   ```bash
   psql -h your-host -U postgres -d postgres -f backend/src/migrations/schema.sql
   ```
   
   Or via Supabase Dashboard:
   - Go to SQL Editor
   - Paste contents of `backend/src/migrations/schema.sql`
   - Execute

6. **Start Development Servers**
   
   Terminal 1 (Backend):
   ```bash
   cd backend
   pnpm dev
   ```
   
   Terminal 2 (Frontend):
   ```bash
   pnpm dev
   ```

7. **Access the Application**
   
   Open http://localhost:5173 in your browser

## Usage

### 1. Register an Account
- Navigate to the auth page
- Click "Register" tab
- Fill in your details
- Create account

### 2. Start a Conversation
- After login, you'll see the Dashboard
- Click "New Chat" to create a conversation
- Type your message and send

### 3. AI Models
- The system will use the default AI model (GPT-4 if configured)
- AI responses include markdown formatting
- Token usage is tracked for each message

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/refresh` - Refresh access token
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user profile

### Chat
- `GET /api/chat/projects` - Get user projects
- `POST /api/chat/conversations` - Create conversation
- `GET /api/chat/conversations/:projectId` - Get conversations
- `GET /api/chat/messages/:conversationId` - Get messages
- `POST /api/chat/messages` - Send message
- `GET /api/chat/models` - Get available AI models

## Database Schema

### Core Tables
- **users**: User accounts with authentication
- **sessions**: JWT refresh token management
- **projects**: Organization of conversations
- **conversations**: Chat threads
- **conversation_participants**: User access to conversations
- **messages**: Chat messages with AI responses
- **files**: File attachments (ready for implementation)
- **message_files**: Message-file associations
- **ai_models**: Available AI models catalog
- **conversation_ai_config**: Per-conversation model settings
- **audit_logs**: Comprehensive audit trail

## Architecture

### Backend Architecture
```
backend/
├── src/
│   ├── config/          # Configuration and database
│   ├── controllers/     # Request handlers
│   ├── middleware/      # Authentication middleware
│   ├── routes/          # API route definitions
│   ├── services/        # AI service integration
│   ├── utils/           # JWT, password utilities
│   ├── migrations/      # Database schema
│   ├── app.ts           # Express app setup
│   └── index.ts         # Server entry point
├── package.json
└── tsconfig.json
```

### Frontend Architecture
```
src/
├── pages/              # Page components
│   ├── Auth.tsx        # Login/Register
│   ├── Dashboard.tsx   # Projects & conversations
│   └── Chat.tsx        # Chat interface
├── services/          # API client
│   └── api.ts
├── store/             # Zustand state management
│   ├── auth.ts        # Auth state
│   └── chat.ts        # Chat state
└── App.tsx            # Router & auth flow
```

## Security Features

### Authentication
- Bcrypt password hashing (12 rounds)
- JWT access tokens (15 min expiry)
- JWT refresh tokens (7 day expiry)
- Session management in database
- Secure logout with token cleanup

### Password Requirements
- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

### API Security
- Helmet.js security headers
- CORS configuration
- Rate limiting (100 requests per 15 min)
- SQL injection prevention
- Input validation

### Audit Logging
- All authentication events logged
- User actions tracked
- IP address and user agent recorded
- Before/after states for critical operations

## AI Integration

### Supported Providers
1. **OpenAI** (GPT-4, GPT-4 Turbo)
   - Requires OPENAI_API_KEY
   - Best for general-purpose tasks

2. **Anthropic** (Claude 3 Opus, Sonnet)
   - Requires ANTHROPIC_API_KEY
   - Best for long-form content

3. **Google** (Gemini Pro)
   - Requires GOOGLE_API_KEY
   - Cost-effective option

4. **Ollama** (Local models)
   - Free, runs locally
   - Requires Ollama installation

### Adding More Models
Edit `backend/src/migrations/schema.sql` and add to ai_models insert:
```sql
INSERT INTO ai_models (provider, name, version, context_window, ...)
VALUES ('provider', 'model-name', 'version', 8192, ...);
```

## Production Deployment

### Backend Deployment
1. Build TypeScript:
   ```bash
   cd backend
   pnpm build
   ```

2. Deploy to your Node.js hosting (Heroku, Railway, DigitalOcean, etc.)

3. Set production environment variables

4. Run migrations on production database

### Frontend Deployment
1. Build production bundle:
   ```bash
   pnpm build
   ```

2. Deploy `dist/` folder to:
   - Vercel
   - Netlify
   - Cloudflare Pages
   - Any static hosting

3. Update VITE_API_URL to production backend URL

### Database
- Use managed PostgreSQL (Supabase, AWS RDS, DigitalOcean)
- Enable SSL connections
- Regular backups
- Connection pooling

## Troubleshooting

### Backend won't start
- Check PostgreSQL connection
- Verify environment variables
- Check port 3001 is available

### Frontend can't connect to backend
- Verify backend is running
- Check VITE_API_URL in .env
- Check CORS_ORIGIN in backend .env

### AI responses fail
- Verify AI API keys are set
- Check API key validity
- Review error messages in backend console

### Database connection fails
- Check PostgreSQL is running
- Verify DB_* environment variables
- Confirm network access to database
- Check SSL settings

## Development

### Running Tests
```bash
# Backend
cd backend
pnpm test

# Frontend
pnpm test
```

### Code Quality
```bash
# Linting
pnpm lint

# Type checking
pnpm type-check
```

## Contributing

This is a proprietary project. For contribution guidelines, contact the development team.

## License

Proprietary - All rights reserved

## Support

For support and questions:
- Email: support@selfie-agi.com
- Documentation: [Internal docs]
- Enterprise support available

---

**Selfie AGI Assistant** - Enterprise-grade AI conversation platform
Built with precision, secured by design, powered by the latest AI models.