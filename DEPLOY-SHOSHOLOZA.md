# Deploy Shosholoza Website to Firebase

The Shosholoza website has been built and is ready to deploy to your Firebase hosting alongside the Nordic Pro website.

## ✅ What's Ready

- Built static site in `/shosholoza/` directory
- All 13 pages fully functional
- Screenshots included
- Ready for Firebase deployment

## 🚀 Deploy to Firebase (2 Steps)

### Step 1: Pull the Latest Code

```bash
git checkout shosholoza-firebase-deploy
git pull origin shosholoza-firebase-deploy
```

### Step 2: Deploy to Firebase

```bash
# If you haven't logged in to Firebase yet:
firebase login

# Deploy (this will deploy both Nordic Pro AND Shosholoza):
firebase deploy --only hosting
```

## 📍 Where Will It Be?

After deployment:

- **Nordic Pro**: https://nordic-pro.web.app/ (or your custom domain)
- **Shosholoza**: https://nordic-pro.web.app/shosholoza/

The Shosholoza site will be available at the `/shosholoza/` path on your same Firebase hosting.

## 🔗 Accessing Pages

- Home: `https://nordic-pro.web.app/shosholoza/`
- About: `https://nordic-pro.web.app/shosholoza/about`
- Pathway: `https://nordic-pro.web.app/shosholoza/pathway`
- Contact: `https://nordic-pro.web.app/shosholoza/contact`
- etc.

## ⚙️ Alternative: Deploy Only Shosholoza

If you want to test deploying just the Shosholoza files without touching Nordic Pro:

```bash
# Create a temporary Firebase config
firebase hosting:channel:deploy shosholoza-preview
```

This creates a preview URL you can test before deploying to production.

## 📱 View on iPhone

Once deployed, just open `https://nordic-pro.web.app/shosholoza/` on your iPhone Safari - it will work perfectly!

## 🆘 Troubleshooting

**"Firebase command not found"**
```bash
npm install -g firebase-tools
```

**"Not authorized"**
```bash
firebase login
```

**"Wrong project"**
Check that `.firebaserc` shows `"default": "nordic-pro"`

---

**That's it!** The website is production-ready and will deploy in about 30 seconds.
