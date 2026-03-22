# CryptoAi

Build a complete production-ready full-stack SaaS platform called “ChainPilot AI” for AI-assisted crypto analytics and trading automation.

Important product rules:
- This is a real utility platform, not a scam token site.
- Do not use guaranteed profit, fixed ROI, or risk-free income language.
- Use wording like:
  - AI-assisted analytics
  - trading automation tools
  - market intelligence platform
  - portfolio insights
  - on-chain intelligence

Primary goal:
Create a scalable MVP with production-ready architecture, clean code, working UI flows, demo/mock data where needed, and deployment readiness.

==================================================
1. TECH STACK
==================================================

Frontend:
- Next.js (latest stable, App Router)
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- lucide-react
- recharts
- modern premium dark crypto UI
- fully responsive mobile-first layout

Backend:
- Node.js
- Express.js or NestJS (prefer Express if faster to scaffold)
- TypeScript
- PostgreSQL
- Prisma ORM
- Redis for caching, jobs, and queues
- REST API
- JWT auth with refresh tokens
- email verification
- password reset
- optional 2FA
- role-based access control

Deployment targets:
- Frontend: Vercel
- Backend: Railway
- Database: PostgreSQL
- Redis: Railway or compatible provider
- Local development: Docker Compose

==================================================
2. CORE MODULES
==================================================

Build these modules:

1. AI trading bots
2. Signal platform
3. On-chain analytics AI
4. Wallet tracker
5. Portfolio manager
6. Internal token swap page with USDT <-> platform token only
7. Subscription system with monthly plans payable by USDT or platform token
8. Admin panel with full control
9. Secure user authentication and wallet connection

==================================================
3. PUBLIC WEBSITE PAGES
==================================================

Create these public pages:
- Home
- Features
- Pricing
- Token Utility
- Roadmap
- FAQ
- Blog
- Contact
- Login
- Register

Home page should include:
- hero section
- CTA buttons
- feature highlights
- pricing preview
- token utility section
- security/trust section
- FAQ preview
- footer with links and social icons

==================================================
4. USER DASHBOARD
==================================================

Create protected dashboard pages for logged-in users:

- Dashboard overview
- Trading bots
- Signals
- On-chain analytics
- Wallet tracker
- Portfolio manager
- Swap page
- Subscription page
- Billing history
- Notifications
- Profile/settings
- Security settings
- Support tickets

Dashboard overview widgets:
- total balance
- portfolio summary
- latest signals
- active bots
- wallet alerts
- subscription plan/status
- recent swaps
- recent activity
- notifications

==================================================
5. MODULE DETAILS
==================================================

A. AI Trading Bots
- create bot
- edit bot
- start bot
- stop bot
- bot list
- performance history
- strategy selection
- risk settings

Supported bot strategies in MVP:
- spot bot
- DCA bot
- grid bot
- trend-following bot

Bot fields:
- name
- exchange name
- pair
- strategy type
- capital allocation
- risk level
- stop loss
- take profit
- status
- created date
- updated date

Important:
- For MVP, use mock/demo trading execution only
- Do not connect real live trading by default
- Include disclaimer that live automation is disabled in MVP

B. Signal Platform
- free and premium signals
- signal list
- signal detail view
- filters by category and status
- admin CRUD for signals

Signal fields:
- pair
- side (long/short)
- entry price
- stop loss
- take profit targets
- confidence score
- category
- visibility (free/premium)
- status
- created at

C. On-Chain Analytics AI
- token scanner page
- wallet intelligence page
- smart money tracker page
- whale alert page
- liquidity movement page
- AI insight summaries

Important:
- use mock/demo data in MVP
- create clean service architecture for future real API integration
- structure code so external providers can be plugged in later

D. Wallet Tracker
- add wallet
- remove wallet
- label wallet
- assign chain
- notes field
- watchlist
- recent activity
- alert feed

Chains:
- Ethereum
- BNB Chain
- Polygon
- Arbitrum
- Base
- Solana-ready structure if possible

E. Portfolio Manager
- show portfolio summary
- asset allocation chart
- holdings table
- pnl summary
- value over time chart
- import from tracked wallets or manual assets
- export history ready structure

Portfolio asset fields:
- symbol
- quantity
- average buy price
- current price
- market value
- pnl amount
- pnl percent

F. Internal Swap Page
- swap USDT <-> platform token only
- admin-defined fixed conversion rate in MVP
- fees configurable by admin
- min and max limits configurable by admin
- swap history page
- transaction status tracking

Swap fields:
- from asset
- to asset
- amount
- fee
- conversion rate
- total received
- status
- created at

Important:
- no external DEX integration in MVP
- internal ledger only

G. Subscription System
Plans:
- Free
- Pro
- Elite

Features:
- monthly billing
- pay with USDT
- pay with platform token
- token payment discount option
- renewal status
- start date
- end date
- expired/active/cancelled states
- feature gating by plan

Billing pages:
- current plan
- upgrade/downgrade
- billing history
- invoices/records
- renewal info

==================================================
6. ADMIN PANEL
==================================================

Create a complete admin panel with these sections:

- admin dashboard
- users
- plans
- subscriptions
- payments
- deposits
- withdrawals
- signals
- bots
- wallet tracking controls
- swap settings
- fee settings
- notification management
- support tickets
- blog/CMS
- roles and permissions
- platform settings
- security logs
- audit logs

Admin dashboard should show:
- total users
- active subscriptions
- monthly revenue
- recent swaps
- recent deposits
- recent withdrawals
- recent support tickets
- signal usage
- top plans
- system alerts

==================================================
7. AUTHENTICATION & SECURITY
==================================================

Implement:
- register
- login
- logout
- refresh token flow
- forgot password
- reset password
- email verification
- role-based access control
- optional 2FA structure
- wallet signature verification structure
- session/device management
- audit logging
- admin action logging
- rate limiting
- secure password hashing
- encrypted env secrets
- protected routes
- middleware-based authorization

Roles:
- user
- pro
- elite
- staff_admin
- admin
- super_admin

==================================================
8. DATABASE DESIGN
==================================================

Create Prisma schema for these models:

- User
- Profile
- Role
- Permission
- UserRole
- SubscriptionPlan
- Subscription
- Wallet
- WalletTracking
- Portfolio
- PortfolioAsset
- BotConfig
- BotRun
- BotTrade
- Signal
- TokenSwap
- Transaction
- Deposit
- Withdrawal
- Notification
- SupportTicket
- BlogPost
- AdminLog
- Setting
- SessionDevice

Include:
- proper relations
- enums
- timestamps
- indexes
- status fields
- seed-friendly structure

==================================================
9. API ROUTES
==================================================

Generate REST API routes grouped like this:

/api/auth
- register
- login
- logout
- refresh
- verify-email
- forgot-password
- reset-password

/api/users
- profile
- update profile
- security settings

/api/subscriptions
- list plans
- subscribe
- billing history
- current subscription

/api/signals
- list
- details
- premium filter

/api/bots
- list
- create
- update
- start
- stop
- delete

/api/wallets
- add wallet
- remove wallet
- list wallets
- wallet activity
- wallet alerts

/api/portfolio
- summary
- assets
- add asset
- update asset
- remove asset

/api/swaps
- quote
- create swap
- list swaps
- swap settings

/api/notifications
- list
- mark read

/api/support
- create ticket
- list tickets
- reply

/api/admin
- dashboard
- users
- plans
- subscriptions
- signals
- bots
- swaps
- settings
- blog
- audit logs
- roles and permissions

==================================================
10. UI / DESIGN REQUIREMENTS
==================================================

Design style:
- premium dark AI + crypto theme
- glassmorphism cards
- neon accent highlights
- clean spacing
- modern SaaS dashboard layout
- animated charts where appropriate
- responsive sidebars and mobile nav
- polished admin panel
- professional typography
- reusable components

Do not leave blank pages.
Every navigation item must render a working page with realistic mock/demo data if live integration is not yet implemented.

==================================================
11. DEMO / SEED DATA
==================================================

Generate seed/demo data including:
- 1 super admin
- 1 admin
- 3 sample users
- 3 subscription plans
- 10 sample signals
- 5 tracked wallets
- 10 portfolio assets
- 10 swap records
- sample notifications
- sample support tickets
- dashboard statistics

==================================================
12. PROJECT STRUCTURE
==================================================

Generate full folder structure like:

/frontend
  /app
  /components
  /lib
  /hooks
  /types
  /services

/backend
  /src
    /modules
    /routes
    /controllers
    /services
    /middlewares
    /utils
    /config
    /jobs
    /prisma
  /prisma

/docs

Root files:
- docker-compose.yml
- .env.example
- README.md

==================================================
13. DEVOPS / SETUP
==================================================

Also generate:
- Dockerfiles
- docker-compose.yml
- .env.example
- Prisma setup
- database migration commands
- seed scripts
- Railway-ready backend config
- Vercel-ready frontend config
- GitHub setup guide
- Vercel setup guide
- Railway setup guide
- local development instructions

==================================================
14. OUTPUT REQUIREMENTS
==================================================

Output in this order:

1. Project architecture summary
2. Folder structure
3. Prisma schema
4. Backend code
5. Frontend code
6. Admin panel code
7. Seed scripts
8. Docker files
9. .env.example
10. README with local dev instructions
11. GitHub setup guide
12. Vercel + Railway deployment guide

==================================================
15. IMPLEMENTATION RULES
==================================================

- Build MVP first but keep architecture scalable
- Use mock/demo data for bots and on-chain analytics
- Keep the project runnable locally
- Prefer clean reusable components
- Prefer production-style patterns over quick hacks
- Use TypeScript where possible
- Keep code organized and documented
- No fake ROI language
- No broken links or empty screens
- All key flows should be testable

Start by scaffolding the full project structure, Prisma schema, environment file, Docker config, and README. Then implement backend modules and frontend pages in phases while keeping the app runnable.
