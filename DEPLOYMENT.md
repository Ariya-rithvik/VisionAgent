# CardioAI Deployment Guide

Deploy CardioAI with Vercel (Frontend) + Railway (Backend)

## 🚀 Quick Deploy Links

### Frontend (Vercel)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Ariya-rithvik/VisionAgent&project-name=cardioai-frontend&repository-name=VisionAgent&root-directory=ai3d/frontend&env=VITE_STREAM_API_KEY,VITE_BACKEND_URL&envDescription=Stream%20API%20key%20and%20backend%20URL&envLink=https://getstream.io)

### Backend (Railway)
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new?pathName=%2Fnew&repo=https%3A%2F%2Fgithub.com%2FAriya-rithvik%2FVisionAgent&rootDirectory=ai3d%2Fbackend&envs=STREAM_API_KEY%2CGOOGLE_API_KEY%2CHORDE_API_KEY&optionalEnvs=HORDE_API_KEY)

---

## 📋 Step-by-Step Deployment

### 1️⃣ Deploy Frontend to Vercel

1. Click the **Deploy with Vercel** button above
2. Sign in with your GitHub account
3. Configure project settings:
   - **Root Directory:** `ai3d/frontend`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Add environment variables:
   - `VITE_STREAM_API_KEY`: Your Stream API key
   - `VITE_BACKEND_URL`: Your Railway backend URL (from step 2)
5. Click **Deploy**

### 2️⃣ Deploy Backend to Railway

1. Click the **Deploy on Railway** button above
2. Sign in with your GitHub account
3. Configure environment variables:
   - `STREAM_API_KEY`: Your Stream.io API key
   - `GOOGLE_API_KEY`: Your Google API key (for Gemini Vision)
   - `HORDE_API_KEY`: Your Horde API key (optional)
4. Railway will automatically:
   - Build the Docker image
   - Deploy the backend
   - Provide a public URL
5. Copy the Railway URL and add it as `VITE_BACKEND_URL` in Vercel

---

## 🔑 Required API Keys

Before deploying, gather these:

| API | Where to Get | Purpose |
|---|---|---|
| **Stream API Key** | https://getstream.io | Vision Agent SDK, camera streaming |
| **Google API Key** | https://console.cloud.google.com | Gemini Vision 2.0 for analysis |
| **Horde API Key** | https://www.horde.ai | Image generation (optional) |

---

## 🔄 Continuous Deployment

Once deployed:
- **Frontend:** Automatically redeploys on pushes to GitHub's `main` branch
- **Backend:** Automatically redeploys on `main` branch via Railway webhook

---

## 📝 Environment Variables

### Frontend (.env.local or Vercel)
```
VITE_STREAM_API_KEY=your_stream_api_key_here
VITE_BACKEND_URL=https://your-railway-backend.up.railway.app
```

### Backend (.env)
```
STREAM_API_KEY=your_stream_api_key
GOOGLE_API_KEY=your_google_api_key
HORDE_API_KEY=your_horde_api_key
```

---

## 🧪 Verify Deployment

### Check Frontend
```bash
curl https://your-vercel-url.vercel.app
```

### Check Backend Health
```bash
curl https://your-railway-url.up.railway.app/docs
```

---

## 📊 Production Considerations

- **CORS:** Update `backend/main.py` with your Vercel domain
- **Rate Limiting:** Configure in backend for API protection
- **Logging:** Check Railway logs in dashboard for issues
- **Secrets:** Never commit `.env` files; use platform secret management

---

## 🆘 Troubleshooting

| Issue | Solution |
|---|---|
| **CORS Error** | Add Vercel domain to CORS whitelist in `backend/main.py` |
| **Vision API Quota** | Check Google Cloud quotas; may need to upgrade plan |
| **Backend Timeout** | Increase timeout in Vercel function settings or Railway |
| **API Key Invalid** | Verify keys in respective service dashboards |

---

## 📞 Support

- **Stream:** https://getstream.io/support
- **Railway:** https://railway.app/support
- **Vercel:** https://vercel.com/support
- **Google Cloud:** https://cloud.google.com/support

---

**Deployed:** March 1, 2026 - CardioSim AI Live! 🏆
