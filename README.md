# TATACONNECT

**Connect families with trusted help in Cameroon**

TATACONNECT is a web platform that connects job seekers (housekeepers, nannies, caregivers) with families and employers in Cameroon. The app features job listings, profile browsing, messaging, and a secure authentication system.

## Features

- 🔐 **User Authentication** - Secure sign-up and sign-in with Firebase Auth
- 👥 **Dual User Types** - Job seekers and employers
- 💼 **Job Listings** - Browse and search available positions
- 📝 **Post Jobs** - Employers can create job postings
- 👤 **Profile Browsing** - View detailed profiles of caregivers
- 💬 **Messaging System** - Direct communication between users
- 🌍 **Cameroon-Focused** - Localized for Cameroon regions and cities
- 💰 **Local Currency** - Payments in FCFA
- 🎨 **Modern UI** - Clean, responsive design with TailwindCSS

## Tech Stack

- **Frontend:** React 18 + TypeScript + Vite
- **Styling:** Tailwind CSS v4
- **UI Components:** Shadcn/ui
- **Backend:** Firebase (Authentication + Firestore + Storage)
- **Routing:** React Router v7
- **Deployment:** Netlify
- **Package Manager:** pnpm

## Getting Started

### Prerequisites

- Node.js 18 or higher
- pnpm (`npm install -g pnpm`)
- Firebase account
- Netlify account (for deployment)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/tataconnect.git
cd tataconnect
```

2. Install dependencies:
```bash
pnpm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

4. Edit `.env.local` and add your Firebase configuration:
```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

5. Run the development server:
```bash
pnpm run dev
```

6. Open [http://localhost:5173](http://localhost:5173) in your browser

## Firebase Setup

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed Firebase configuration instructions, including:
- Setting up Authentication
- Creating Firestore database
- Configuring security rules
- Enabling Storage

## Deployment

This app is configured for deployment on Netlify with automatic builds from GitHub.

**Quick Deploy:**
1. Push code to GitHub
2. Connect repository to Netlify
3. Add Firebase environment variables in Netlify
4. Deploy!

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

## Project Structure

```
tataconnect/
├── src/
│   ├── app/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   └── routes.ts       # Route configuration
│   ├── contexts/           # React contexts (Auth)
│   ├── hooks/              # Custom hooks (Firestore)
│   ├── lib/                # Firebase configuration
│   ├── imports/            # Images and assets
│   └── styles/             # CSS files
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
├── netlify.toml            # Netlify configuration
├── DEPLOYMENT.md           # Deployment guide
└── package.json            # Dependencies
```

## Available Scripts

- `pnpm run dev` - Start development server
- `pnpm run build` - Build for production
- `pnpm run preview` - Preview production build locally
- `pnpm run lint` - Run ESLint

## Environment Variables

Required environment variables for Firebase:

| Variable | Description |
|----------|-------------|
| `VITE_FIREBASE_API_KEY` | Firebase API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `VITE_FIREBASE_APP_ID` | Firebase app ID |

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For support, email support@tataconnect.com or create an issue in the repository.

## Acknowledgments

- Built with [Vite](https://vitejs.dev/)
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Icons from [Lucide](https://lucide.dev/)
- Backend by [Firebase](https://firebase.google.com/)
- Deployed on [Netlify](https://www.netlify.com/)
