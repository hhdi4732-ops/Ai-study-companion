# 🚀 Deployment Guide

## Overview

The application uses a three-tier deployment:
- **Frontend**: Vercel
- **Backend**: Render or Railway
- **Database**: MongoDB Atlas

---

## 1. Database Setup - MongoDB Atlas

### Create Account & Cluster

1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up or login
3. Create new project (e.g., "AI Study Companion")
4. Create M0 free tier cluster
5. Choose region close to your users
6. Wait for cluster to deploy (2-3 minutes)

### Configure Security

1. **Network Access**
   - Click "Network Access" in left sidebar
   - Click "Add IP Address"
   - Select "Allow access from anywhere" (0.0.0.0/0) for development
   - For production, use specific IPs only

2. **Database Access**
   - Click "Database Access"
   - Click "Add New Database User"
   - Create username and password
   - Select "Built-in Role" → "Atlas admin"
   - Click "Add User"

### Get Connection String

1. Click "Clusters"
2. Click "Connect" on your cluster
3. Select "Connect your application"
4. Choose "Node.js" driver
5. Copy connection string
6. Replace `<password>` with your database user password
7. Add to backend `.env` as `MONGO_URI`

---

## 2. Frontend Deployment - Vercel

### Setup

1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "New Project"
4. Select your `ai-study-companion` repository
5. Click "Import"

### Configuration

1. **Project Settings**
   - Framework: Vite
   - Root Directory: `./frontend`
   - Build Command: `npm run build`
   - Output Directory: `dist`

2. **Environment Variables**
   - Add from `frontend/.env.example`:
   ```
   VITE_API_URL=https://your-backend.onrender.com/api
   VITE_GOOGLE_CLIENT_ID=your_google_client_id
   VITE_APP_NAME=AI Study Companion
   ```

3. Click "Deploy"

### Monitor

- Visit your Vercel dashboard
- Check deployment logs
- Production URL: `https://your-project.vercel.app`

### Auto-Deploy from GitHub

- Every push to `main` automatically deploys
- Preview deployments for pull requests
- Automatic rollback available

---

## 3. Backend Deployment - Render

### Setup

1. Go to https://render.com
2. Sign up with GitHub
3. Click "New +" → "Web Service"
4. Connect your GitHub repository
5. Select `ai-study-companion` repo

### Configuration

1. **Service Settings**
   - Name: `ai-study-companion-api`
   - Environment: `Node`
   - Region: Select closest to users
   - Branch: `main`
   - Root Directory: `backend`
   - Build Command: `npm install && npm run build`
   - Start Command: `npm start`

2. **Environment Variables**
   - Click "Advanced"
   - Add all variables from `backend/.env`:
   ```
   NODE_ENV=production
   PORT=5000
   MONGO_URI=your_mongo_atlas_uri
   JWT_SECRET=your_secret_key
   JWT_REFRESH_SECRET=your_refresh_secret
   GOOGLE_CLIENT_ID=your_google_id
   GOOGLE_CLIENT_SECRET=your_google_secret
   OPENAI_API_KEY=your_openai_key
   CORS_ORIGIN=https://your-frontend.vercel.app
   ```

3. Click "Create Web Service"

### Monitor

- Visit Render dashboard
- Check deployment logs
- Production URL: `https://ai-study-companion-api.onrender.com`

### Important: Keep App Alive

- Free tier goes dormant after 15 mins
- Upgrade to paid tier for production
- Or use monitoring service like UptimeRobot

---

## 4. Update Frontend to Production Backend

After backend is deployed, update frontend environment:

1. Go to Vercel Dashboard
2. Select your project
3. Settings → Environment Variables
4. Update `VITE_API_URL` to production backend URL
5. Redeploy by pushing to GitHub

---

## 5. Custom Domain Setup

### Vercel (Frontend)

1. Vercel Dashboard → Project Settings
2. Domains
3. Add your domain
4. Follow DNS configuration instructions

### Render (Backend)

1. Render Dashboard → Service Settings
2. Custom Domains
3. Add your domain (e.g., api.yourdomain.com)
4. Follow DNS configuration

---

## 6. SSL/TLS Certificate

- **Vercel**: Automatic SSL
- **Render**: Automatic SSL
- **MongoDB Atlas**: Automatic SSL

All three providers handle SSL automatically.

---

## 7. Production Checklist

- [ ] MongoDB Atlas cluster created
- [ ] Database user created with strong password
- [ ] Network access configured
- [ ] Backend environment variables set
- [ ] Backend deployed to Render
- [ ] Backend URL noted
- [ ] Frontend environment variables updated
- [ ] Frontend deployed to Vercel
- [ ] Test all features in production
- [ ] Setup monitoring (UptimeRobot)
- [ ] Setup error tracking (Sentry)
- [ ] Enable backups in MongoDB Atlas
- [ ] Custom domain configured (optional)

---

## 8. Monitoring & Maintenance

### MongoDB Atlas

- Enable backups: Cluster Settings → Backup
- Monitor performance: Metrics section
- Set alerts: Alert Settings

### Render

- Monitor logs: Logs tab
- Set up alerts
- Monitor CPU/Memory usage

### Vercel

- Analytics tab for performance
- Error tracking
- Edge function monitoring

---

## 9. Performance Optimization

### Frontend (Vercel)

```bash
# Build optimization
npm run build

# Check bundle size
npm run analyze
```

### Backend (Render)

- Enable caching
- Optimize database queries
- Use connection pooling
- Monitor slow queries

### Database (MongoDB)

- Create indexes on frequently queried fields
- Monitor query performance
- Archive old data
- Use aggregation pipelines efficiently

---

## 10. Troubleshooting

### Backend won't start
```bash
# Check logs in Render dashboard
# Verify all env variables are set
# Check MongoDB connection
```

### CORS errors
- Update `CORS_ORIGIN` in backend .env
- Ensure frontend URL is whitelisted
- Restart backend

### Database connection issues
- Verify MONGO_URI in backend .env
- Check network access in MongoDB Atlas
- Verify credentials

### Frontend not loading
- Check `VITE_API_URL` in frontend .env
- Verify backend is running
- Check browser console for errors

---

## Useful Links

- [MongoDB Atlas Docs](https://docs.atlas.mongodb.com/)
- [Vercel Docs](https://vercel.com/docs)
- [Render Docs](https://render.com/docs)
- [Node.js Deployment Best Practices](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)
