# Multichat Winter AI Chat Application

Modern full-stack chat application with AI integration.

## 🚀 Features
- **AI-Powered Chat** - Google Gemini + OpenRouter AI integration
- **Real-time Communication** - WebSocket-based chat
- **Modern Frontend** - React 19 + Vite + TypeScript
- **REST API Backend** - Node.js + Express
- **Type Safety** - TypeScript on both frontend and backend

## 🏗️ Project Structure
\\\
my_split_app/
├── frontend/          # React + Vite + TypeScript
│   ├── src/          # React components
│   ├── package.json  # React, Vite, Gemini AI
│   └── vite.config.ts
├── backend/          # Node.js + Express
│   ├── index.js      # Express server
│   ├── package.json  # Express, Axios, OpenRouter
│   └── .env          # API keys (not in repo)
└── README.md         # This file
\\\

## 🛠️ Tech Stack
### Frontend
- **React 19** - UI library
- **Vite** - Build tool & dev server
- **TypeScript** - Type safety
- **Google Gemini AI** - AI chat models
- **Lucide React** - Icon library

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **Axios** - HTTP client
- **OpenRouter API** - Alternative AI provider

## 📦 Installation

### Prerequisites
- Node.js 18+
- npm or yarn
- Google Gemini API key
- OpenRouter API key

### Setup
\\\ash
# Clone repository
git clone <repository-url>
cd my_split_app

# Install backend dependencies
cd backend
npm install
cp .env.example .env  # Add your API keys

# Install frontend dependencies
cd ../frontend
npm install
\\\

## 🚀 Running Locally

### Development
\\\ash
# Terminal 1: Start backend
cd backend
npm start  # Runs on port 5000

# Terminal 2: Start frontend
cd frontend
npm run dev  # Runs on port 5173
\\\

### Production Build
\\\ash
# Build frontend
cd frontend
npm run build

# Serve production build
npm run preview
\\\

## 🔧 Environment Variables

### Backend (.env file)
\\\env
OPENROUTER_API_KEY=your_openrouter_api_key
BACKEND_PORT=5000
# Add other variables as needed
\\\

## 🌐 Deployment

This application is currently deployed on VPS:
- **Server**: 185.245.34.196
- **Frontend**: React production build
- **Backend**: Node.js with PM2 process manager

## 📄 License

MIT License - see LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request
