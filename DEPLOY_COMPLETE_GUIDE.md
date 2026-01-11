# Complete Deployment Guide - Photext

## 🌍 Live Deployment in 15 Minutes

### Architecture
```
Frontend (Vercel) → Backend (Railway) → Database (Railway Postgres)
                          ↓
                    Cloudflare R2
                    Google Gemini API
```

---

## 📊 Free Tier Services Used

| Service | Free Tier | Usage |
|---------|-----------|-------|
| **Vercel** | 100GB bandwidth/month | Frontend hosting |
| **Railway** | $5 free credits/month | Backend & Database |
| **Cloudflare R2** | 10GB storage + 10M operations | File storage |
| **Google Gemini** | 60 requests/minute | AI rewrites |

---

## 🚀 Step-by-Step Deployment

### Phase 1: Setup Services (5 minutes)

#### 1A. Create GitHub Repository
```bash
git init
git add .
git commit -m "Initial commit: Photext full-stack app"
git remote add origin https://github.com/YOUR_USERNAME/photext-site.git
git branch -M main
git push -u origin main
```

#### 1B. Create Accounts
- Vercel: https://vercel.com/signup
- Railway: https://railway.app/
- Cloudflare: https://dash.cloudflare.com/sign-up

---

### Phase 2: Database Setup (3 minutes)

#### Option A: Railway Postgres (Recommended)
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Create project
cd backend
railway init
# Select "Create a new project"

# Add PostgreSQL
railway add
# Select PostgreSQL

# View connection string
railway variable get DATABASE_URL
```

#### Option B: Vercel Postgres
1. Go to https://vercel.com/postgres
2. Click "Create database"
3. Copy connection string

---

### Phase 3: Backend Deployment (4 minutes)

#### Via Railway
```bash
cd backend

# Install dependencies
npm install

# Set environment variables
railway variable set JWT_SECRET="$(openssl rand -hex 32)"
railway variable set GOOGLE_GENERATIVE_AI_KEY="your-key"
railway variable set CLOUDFLARE_ACCESS_KEY_ID="your-key"
railway variable set CLOUDFLARE_SECRET_ACCESS_KEY="your-secret"
railway variable set CLOUDFLARE_R2_BUCKET_NAME="photext-prod"
railway variable set CLOUDFLARE_ACCOUNT_ID="your-id"
railway variable set NEXT_PUBLIC_APP_URL="https://photext.vercel.app"
railway variable set NODE_ENV="production"

# Deploy
railway up

# Run migrations
railway run npx prisma migrate deploy

# Get URL
railway open
```

**Backend URL**: Will be like `https://photext-backend-prod.railway.app`

---

### Phase 4: Frontend Deployment (3 minutes)

#### Via Vercel (Easiest)
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd frontend
vercel deploy --prod

# Follow prompts:
# - Link to GitHub project? YES
# - Set project name: photext
# - Set build command: npm run build
# - Set output: .next
```

#### Set Environment Variables in Vercel Dashboard
1. Go to https://vercel.com/dashboard
2. Select "photext" project
3. Settings → Environment Variables
4. Add:
   ```
   NEXT_PUBLIC_API_URL = https://photext-backend-prod.railway.app
   NEXT_PUBLIC_APP_URL = https://photext.vercel.app
   ```
5. Redeploy: `vercel deploy --prod`

**Frontend URL**: https://photext.vercel.app

---

## 🔑 Required API Keys

### 1. Google Gemini API
1. Go to https://aistudio.google.com/app/apikey
2. Click "Create API key"
3. Copy key: `GOOGLE_GENERATIVE_AI_KEY`

### 2. Cloudflare R2
1. Go to https://dash.cloudflare.com/
2. R2 → Create bucket
3. Settings → API tokens → Create token
4. Get:
   - `CLOUDFLARE_ACCESS_KEY_ID`
   - `CLOUDFLARE_SECRET_ACCESS_KEY`
   - `CLOUDFLARE_ACCOUNT_ID`
   - `CLOUDFLARE_R2_BUCKET_NAME`

### 3. JWT Secret (Generate Locally)
```bash
openssl rand -hex 32
# Use output as JWT_SECRET
```

---

## ✅ Verification Checklist

- [ ] GitHub repo created and pushed
- [ ] Railway database running
- [ ] Backend deployed to Railway
- [ ] Database migrations applied
- [ ] Frontend deployed to Vercel
- [ ] Environment variables set on both
- [ ] API URL configured in frontend
- [ ] Google Gemini API key added
- [ ] Cloudflare R2 bucket created

---

## 🧪 Test the Deployment

1. **Open Frontend**: https://photext.vercel.app
2. **Create Account**: Use register page
3. **Upload Image**: Test file upload
4. **Extract Text**: Check OCR works
5. **Rewrite Text**: Test Gemini API
6. **Check Logs**:
   ```bash
   railway logs  # Backend logs
   vercel logs photext  # Frontend logs
   ```

---

## 🔧 Troubleshooting

### Frontend Build Fails
```bash
cd frontend
npm install
npm run build
vercel deploy --prod --force
```

### Backend Connection Issues
```bash
# Check backend URL in frontend env vars
# Check DATABASE_URL in Railway
railway variable ls

# Test backend directly
curl https://photext-backend-prod.railway.app/api/health
```

### Database Migration Failed
```bash
# Re-run migrations
cd backend
railway run npx prisma migrate deploy
```

### API Returns 500 Error
```bash
# View backend logs
railway logs

# Check all env vars set
railway variable ls
```

---

## 📈 Monitoring

### Railway Dashboard
- https://railway.app/dashboard
- View: Logs, CPU, Memory, Network

### Vercel Dashboard
- https://vercel.com/dashboard
- View: Deployments, Analytics, Logs

### Database
```bash
# Connect to Postgres
railway run psql -d $DATABASE_URL

# List tables
\dt

# View users
SELECT * FROM "User";
```

---

## 💰 Cost Breakdown (Monthly)

| Service | Free Tier | Cost |
|---------|-----------|------|
| Vercel | 100GB bandwidth | $0 |
| Railway | $5 credits | ~$0-5 |
| Cloudflare R2 | 10GB + operations | $0 |
| Google Gemini | 60 req/min free | $0 |
| **Total** | | **$0-5/month** |

---

## 🎯 Next Steps

1. **Custom Domain**
   - Buy domain (Namecheap, GoDaddy)
   - Add to Vercel: Settings → Domains

2. **SSL Certificate**
   - Automatically handled by Vercel

3. **Email Authentication**
   - Set up SMTP server for OTP

4. **Analytics**
   - Add Vercel Analytics
   - Add Google Analytics to frontend

5. **Scaling**
   - Upgrade Railway plan if needed
   - Monitor Vercel bandwidth

---

## 📚 Additional Resources

- Railway Docs: https://docs.railway.app/
- Vercel Docs: https://vercel.com/docs
- Next.js Docs: https://nextjs.org/docs
- NestJS Docs: https://docs.nestjs.com/
- Prisma Docs: https://www.prisma.io/docs/

---

**🎉 Your app is now LIVE!**

Share your frontend URL: **https://photext.vercel.app**
