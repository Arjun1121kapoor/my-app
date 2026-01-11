# Vercel Deployment Guide for Photext Frontend

## Prerequisites
- Vercel account (https://vercel.com)
- Vercel CLI installed: `npm install -g vercel`

## Quick Deploy

### 1. Connect Repository
```bash
vercel link
# Select existing project or create new
```

### 2. Set Environment Variables
In Vercel Dashboard:
1. Go to Settings → Environment Variables
2. Add these variables:

```
NEXT_PUBLIC_API_URL = https://photext-backend.railway.app
NEXT_PUBLIC_APP_URL = https://photext.vercel.app
```

### 3. Deploy
```bash
cd frontend
vercel deploy --prod
```

### 4. Get URL
Your frontend will be available at: `https://photext.vercel.app`

## Automatic Deployments

### Connect GitHub
1. Push code to GitHub
2. In Vercel: Settings → Git Integration
3. Select repository
4. Enable "Automatic deployments"
5. Every push to `main` branch auto-deploys

## Configuration Files

### vercel.json
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": ".next",
  "installCommand": "npm install"
}
```

## Environment Variables

```
# Frontend (visible to browser - NEXT_PUBLIC prefix)
NEXT_PUBLIC_API_URL=https://photext-backend.railway.app
NEXT_PUBLIC_APP_URL=https://photext.vercel.app
```

## Troubleshooting

### Build Fails
```bash
# Clear cache and redeploy
vercel deploy --prod --force
```

### API Connection Issues
1. Check NEXT_PUBLIC_API_URL is correct
2. Verify backend is running on Railway
3. Check CORS settings in backend

### View Logs
```bash
vercel logs photext
```

## Cost
- Free tier includes: 100GB bandwidth/month
- Automatic SSL certificate
- CDN worldwide

## Monitoring
- Vercel Dashboard: https://vercel.com/dashboard
- Analytics: Monitor request patterns
- Deployment history: View all deployments
