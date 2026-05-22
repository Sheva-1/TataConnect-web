# TATACONNECT Deployment Guide

This guide will walk you through deploying your TATACONNECT app with Firebase and Netlify.

## Prerequisites

- A GitHub account
- A Firebase account (free tier is sufficient)
- A Netlify account (free tier is sufficient)
- Git installed on your computer

## Step 1: Set Up Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project" or select an existing project
3. Follow the setup wizard to create your project

### Enable Firebase Authentication

1. In your Firebase project, go to **Build > Authentication**
2. Click "Get started"
3. Enable **Email/Password** sign-in method
4. Click "Save"

### Create Firestore Database

1. In your Firebase project, go to **Build > Firestore Database**
2. Click "Create database"
3. Choose **Start in production mode** (we'll set up security rules later)
4. Select a Cloud Firestore location (choose closest to Cameroon: `europe-west1` or `europe-west3`)
5. Click "Enable"

### Set Up Firestore Security Rules

In the Firestore Database section, go to the "Rules" tab and replace with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.token.email == userId;
    }
    
    // Jobs collection
    match /jobs/{jobId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && 
        resource.data.employerId == request.auth.token.email;
    }
    
    // Profiles collection
    match /profiles/{profileId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
        request.auth.token.email == profileId;
    }
    
    // Messages collection
    match /messages/{messageId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null;
    }
  }
}
```

Click "Publish" to save the rules.

### Enable Firebase Storage (Optional)

1. In your Firebase project, go to **Build > Storage**
2. Click "Get started"
3. Use default security rules for now
4. Click "Done"

### Get Firebase Configuration

1. In your Firebase project, click the **gear icon** (⚙️) next to "Project Overview"
2. Click "Project settings"
3. Scroll down to "Your apps" section
4. Click the **Web** icon (`</>`) to add a web app
5. Register your app with a nickname (e.g., "TATACONNECT Web")
6. Copy the Firebase configuration object

## Step 2: Configure Environment Variables Locally

1. In your project root, you'll find a `.env.local` file
2. Open it and replace the placeholder values with your Firebase config:

```env
VITE_FIREBASE_API_KEY=your_actual_api_key
VITE_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

3. Save the file

## Step 3: Test Locally

```bash
# Install dependencies
pnpm install

# Run development server
pnpm run dev
```

Visit the local URL and test:
- Sign up with a new account
- Sign in with your account
- Check Firebase Console > Authentication to see your user
- Check Firebase Console > Firestore to see user data

## Step 4: Push to GitHub

### Initialize Git Repository (if not already done)

```bash
# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit - TATACONNECT app with Firebase integration"
```

### Create GitHub Repository

1. Go to [GitHub](https://github.com)
2. Click the **+** icon in the top right > "New repository"
3. Name your repository (e.g., `tataconnect`)
4. Choose **Public** or **Private**
5. Do NOT initialize with README (we already have one)
6. Click "Create repository"

### Push Code to GitHub

```bash
# Add GitHub remote (replace YOUR_USERNAME and YOUR_REPO)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push code
git branch -M main
git push -u origin main
```

## Step 5: Deploy to Netlify

### Option A: Deploy via Netlify UI (Recommended)

1. Go to [Netlify](https://app.netlify.com/)
2. Sign in or create an account
3. Click "Add new site" > "Import an existing project"
4. Choose "GitHub" as your Git provider
5. Authorize Netlify to access your GitHub
6. Select your `tataconnect` repository
7. Configure build settings:
   - **Branch to deploy:** `main`
   - **Build command:** `pnpm run build`
   - **Publish directory:** `dist`
8. Click "Show advanced" > "New variable" and add your Firebase environment variables:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
   - `VITE_FIREBASE_APP_ID`
9. Click "Deploy site"

### Option B: Deploy via Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Initialize Netlify in your project
netlify init

# Deploy
netlify deploy --prod
```

## Step 6: Configure Firebase for Production Domain

1. Go to Firebase Console > Authentication > Settings
2. Under "Authorized domains", add your Netlify domain:
   - `your-site-name.netlify.app`
   - (Optional) Add custom domain if you have one

## Step 7: Test Production Deployment

1. Visit your Netlify URL (e.g., `https://your-site-name.netlify.app`)
2. Test sign up, sign in, and other features
3. Verify data appears in Firebase Console

## Automatic Deployments

Every time you push to the `main` branch on GitHub, Netlify will automatically:
1. Pull the latest code
2. Run the build
3. Deploy the new version

## Custom Domain (Optional)

### On Netlify:
1. Go to your site settings on Netlify
2. Click "Domain management" > "Add custom domain"
3. Follow the instructions to configure DNS

### On Firebase:
1. Add your custom domain to Firebase authorized domains (step 6 above)

## Troubleshooting

### Build Fails on Netlify

- Check build logs in Netlify dashboard
- Ensure all environment variables are set correctly
- Verify `pnpm` is being used (set in `netlify.toml`)

### Authentication Doesn't Work

- Check that your Netlify domain is added to Firebase authorized domains
- Verify environment variables are set in Netlify
- Check browser console for errors

### Firestore Permission Denied

- Verify Firestore security rules are published
- Ensure user is authenticated before accessing data
- Check that user email matches document IDs where required

## Cost Considerations

### Firebase Free Tier Limits:
- **Authentication:** 10K verifications/month
- **Firestore:** 1 GB storage, 50K reads/day, 20K writes/day
- **Storage:** 5 GB storage, 1 GB downloads/day

### Netlify Free Tier Limits:
- **Bandwidth:** 100 GB/month
- **Build minutes:** 300 minutes/month
- **Sites:** Unlimited

Both should be sufficient for initial launch and testing. Monitor usage in dashboards.

## Next Steps

- Set up monitoring and analytics
- Add more features (job posting, messaging, etc.)
- Optimize images and performance
- Set up custom email templates in Firebase
- Configure backup for Firestore data

## Support

For issues or questions:
- Firebase: https://firebase.google.com/support
- Netlify: https://www.netlify.com/support/
- GitHub Issues: Create an issue in your repository
