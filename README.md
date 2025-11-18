## ADDED Wagmi , WalletConnect, viem  and tanstackQuery to the project

## 📁 New Project Structure 

```
corex-arc/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── layouts/         # Layout components
│   │   │   └── MainLayout.tsx
│   │   ├── ui/              # Shadcn UI components
│   │   ├── Hero.tsx
│   │   ├── Navigation.tsx
│   │   ├── Features.tsx
│   │   ├── Stats.tsx
│   │   ├── Footer.tsx
│   │   └── ProtectedRoute.tsx
│   ├── pages/               # Page components
│   │   ├── Index.tsx        # Landing page
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Trading.tsx
│   │   ├── Markets.tsx
│   │   ├── Wallet.tsx
│   │   ├── Settings.tsx
│   │   └── NotFound.tsx
│   ├── contexts/            # React contexts
│   │   └── AuthContext.tsx
|   |   └── AppkitProvider.tsx #--------------------------------- Added Provider for wallet connect
│   ├── services/            # API services
│   │   └── api.ts
│   ├── hooks/               # Custom hooks
│   ├── lib/                 # Utility functions
│   ├── App.tsx              # Main app component
│   └── main.tsx             # App entry point
├── server/                  # Backend API
│   ├── controllers/         # Route controllers
│   ├── models/              # Database models
│   ├── routes/              # API routes
│   ├── middlewares/         # Custom middlewares
│   └── config/              # Configuration files



<img width="1910" height="947" alt="image" src="https://github.com/user-attachments/assets/55fd982f-14ef-438d-90b4-aca1f6fddd3b" />
<img width="1910" height="944" alt="image" src="https://github.com/user-attachments/assets/5359e6f3-9c26-4ca0-9181-cdd5298037d0" />


├── public/                  # Static assets
└── package.json
```
