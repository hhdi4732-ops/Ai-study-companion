# 🛠️ Local Development Setup

## Prerequisites

- **Node.js** 18+ (download from nodejs.org)
- **MongoDB** (local or MongoDB Atlas free tier)
- **Git**
- **Code Editor** (VS Code recommended)

## Step 1: Clone Repository

```bash
git clone https://github.com/hhdi4732-ops/ai-study-companion.git
cd ai-study-companion
```

## Step 2: Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local

# Start development server
npm run dev
```

**Frontend URL:** http://localhost:5173

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

## Step 3: Backend Setup

```bash
cd ../backend

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Start development server
npm run dev
```

**Backend URL:** http://localhost:5000

### Available Scripts

```bash
npm run dev      # Start development server with hot reload
npm run build    # Build for production
npm start        # Start production server
npm run seed     # Seed database with sample data
npm run lint     # Run ESLint
```

## Step 4: Database Setup

### Option A: MongoDB Atlas (Recommended)

1. Go to https://www.mongodb.com/cloud/atlas
2. Create free account
3. Create free tier cluster (M0)
4. Click "Connect" and copy connection string
5. Add to `backend/.env`:
   ```
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/ai-study-db?retryWrites=true&w=majority
   ```
6. Run seed script:
   ```bash
   cd backend
   npm run seed
   ```

### Option B: Local MongoDB

1. Install MongoDB (https://www.mongodb.com/try/download/community)
2. Start MongoDB:
   ```bash
   # Windows
   mongod
   
   # Mac (if installed via Homebrew)
   brew services start mongodb-community
   
   # Linux
   sudo systemctl start mongod
   ```
3. Add to `backend/.env`:
   ```
   MONGO_URI=mongodb://localhost:27017/ai-study-db
   ```
4. Seed database:
   ```bash
   cd backend
   npm run seed
   ```

## Step 5: Environment Variables

### Frontend (.env.local)

```env
# API Configuration
VITE_API_URL=http://localhost:5000/api
VITE_API_TIMEOUT=30000

# Google OAuth (get from Google Cloud Console)
VITE_GOOGLE_CLIENT_ID=your_google_client_id_here

# App Configuration
VITE_APP_NAME=AI Study Companion
VITE_APP_VERSION=1.0.0

# Feature Flags
VITE_ENABLE_VOICE_ASSISTANT=true
VITE_ENABLE_PDF_PROCESSING=true
VITE_ENABLE_NOTIFICATIONS=true
VITE_ENABLE_DARK_MODE=true
```

### Backend (.env)

```env
# Server
NODE_ENV=development
PORT=5000
HOST=localhost

# Database
MONGO_URI=mongodb+srv://user:password@cluster.mongodb.net/ai-study-db
MONGO_DB_NAME=ai-study-db

# JWT (generate random 32+ character strings)
JWT_SECRET=your_super_secret_key_minimum_32_characters_long
JWT_REFRESH_SECRET=your_refresh_secret_minimum_32_characters_long
JWT_EXPIRE=7d
JWT_REFRESH_EXPIRE=30d

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback

# Email (for OTP - optional for development)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM=noreply@aicompanion.com

# AI APIs (get from respective platforms)
OPENAI_API_KEY=sk-your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key

# Cloud Storage (optional for development)
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret

# CORS
CORS_ORIGIN=http://localhost:5173,http://localhost:3000

# Logging
LOG_LEVEL=debug

# Frontend URL
FRONTEND_URL=http://localhost:5173
```

## Step 6: Verify Everything Works

### Test Frontend
```bash
cd frontend
npm run dev
```
Open http://localhost:5173 - Should see landing page

### Test Backend
```bash
cd ../backend
npm run dev
```
Test API: `curl http://localhost:5000/api/health`

### Test Database Connection
Check backend console for MongoDB connection success message

## 🧪 Testing Features Locally

### 1. Register & Login
1. Go to http://localhost:5173
2. Click "Register"
3. Fill form and submit
4. Verify email (check console for OTP in dev)
5. Login with credentials

### 2. Test AI Assistant
1. Login to dashboard
2. Go to AI Assistant
3. Send a test message
4. (Note: Without OpenAI key, responses will be mocked)

### 3. Test Notes
1. Create a new note
2. Test CRUD operations
3. Test export to PDF

### 4. Test Quiz
1. Create a quiz
2. Attempt quiz
3. View results

## 🐛 Troubleshooting

### Frontend won't start
```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Backend won't connect to MongoDB
- Check MONGO_URI in .env
- Verify MongoDB is running
- Check network access if using MongoDB Atlas
- Verify username/password

### Port already in use
```bash
# Kill process using port 5173 (frontend)
lsof -i :5173
kill -9 <PID>

# Kill process using port 5000 (backend)
lsof -i :5000
kill -9 <PID>
```

### CORS errors
- Check backend CORS_ORIGIN includes frontend URL
- Ensure backend is running on port 5000
- Ensure frontend is running on port 5173

### Module not found errors
```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

## 📚 Next Steps

1. Complete setup above
2. Explore the codebase
3. Read API documentation (docs/API.md)
4. Read Database documentation (docs/DATABASE.md)
5. Start implementing features from Phase 2

## 💡 Development Tips

- Use VS Code with **ES7+ React/Redux/React-Native snippets** extension
- Install **MongoDB for VS Code** extension for database management
- Use **REST Client** extension for API testing
- Keep browser dev tools open (F12) for debugging
- Use React Query DevTools for API state debugging
- Use MongoDB Compass for database visualization
