# Photext - Deployment Checklist

## Pre-Deployment ✅

- [ ] All environment variables configured
- [ ] Database migrations tested locally
- [ ] Frontend build passes: `npm run build`
- [ ] Backend build passes: `npm run build`
- [ ] All tests passing (if applicable)
- [ ] README updated with deployment info
- [ ] Dependencies locked in package-lock.json

## Deployment Steps ✅

### Backend (Railway)
- [ ] Create Railway account
- [ ] Push code to GitHub
- [ ] Create Railway project
- [ ] Add PostgreSQL database
- [ ] Set all environment variables
- [ ] Deploy backend: `railway up`
- [ ] Run migrations: `railway run npx prisma migrate deploy`
- [ ] Test health endpoint: `/health` and `/api/health`
- [ ] Copy backend URL to clipboard

### Frontend (Vercel)
- [ ] Create Vercel account
- [ ] Connect GitHub repository
- [ ] Set NEXT_PUBLIC_API_URL environment variable
- [ ] Deploy: `vercel deploy --prod`
- [ ] Verify frontend loads: https://photext.vercel.app
- [ ] Test authentication flow
- [ ] Test file upload
- [ ] Test OCR extraction

### External Services
- [ ] Google Gemini API key obtained
- [ ] Cloudflare R2 bucket created
- [ ] R2 credentials configured in Railway
- [ ] SMTP configured for email OTP (optional)

## Post-Deployment Testing ✅

- [ ] Frontend loads without errors
- [ ] Login page displays
- [ ] User registration works
- [ ] OTP verification works
- [ ] File upload works
- [ ] OCR extracts text
- [ ] AI rewriting works
- [ ] Export functionality works
- [ ] Credit system displays
- [ ] Error handling works
- [ ] Backend health check passes: `curl backend-url/health`
- [ ] Database queries work
- [ ] No CORS errors
- [ ] No 500 errors in logs

## Monitoring Setup ✅

- [ ] Enable Railway monitoring
- [ ] Enable Vercel analytics
- [ ] Set up error tracking (optional)
- [ ] Configure alert emails
- [ ] Document log access procedures

## Security Checks ✅

- [ ] JWT secret is strong (32+ chars, random)
- [ ] Passwords hashed in database
- [ ] CORS configured correctly
- [ ] HTTPS enabled on both services (automatic)
- [ ] Environment variables not in git
- [ ] Sensitive data not in logs
- [ ] API keys from secure sources

## Performance ✅

- [ ] Frontend Lighthouse score > 80
- [ ] Backend response time < 500ms
- [ ] Database queries optimized
- [ ] Static assets cached
- [ ] Images optimized

## Documentation ✅

- [ ] README.md updated with live URLs
- [ ] Deployment guide created
- [ ] Troubleshooting guide available
- [ ] Team access documented
- [ ] Runbook created for common issues

## Maintenance Plan ✅

- [ ] Weekly log review scheduled
- [ ] Monthly cost review scheduled
- [ ] Database backup strategy defined
- [ ] Update strategy defined
- [ ] Rollback procedure documented

---

## Quick Links

| Service | URL | Dashboard |
|---------|-----|-----------|
| **Frontend** | https://photext.vercel.app | https://vercel.com/dashboard |
| **Backend** | https://photext-backend.railway.app | https://railway.app/dashboard |
| **Database** | PostgreSQL on Railway | https://railway.app/dashboard |

---

## Emergency Contacts / Escalation

- Railway Support: https://railway.app/support
- Vercel Support: https://vercel.com/support
- Cloudflare Support: https://support.cloudflare.com

---

## Sign-Off

- Deployed by: _________________
- Date: _________________
- Approved by: _________________
- Status: 🟢 LIVE
