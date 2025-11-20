# ReviewSync 📱💬

> A full-stack WhatsApp-based product review collection system that enables businesses to gather customer feedback through natural conversations.

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104-green.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18.2-61DAFB.svg)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791.svg)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://www.docker.com/)
[![Twilio](https://img.shields.io/badge/Twilio-WhatsApp-F22F46.svg)](https://www.twilio.com/whatsapp)

---

## 🎯 Functionalities

### Core Features
- **📱 WhatsApp Integration**: Seamlessly collect reviews through WhatsApp using Twilio's API
- **💬 Conversational Flow**: Multi-turn conversation to gather product name, customer name, and detailed reviews
- **🗄️ Data Persistence**: Store all reviews in PostgreSQL database with timestamps
- **🌐 Web Dashboard**: Beautiful React frontend to view and manage all collected reviews
- **🔄 Real-time Updates**: Auto-refresh dashboard every 30 seconds to show new reviews
- **🐳 Containerized**: Fully Dockerized application for easy deployment
- **⚡ Fast & Scalable**: Built with FastAPI for high performance
- **🎨 Responsive Design**: Mobile-first UI using Tailwind CSS

### User Experience
- **Simple Conversation**: Natural chat flow for collecting reviews
- **Input Validation**: Ensures quality data with minimum length requirements
- **Error Handling**: Graceful error messages and retry mechanisms
- **Session Management**: 30-minute session timeout for abandoned conversations
- **Loading States**: Clear feedback during data fetching
- **Empty States**: User-friendly messages when no reviews exist

---

## 🎥 Project Videos

The main repo ships with two demo videos inside the `demo-video` folder. You can play them directly from the cloned project or via the raw GitHub URLs.

### 📱 Mobile Screencast

![Mobile Screencast](/demo-video/mobile-demo.mp4)

### 💻 Laptop Screencast
![Laptop Screencast](/demo-video/laptop-demo.mp4)


## 🛠️ Tech Stack

### Backend
| Technology | Purpose | Version |
|------------|---------|---------|
| **Python** | Programming Language | 3.11 |
| **FastAPI** | Web Framework | 0.104.1 |
| **SQLAlchemy** | ORM | 2.0.23 |
| **PostgreSQL** | Database | 15 |
| **Twilio SDK** | WhatsApp Integration | 8.10.0 |
| **Pydantic** | Data Validation | 2.5.0 |
| **Uvicorn** | ASGI Server | 0.24.0 |

### Frontend
| Technology | Purpose | Version |
|------------|---------|---------|
| **React** | UI Library | 18.2.0 |
| **Vite** | Build Tool | 5.0.0 |
| **Tailwind CSS** | Styling Framework | 3.3.6 |
| **Axios** | HTTP Client | 1.6.0 |
| **date-fns** | Date Formatting | 2.30.0 |

### DevOps & Infrastructure
| Technology | Purpose |
|------------|---------|
| **Docker** | Containerization |
| **Docker Compose** | Multi-container Orchestration |
| **PostgreSQL Alpine** | Lightweight Database Image |
| **Nginx Alpine** | Web Server for Frontend |
| **ngrok** | Local Tunnel for Development |

---

## 🏗️ Architecture Flow

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERACTION                         │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 │ WhatsApp Message
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                       TWILIO PLATFORM                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │         WhatsApp Business API                             │  │
│  │  • Receives user messages                                 │  │
│  │  • Sends bot replies                                      │  │
│  │  • Handles media & formatting                             │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 │ HTTP POST (Webhook)
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                       NGROK TUNNEL                               │
│  • Exposes local backend to internet                            │
│  • HTTPS tunnel (required by Twilio)                            │
│  • URL: https://abc123.ngrok.io                                 │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 │ Forwarded Request
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND (FastAPI)                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Webhook Handler (/webhook/whatsapp)                     │  │
│  │  ┌──────────────────────────────────────────────────┐   │  │
│  │  │  1. Parse Twilio Request                          │   │  │
│  │  │     • Extract: From, Body, MessageSid            │   │  │
│  │  │                                                    │   │  │
│  │  │  2. Session Management                            │   │  │
│  │  │     • Get/Create user session                     │   │  │
│  │  │     • Check timeout (30 min)                      │   │  │
│  │  │     • Track conversation state                    │   │  │
│  │  │                                                    │   │  │
│  │  │  3. State Machine                                 │   │  │
│  │  │     ┌─────────────────────────────────────┐      │   │  │
│  │  │     │ INITIAL → WAITING_PRODUCT           │      │   │  │
│  │  │     │     ↓                                 │      │   │  │
│  │  │     │ WAITING_NAME                         │      │   │  │
│  │  │     │     ↓                                 │      │   │  │
│  │  │     │ WAITING_REVIEW                       │      │   │  │
│  │  │     │     ↓                                 │      │   │  │
│  │  │     │ COMPLETED (Save to DB)               │      │   │  │
│  │  │     └─────────────────────────────────────┘      │   │  │
│  │  │                                                    │   │  │
│  │  │  4. Input Validation                              │   │  │
│  │  │     • Check minimum lengths                       │   │  │
│  │  │     • Validate data format                        │   │  │
│  │  │                                                    │   │  │
│  │  │  5. Generate TwiML Response                       │   │  │
│  │  │     • Create reply message                        │   │  │
│  │  │     • Return XML to Twilio                        │   │  │
│  │  └──────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  REST API Endpoints                                      │  │
│  │  • GET /api/reviews         → List all reviews          │  │
│  │  • GET /api/reviews/{id}    → Get single review         │  │
│  │  • GET /                    → Health check              │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Port: 8000                                                     │
└─────────────────────────────────────────────────────────────────┘
                    │                            │
                    │                            │ REST API Calls
                    │ SQLAlchemy ORM             │
                    ▼                            ▼
┌──────────────────────────────┐  ┌──────────────────────────────┐
│     POSTGRESQL DATABASE       │  │     FRONTEND (React)          │
│  ┌────────────────────────┐  │  │  ┌────────────────────────┐  │
│  │  Table: reviews        │  │  │  │  Components            │  │
│  │  ├─ id (PK)            │  │  │  │  ├─ App.jsx            │  │
│  │  ├─ contact_number     │  │  │  │  ├─ ReviewList.jsx     │  │
│  │  ├─ user_name          │  │  │  │  └─ ReviewCard.jsx     │  │
│  │  ├─ product_name       │  │  │  │                         │  │
│  │  ├─ product_review     │  │  │  │  Services              │  │
│  │  └─ created_at         │  │  │  │  └─ api.js (Axios)     │  │
│  │                         │  │  │  │                         │  │
│  │  Indexes:               │  │  │  │  Features              │  │
│  │  • contact_number       │  │  │  │  ├─ Auto-refresh 30s   │  │
│  │  • product_name         │  │  │  │  ├─ Loading states     │  │
│  │  • created_at           │  │  │  │  ├─ Error handling     │  │
│  └────────────────────────┘  │  │  │  └─ Responsive grid    │  │
│                               │  │  └────────────────────────┘  │
│  Port: 5432                   │  │                               │
│  Volume: postgres_data        │  │  Port: 3000 (Nginx:80)       │
└──────────────────────────────┘  └──────────────────────────────┘
```

### Data Flow

#### 1. **Review Collection Flow** (WhatsApp → Database)
```
┌─────────┐    Message     ┌─────────┐   Webhook    ┌──────────┐
│  User   │ ──────────────→│ Twilio  │ ────────────→│ Backend  │
│(WhatsApp)│                │         │              │(FastAPI) │
└─────────┘                └─────────┘              └──────────┘
                                                           │
                                                           │ Store
                                                           ▼
                                                    ┌──────────┐
                                                    │PostgreSQL│
                                                    │ Database │
                                                    └──────────┘
```

#### 2. **Review Display Flow** (Database → Frontend)
```
┌──────────┐   API Request   ┌──────────┐   SQL Query   ┌──────────┐
│ Frontend │ ───────────────→│ Backend  │ ─────────────→│PostgreSQL│
│ (React)  │                 │(FastAPI) │               │ Database │
└──────────┘                 └──────────┘               └──────────┘
     ▲                             │                          │
     │                             │                          │
     │      JSON Response          │      Result Set          │
     └─────────────────────────────┴──────────────────────────┘
```

### Conversation State Machine

```
┌──────────────────────────────────────────────────────────────┐
│                   CONVERSATION STATES                         │
└──────────────────────────────────────────────────────────────┘

State: INITIAL
  ↓
  User sends any message ("Hi", "Hello", etc.)
  Bot: "Hello! 👋 Which product would you like to review?"
  ↓
State: WAITING_PRODUCT
  ↓
  User: "iPhone 15"
  Bot: "Great! What's your name?"
  Session Data: { product_name: "iPhone 15" }
  ↓
State: WAITING_NAME
  ↓
  User: "John Doe"
  Bot: "Thanks John Doe! Please share your review of iPhone 15."
  Session Data: { product_name: "iPhone 15", user_name: "John Doe" }
  ↓
State: WAITING_REVIEW
  ↓
  User: "Amazing battery life, great camera!"
  Bot: "Thank you John Doe! Your review for iPhone 15 has been recorded. 🙏"
  ↓
  [Save to Database]
  ↓
State: COMPLETED
  ↓
  [Clear Session]
```

### Docker Container Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    DOCKER COMPOSE                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────┐  ┌────────────────────┐            │
│  │   db (PostgreSQL)  │  │  backend (FastAPI) │            │
│  │                    │  │                    │            │
│  │  Image: postgres:15│◄─│  Build: ./backend  │            │
│  │  Port: 5432        │  │  Port: 8000        │            │
│  │  Volume: postgres_ │  │  Env: DATABASE_URL │            │
│  │         data       │  │       TWILIO_*     │            │
│  │  Health: pg_isready│  │  Depends: db       │            │
│  └────────────────────┘  └────────────────────┘            │
│           ▲                        │                        │
│           │                        │                        │
│           └────────────────────────┘                        │
│                                                              │
│  ┌────────────────────┐                                     │
│  │ frontend (React)   │                                     │
│  │                    │                                     │
│  │  Build: ./frontend │                                     │
│  │  Multi-stage:      │                                     │
│  │    1. Node (build) │                                     │
│  │    2. Nginx (serve)│                                     │
│  │  Port: 3000 → 80   │                                     │
│  │  Depends: backend  │                                     │
│  └────────────────────┘                                     │
│                                                              │
│  Network: reviewsync_network (bridge)                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 📦 Project Structure

```
reviewsync/
├── 📁 backend/                    # FastAPI Backend
│   ├── 📁 app/
│   │   ├── __init__.py
│   │   ├── main.py               # Main app, webhook, API routes
│   │   ├── database.py           # Database connection & session
│   │   ├── models.py             # SQLAlchemy models
│   │   └── schemas.py            # Pydantic validation schemas
│   ├── Dockerfile                # Backend container config
│   ├── requirements.txt          # Python dependencies
│   ├── .env.example              # Environment template
│   └── README.md                 # Backend documentation
│
├── 📁 frontend/                   # React Frontend
│   ├── 📁 src/
│   │   ├── 📁 components/
│   │   │   ├── ReviewCard.jsx    # Single review display
│   │   │   └── ReviewList.jsx    # Review list with fetching
│   │   ├── 📁 services/
│   │   │   └── api.js            # Axios HTTP client
│   │   ├── 📁 utils/
│   │   │   └── dateFormatter.js  # Date utilities
│   │   ├── App.jsx               # Main app component
│   │   ├── main.jsx              # React entry point
│   │   └── index.css             # Global styles
│   ├── 📁 public/
│   ├── Dockerfile                # Frontend container config
│   ├── nginx.conf                # Nginx web server config
│   ├── package.json              # Node dependencies
│   ├── vite.config.js            # Vite build config
│   ├── tailwind.config.js        # Tailwind CSS config
│   ├── .env.example              # Environment template
│   └── README.md                 # Frontend documentation
│
├── docker-compose.yml            # Multi-container orchestration
├── .env                          # Environment variables (gitignored)
├── .env.example                  # Environment template
├── .gitignore                    # Git ignore rules
├── README.md                     # This file
```

---

## 🚀 Quick Start

### Prerequisites
- ✅ Docker & Docker Compose
- ✅ Twilio Account (free tier)
- ✅ ngrok (for local development)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd reviewsync
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` with your Twilio credentials:
   ```env
   TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   TWILIO_AUTH_TOKEN=your_auth_token_here
   TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
   ```

3. **Start the application**
   ```bash
   docker-compose up --build
   ```

4. **Expose backend with ngrok** (new terminal)
   ```bash
   ngrok http 8000
   ```

5. **Configure Twilio webhook**
   - Go to [Twilio WhatsApp Sandbox](https://console.twilio.com/us1/develop/sms/try-it-out/whatsapp-learn)
   - Set webhook URL: `https://your-ngrok-url.ngrok.io/webhook/whatsapp`
   - Method: POST

6. **Test via WhatsApp**
   - Send join code to Twilio sandbox number
   - Start conversation with "Hi"
   - Follow prompts to submit a review

7. **View reviews**
   - Open `http://localhost:3000` in browser

---

## 📖 Detailed Documentation

- **[backend/README.md](backend/README.md)** - Backend API documentation
- **[frontend/README.md](frontend/README.md)** - Frontend architecture guide


---

## 🧪 Testing

### Test with WhatsApp
1. Join Twilio sandbox
2. Send message: `Hi`
3. Follow conversation flow
4. Check frontend for your review

### Test API directly
```bash
# Health check
curl http://localhost:8000

# Get all reviews
curl http://localhost:8000/api/reviews

# Test webhook
curl -X POST http://localhost:8000/webhook/whatsapp \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "From=whatsapp:+1234567890&Body=Hello&MessageSid=SM123"
```

---

## 🐳 Docker Commands

```bash
# Start all services
docker-compose up

# Start in background
docker-compose up -d

# Rebuild and start
docker-compose up --build

# Stop all services
docker-compose down

# Stop and remove volumes (clears database)
docker-compose down -v

# View logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f backend
```

---

## 🔧 Development

### Backend Development
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend Development
```bash
cd frontend
npm install
npm run dev
```

---

## 🌐 Deployment

### Recommended Platforms
- **Railway** - Easy PostgreSQL addon, auto HTTPS
- **Render** - Free tier, Docker support
- **Heroku** - Classic PaaS with addons
- **AWS/GCP/Azure** - Full control, more setup

### Environment Variables for Production
```env
DATABASE_URL=postgresql://user:pass@host:5432/dbname
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
```

**Built with ❤️ using FastAPI, React, PostgreSQL, and Twilio**

