# 🚀 Deployment Guide - Jira Clone

## Quick Deploy to Vercel (Recommended)

### 1. Login to Vercel
```bash
npx vercel login
```

### 2. Deploy
```bash
npx vercel --yes
```

### 3. Configure Environment Variables
In your Vercel dashboard, go to your project → Settings → Environment Variables and add:

```
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSyCmqr5YvGkY4WUOUYk6m9KirCdgDnMi3OU
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=jira-e38b9.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=jira-e38b9
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=jira-e38b9.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=380645725998
NEXT_PUBLIC_FIREBASE_APP_ID=1:380645725998:web:a5a1bbec031f693c610cbf
```

### 4. Redeploy
After adding environment variables, redeploy:
```bash
npx vercel --prod
```

## Alternative: Deploy to Netlify

### 1. Build the project
```bash
npm run build
```

### 2. Install Netlify CLI
```bash
npm install -g netlify-cli
```

### 3. Deploy
```bash
netlify deploy --prod --dir=.next
```

## Alternative: Deploy to Railway

### 1. Install Railway CLI
```bash
npm install -g @railway/cli
```

### 2. Login and Deploy
```bash
railway login
railway init
railway up
```

## Firebase Configuration

Make sure your Firebase project has:
- ✅ Authentication enabled (Email/Password)
- ✅ Firestore Database created
- ✅ Storage enabled
- ✅ Web app configured

## After Deployment

1. **Test the live URL** - Make sure all features work
2. **Share the link** - Your app will be available at `https://your-app-name.vercel.app`
3. **Monitor usage** - Check Vercel dashboard for analytics

## Troubleshooting

- If environment variables aren't working, redeploy after adding them
- If Firebase errors occur, check that all services are enabled
- If build fails, check the build logs in Vercel dashboard
