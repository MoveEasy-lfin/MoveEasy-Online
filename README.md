# MoveEasy-Online
MoveEasy Online — Full-Stack Fintech Platform Built for South Africa. Powered by AI. Installable on every device.
# MoveEasy Online — Full-Stack Fintech Platform

**Built for South Africa. Powered by AI. Installable on every device.**

---

## 📱 The Platform

**One ecosystem. Six products. Infinite possibilities.**

```
┌─────────────────────────────────────────────────────┐
│         MoveEasy Ecosystem Hub (moveeasy.co.za)     │
│           Unified Auth + Wallet Dashboard           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ⛽ EasyFuel          💳 EasyTransact              │
│  Lock fuel prices    Cash out vouchers            │
│                                                     │
│  🌿 GreenWallet      🤖 AI Data Bundles           │
│  Auto green savings  Smart data routing           │
│                                                     │
│  🏪 Merchant Market   🔒 SafeBet                  │
│  B2B AI sourcing     Crypto savings vault         │
│                                                     │
└─────────────────────────────────────────────────────┘
         ↓
            api.moveeasy.co.za (Railway Backend)
                     ↓
                        PostgreSQL + Redis + Supabase + Claude AI
                        ```

                        ---

                        ## 🚀 Quick Start

                        ### Prerequisites
                        - Node.js 18+
                        - npm or yarn
                        - Git
                        - GitHub account

                        ### Setup (15 minutes)

                        ```bash
                        # 1. Clone this repo
                        git clone https://github.com/Adminmove/MoveEasy.git
                        cd MoveEasy

                        # 2. Create development branch
                        git checkout -b development
                        git push -u origin development

                        # 3. Setup backend (already built on Railway)
                        # Backend is LIVE at: https://api.moveeasy.co.za
                        # No local backend setup needed

                        # 4. Setup frontend projects
                        cd frontend/moveeasy-hub
                        npm install
                        npm run dev
                        # Open http://localhost:5173

                        # 5. Build for production
                        npm run build

                        # 6. Deploy to Cloudflare Pages (auto via GitHub)
                        # (After connecting to Cloudflare)
                        git add .
                        git commit -m "feat: add moveeasy-hub"
                        git push origin development
                        ```

                        ---

                        ## 📁 Repository Structure

                        ```
                        MoveEasy/
                        ├── backend/                          # Node.js/Express API (Railway)
                        │   ├── src/
                        │   │   ├── routes/                   # API endpoints
                        │   │   │   ├── auth.js               # Authentication
                        │   │   │   ├── wallet.js             # Unified wallet
                        │   │   │   ├── easyfuel.js           # Fuel endpoints
                        │   │   │   ├── easytransact.js       # Payment endpoints
                        │   │   │   ├── greenwallet.js        # Green savings
                        │   │   │   ├── aibundles.js          # AI data routing
                        │   │   │   ├── mmp.js                # Merchant marketplace
                        │   │   │   └── safebet.js            # Crypto vault
                        │   │   ├── services/                 # Business logic
                        │   │   │   ├── ai-orchestrator.js    # Claude AI integration
                        │   │   │   ├── payfast.js            # PayFast integration
                        │   │   │   ├── valr.js               # VALR crypto
                        │   │   │   ├── smile-id.js           # KYC/FICA
                        │   │   │   └── purple-owl.js         # SoftyComp EFT
                        │   │   ├── jobs/
                        │   │   │   └── worker.js             # BullMQ background jobs
                        │   │   ├── config/
                        │   │   │   └── database.js           # PostgreSQL pool
                        │   │   ├── middleware/
                        │   │   │   └── auth.js               # JWT verification
                        │   │   └── index.js                  # Express server
                        │   ├── schema.sql                    # PostgreSQL schema
                        │   ├── package.json
                        │   └── README.md
                        │
                        ├── frontend/                         # React PWAs (Cloudflare Pages)
                        │   ├── moveeasy-hub/                 # Central dashboard + SSO
                        │   │   ├── src/
                        │   │   │   ├── App.tsx               # Ecosystem hub component
                        │   │   │   ├── main.tsx              # Entry point
                        │   │   │   ├── index.css             # Tailwind styles
                        │   │   │   ├── hooks/
                        │   │   │   │   └── useAuth.ts        # Authentication hook
                        │   │   │   └── services/
                        │   │   │       └── api.ts            # API client
                        │   │   ├── public/
                        │   │   │   ├── manifest.json         # PWA manifest
                        │   │   │   ├── sw.js                 # Service worker
                        │   │   │   ├── icon-192x192.png
                        │   │   │   └── icon-512x512.png
                        │   │   ├── package.json
                        │   │   ├── vite.config.ts
                        │   │   ├── tailwind.config.js
                        │   │   └── index.html
                        │   │
                        │   ├── easyfuel-app/                 # ⛽ Lock fuel prices
                        │   │   ├── src/
                        │   │   │   └── App.tsx               # EasyFuel component
                        │   │   └── (same structure as hub)
                        │   │
                        │   ├── easytransact-app/             # 💳 Cash out vouchers
                        │   ├── greenwallet-app/              # 🌿 Green savings
                        │   ├── aibundles-app/                # 🤖 Smart data
                        │   ├── merchantmarket-app/           # 🏪 B2B sourcing
                        │   └── safebet-app/                  # 🔒 Crypto vault
                        │
                        ├── docs/                             # Documentation
                        │   ├── EXECUTIVE_SUMMARY.md          # Overview
                        │   ├── PLATFORM_ARCHITECTURE.md      # System design
                        │   ├── BUILD_DEPLOY_GUIDE.md         # 15-phase guide
                        │   ├── DEVELOPER_QUICK_START.md      # Copy-paste commands
                        │   ├── RAILWAY_DEPLOYMENT.md         # Backend setup
                        │   ├── FPay_ROLLOUT_PLAN.md          # Investor plan (R2M, 32K users)
                        │   └── INSTALLATION_GUIDE.md         # iOS/Android/Desktop install
                        │
                        ├── infrastructure/                   # AWS/Terraform configs
                        │   ├── terraform-main.tf             # AWS af-south-1 setup
                        │   ├── rds-postgres.tf               # PostgreSQL RDS
                        │   ├── s3-kyc-docs.tf                # S3 bucket for KYC
                        │   ├── cloudflare-dns.tf             # DNS records
                        │   └── secrets.tfvars.example        # Secrets template
                        │
                        ├── .github/
                        │   └── workflows/
                        │       ├── deploy-hub.yml            # Deploy ecosystem hub
                        │       ├── deploy-easyfuel.yml       # Deploy EasyFuel
                        │       ├── deploy-easytransact.yml   # Deploy EasyTransact
                        │       └── deploy-backend.yml        # Deploy backend to Railway
                        │
                        ├── .gitignore                        # Git ignore rules
                        ├── README.md                         # This file
                        ├── ARCHITECTURE.md                   # Technical architecture
                        ├── CONTRIBUTING.md                   # Contribution guidelines
                        └── LICENSE                           # MIT License

                        ```

                        ---

                        ## 🔧 Technology Stack

                        ### Backend (Live on Railway)
                        - **Runtime**: Node.js 20
                        - **Framework**: Express.js
                        - **Database**: PostgreSQL (af-south-1)
                        - **Cache**: Redis + BullMQ
                        - **Auth**: Supabase JWT
                        - **Real-time**: Supabase Realtime
                        - **AI**: Claude API (Anthropic)
                        - **Payments**: PayFast, Ozow, Nedbank, VALR
                        - **KYC**: Smile ID
                        - **SMS**: Clickatell

                        ### Frontend (React PWAs)
                        - **Framework**: React 18 + Vite
                        - **Styling**: Tailwind CSS
                        - **State**: Zustand + React Query
                        - **HTTP**: Axios
                        - **Icons**: Lucide React
                        - **PWA**: Workbox (service workers)
                        - **Hosting**: Cloudflare Pages
                        - **CI/CD**: GitHub Actions

                        ---

                        ## 📱 How to Install Each App

                        ### iOS (iPhone/iPad)
                        ```
                        1. Open Safari
                        2. Go to easyfuel.moveeasy.co.za
                        3. Tap Share (↑) → "Add to Home Screen"
                        4. Name it "EasyFuel" → Tap "Add"
                        → Native-looking app on home screen
                        ```

                        ### Android (Phone/Tablet)
                        ```
                        1. Open Chrome
                        2. Go to easyfuel.moveeasy.co.za
                        3. Tap menu (⋮) → "Install app"
                        4. Tap "Install"
                        → App installed like Google Play
                        ```

                        ### Desktop (Windows/Mac/Linux)
                        ```
                        1. Open Chrome
                        2. Go to easyfuel.moveeasy.co.za
                        3. Click install icon (⬇+)
                        → Standalone desktop app
                        ```

                        ---

                        ## 🚀 Deployment

                        ### Backend (Railway)
                        - ✅ Already LIVE at `api.moveeasy.co.za`
                        - PostgreSQL + Redis running
                        - Auto-deployed from GitLab
                        - No local setup required

                        ### Frontend (Cloudflare Pages)
                        ```bash
                        # 1. Connect GitHub repo to Cloudflare Pages
                        # 2. Set build command: npm run build
                        # 3. Set build output: dist
                        # 4. Deploy!

                        # Each app auto-deploys on git push:
                        git push origin development
                        # → Cloudflare detects change
                        # → Builds + deploys automatically
                        ```

                        ### Custom Domains
                        ```bash
                        # In Cloudflare Pages dashboard:
                        # Settings → Custom domain → Add domain

                        # Add CNAME in your registrar:
                        easyfuel.moveeasy.co.za CNAME <cloudflare-url>

                        # Wait 5-10 min for DNS propagation
                        curl https://easyfuel.moveeasy.co.za/
                        ```

                        ---

                        ## 🔑 Environment Variables

                        ### Backend (.env)
                        ```env
                        NODE_ENV=production
                        PORT=3000
                        DATABASE_URL=postgresql://user:pass@host/moveeasy
                        REDIS_URL=redis://host:6379

                        JWT_SECRET=your-random-secret
                        ANTHROPIC_API_KEY=sk-ant-...
                        SUPABASE_URL=https://xxx.supabase.co
                        SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIs...

                        PAYFAST_MERCHANT_ID=...
                        OZOW_SITE_CODE=...
                        NEDBANK_MERCHANT_NUMBER=...
                        VALR_API_KEY=...
                        SMILE_ID_PARTNER_ID=...
                        ```

                        ### Frontend (.env.production)
                        ```env
                        VITE_API_URL=https://api.moveeasy.co.za/api/v1
                        VITE_SUPABASE_URL=https://xxx.supabase.co
                        VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIs...
                        ```

                        ---

                        ## 📊 Key Features

                        ### EasyFuel ⛽
                        - Lock fuel prices for 30 days
                        - FuelFlex BNPL (1 deposit = 3 tanks)
                        - QR vouchers at 500+ stations
                        - GreenPoints rewards

                        ### EasyTransact 💳
                        - Cash out 10+ voucher types
                        - Instant withdrawal via PayShap/EFT
                        - P2P money transfer
                        - Real-time balance updates

                        ### GreenWallet 🌿
                        - Auto-clip 0.1% per transaction
                        - Real-time environmental impact
                        - Stokvel group digitisation
                        - GreenPoints rewards

                        ### AI Data Bundles 🤖
                        - AI-optimized network routing
                        - All SA networks (Vodacom, MTN, Cell C, Telkom)
                        - Real-time pricing
                        - Usage tracking

                        ### Merchant Market 🏪
                        - ARIA AI supplier matching
                        - Real-time price comparison
                        - End-to-end trade facilitation
                        - B2B sourcing from Johannesburg to Guangzhou

                        ### SafeBet 🔒
                        - Locked USDC savings vault
                        - Auto-clip 7–10% of deposits
                        - 3-month principal + 12-month gains lock
                        - Inflation hedge for betting deposits

                        ---

                        ## 🔐 Security & Compliance

                        - ✅ **POPIA**: Data residency in af-south-1
                        - ✅ **FICA**: Smile ID KYC integration
                        - ✅ **PCI-DSS**: No card data stored (Nedbank/Ozow rails)
                        - ✅ **SSL/TLS**: All connections encrypted (Cloudflare)
                        - ✅ **JWT**: 24-hour token expiry
                        - ✅ **Rate Limiting**: 100 requests/15 min per IP
                        - ✅ **Input Validation**: All API inputs sanitized

                        ---

                        ## 📈 Performance Targets

                        - **Lighthouse Score**: ≥ 90
                        - **Page Load Time**: < 1 second
                        - **First Contentful Paint**: < 500ms
                        - **Offline Capability**: Full (service workers)
                        - **Real-time Latency**: < 100ms
                        - **Uptime**: 99.9%

                        ---

                        ## 🧪 Testing

                        ```bash
                        # Unit tests
                        npm run test

                        # Type checking
                        npm run type-check

                        # Build verification
                        npm run build

                        # Lighthouse performance
                        npm run lighthouse

                        # Local development
                        npm run dev
                        ```

                        ---

                        ## 📚 Documentation

                        | Document | Purpose |
                        |----------|---------|
                        | `docs/EXECUTIVE_SUMMARY.md` | Platform overview |
                        | `docs/PLATFORM_ARCHITSystem design |
                        | `docs/BUILD_DEPLOY_GUIDE.md` |Step-by-step build (15 phases) |
                        | `docs/DEVELOPER_QUICK_START.md` | Developer commands |
                        | `docs/RAILWAY_DEPLOYMENT.md` | Backend setup |
                        | `docs/FPay_ROLLOUT_PLAN.md` | Investor plan (R2M) |
                        | `docs/INSTALLATION_GUIDE.md` | iOS/Android/Desktop install |

                        ---

                        ## 🤝 Contributing

                        1. Create a feature branch: `git checkout -b feature/your-feature`
                        2. Commit changes: `git commit -m "feat: your feature"`
                        3. Push to GitHub: `git push origin feature/your-feature`
                        4. Open a Pull Request
                        5. Team reviews + merges

                        ---

                        ## 📞 Support

                        - **Issues**: GitHub Issues → report bugs
                        - **Discussions**: GitHub Discussions → ask questions
                        - **Documentation**: See `/docs` folder
                        - **Email**: support@moveeasy.co.za

                        ---

                        ## 📄 License

                        MIT License — See `LICENSE` file

                        ---

                        ## 🎯 Next Steps

                        1. **Read** `docs/EXECUTIVE_SUMMARY.md` (5 min)
                        2. **Follow** `docs/BUILD_DEPLOY_GUIDE.md` (step-by-step)
                        3. **Deploy** to Cloudflare Pages (auto via GitHub)
                        4. **Test** on iOS/Android/Desktop
                        5. **Go live** (24 hours from start)

                        ---

                        ## 🚀 Status

                        | Component | Status | URL |
                        |-----------|--------|-----|
                        | Backend API | ✅ Live | api.moveeasy.co.za |
                        | Ecosystem Hub | ⏳ Ready to deploy | moveeasy.co.za |
                        | EasyFuel | ⏳ Ready to deploy | easyfuel.moveeasy.co.za |
                        | EasyTransact | ⏳ Ready to deploy | easytransact.moveeasy.co.za |
                        | GreenWallet | ⏳ Ready to deploy | greenwallet.moveeasy.co.za |
                        | AI Bundles | ⏳ Ready to deploy | aibundles.moveeasy.co.za |
                        | Merchant Market | ⏳ Ready to deploy | merchantmarket.moveeasy.co.za |
                        | SafeBet | ⏳ Ready to deploy | safebet.moveeasy.co.za |

                        ---

                        **Built with ❤️ for South Africa. Powered by AI. Ready to scale.**

                        **Start building. Deploy in 24 hours. 🚀**
