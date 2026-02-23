# TrendForge AI

**Forge Trends. Create Impact.**

A production-ready SaaS platform for AI-powered viral content generation. Built with Node.js, Express, MongoDB, Stripe, and OpenAI.

![TrendForge AI](https://img.shields.io/badge/TrendForge-AI-purple)
![Node.js](https://img.shields.io/badge/Node.js-18+-green)
![License](https://img.shields.io/badge/License-MIT-blue)

## Features

- **AI Content Generation** - Generate viral scripts, captions, and hashtags using OpenAI GPT-4
- **Credit System** - Monthly credit allocation based on subscription tier
- **Stripe Billing** - Complete subscription management with checkout and customer portal
- **Affiliate System** - 20% recurring commission for referrals
- **Admin Panel** - Full user management, revenue analytics, and system controls
- **JWT Authentication** - Secure user authentication with role-based access
- **Modern UI** - Dark futuristic design with purple/blue neon gradients

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT with bcrypt password hashing
- **Payments**: Stripe (Subscriptions, Checkout, Customer Portal, Webhooks)
- **AI**: OpenAI GPT-4 API
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Security**: Helmet, CORS, Rate Limiting

## Project Structure

```
trendforge-ai/
├── server.js                 # Main server entry point
├── package.json              # Dependencies and scripts
├── .env.example              # Environment variables template
├── README.md                 # This file
│
├── /models                   # MongoDB models
│   ├── User.js              # User model with credits, plan, subscription
│   ├── Affiliate.js         # Affiliate tracking and commissions
│   └── Transaction.js       # Payment and commission transactions
│
├── /middleware              # Express middleware
│   └── auth.js              # JWT authentication & authorization
│
├── /routes                  # API routes
│   ├── auth.js              # Register, login, password reset
│   ├── generate.js          # AI content generation endpoints
│   ├── stripe.js            # Stripe checkout, billing, webhooks
│   ├── affiliate.js         # Affiliate dashboard and stats
│   └── admin.js             # Admin panel endpoints
│
└── /public                  # Frontend files
    ├── index.html           # Landing page
    ├── dashboard.html       # User dashboard
    ├── admin.html           # Admin panel
    └── style.css            # Stylesheet
```

## Quick Start

### Prerequisites

- Node.js 18+ 
- MongoDB database (local or Atlas)
- Stripe account
- OpenAI API key

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd trendforge-ai
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your credentials
```

4. **Configure environment variables**

```env
# Server
PORT=3000
NODE_ENV=development

# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/trendforge-ai

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRE=7d

# OpenAI
OPENAI_API_KEY=sk-your-openai-api-key

# Stripe
STRIPE_SECRET_KEY=sk_test_your-stripe-secret-key
STRIPE_PUBLISHABLE_KEY=pk_test_your-stripe-publishable-key
STRIPE_WEBHOOK_SECRET=whsec_your-webhook-secret

# Frontend URL
FRONTEND_URL=http://localhost:3000

# Admin
ADMIN_EMAIL=admin@trendforge.ai
ADMIN_PASSWORD=secure-admin-password
```

5. **Set up Stripe Products and Prices**

Create these products in your Stripe Dashboard:

| Plan | Price ID | Monthly Price | Credits |
|------|----------|---------------|---------|
| Pro | `price_pro_monthly` | $19 | 200 |
| Prime | `price_prime_monthly` | $49 | 600 |
| Premium | `price_premium_monthly` | $99 | Unlimited |

Update the price IDs in your `.env` file or in `routes/stripe.js`.

6. **Start the server**
```bash
npm start
# or for development with auto-reload
npm run dev
```

7. **Access the application**
- Landing Page: http://localhost:3000
- Dashboard: http://localhost:3000/dashboard.html
- Admin Panel: http://localhost:3000/admin.html

Default admin credentials:
- Email: `admin@trendforge.ai` (or your ADMIN_EMAIL)
- Password: Your ADMIN_PASSWORD

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/update-password` - Update password

### Content Generation
- `POST /api/generate` - Generate AI content (requires auth)
- `POST /api/generate/rewrite` - Rewrite existing content
- `POST /api/generate/hashtags` - Generate hashtags only

### Stripe Billing
- `GET /api/stripe/config` - Get Stripe publishable key
- `POST /api/stripe/create-checkout` - Create checkout session
- `POST /api/stripe/create-portal` - Create customer portal
- `POST /api/stripe/cancel` - Cancel subscription
- `POST /api/stripe/reactivate` - Reactivate subscription
- `GET /api/stripe/subscription` - Get subscription details
- `GET /api/stripe/invoices` - Get invoice history
- `POST /api/stripe/webhook` - Stripe webhook handler

### Affiliate
- `GET /api/affiliate` - Get affiliate dashboard data
- `GET /api/affiliate/stats` - Get affiliate stats
- `GET /api/affiliate/referrals` - Get referral list
- `GET /api/affiliate/earnings` - Get earnings history
- `POST /api/affiliate/request-payout` - Request payout
- `PUT /api/affiliate/payout-method` - Update payout method
- `GET /api/affiliate/leaderboard` - Get affiliate leaderboard

### Admin
- `GET /api/admin/dashboard` - Get dashboard stats
- `GET /api/admin/users` - Get all users
- `GET /api/admin/users/:id` - Get user details
- `PUT /api/admin/users/:id/credits` - Adjust user credits
- `PUT /api/admin/users/:id/ban` - Ban/unban user
- `PUT /api/admin/users/:id/plan` - Change user plan
- `GET /api/admin/transactions` - Get all transactions
- `GET /api/admin/revenue` - Get revenue analytics
- `GET /api/admin/affiliates` - Get all affiliates
- `POST /api/admin/reset-monthly-credits` - Reset all credits

## Deployment

### Railway

1. Create a new project on [Railway](https://railway.app)
2. Connect your GitHub repository
3. Add environment variables in Railway dashboard
4. Deploy automatically

```bash
# Railway CLI (optional)
npm install -g @railway/cli
railway login
railway init
railway up
```

### Render

1. Create a new Web Service on [Render](https://render.com)
2. Connect your GitHub repository
3. Configure:
   - Build Command: `npm install`
   - Start Command: `npm start`
4. Add environment variables
5. Deploy

### Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel --prod
```

Note: For Vercel, you may need to use serverless functions or configure as a standard Node.js app.

### General Deployment Checklist

- [ ] Set `NODE_ENV=production`
- [ ] Use strong `JWT_SECRET`
- [ ] Configure Stripe webhook endpoint URL
- [ ] Set up MongoDB Atlas for production
- [ ] Enable Stripe live mode keys
- [ ] Configure custom domain
- [ ] Set up SSL/HTTPS
- [ ] Configure CORS for production domain

## Stripe Webhook Setup

1. Go to Stripe Dashboard → Developers → Webhooks
2. Add endpoint: `https://yourdomain.com/api/stripe/webhook`
3. Select events:
   - `checkout.session.completed`
   - `invoice.paid`
   - `invoice.payment_failed`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
4. Copy the webhook signing secret to your `.env` file

## Credit System

| Plan | Monthly Credits | Price |
|------|-----------------|-------|
| Free | 10 | $0 |
| Pro | 200 | $19/month |
| Prime | 600 | $49/month |
| Premium | Unlimited | $99/month |

Credits reset automatically on the 1st of each month via cron job.

## Affiliate Program

- **Commission**: 20% recurring on all referral payments
- **Tracking**: Automatic via unique affiliate code
- **Payout**: Minimum $50 threshold
- **Dashboard**: Real-time stats and earnings tracking

## Security Features

- Password hashing with bcrypt (12 rounds)
- JWT authentication with expiration
- Rate limiting on auth routes
- Helmet.js security headers
- CORS protection
- Input validation with express-validator
- Account lockout after failed login attempts
- Webhook signature verification

## Environment Variables Reference

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Server port | No (default: 3000) |
| `NODE_ENV` | Environment mode | No |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | JWT signing secret | Yes |
| `JWT_EXPIRE` | JWT expiration | No (default: 7d) |
| `OPENAI_API_KEY` | OpenAI API key | Yes |
| `STRIPE_SECRET_KEY` | Stripe secret key | Yes |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | Yes |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret | Yes |
| `STRIPE_PRO_PRICE_ID` | Stripe price ID for Pro | Yes |
| `STRIPE_PRIME_PRICE_ID` | Stripe price ID for Prime | Yes |
| `STRIPE_PREMIUM_PRICE_ID` | Stripe price ID for Premium | Yes |
| `FRONTEND_URL` | Frontend URL for redirects | Yes |
| `ADMIN_EMAIL` | Default admin email | No |
| `ADMIN_PASSWORD` | Default admin password | No |
| `AFFILIATE_COMMISSION_PERCENTAGE` | Commission rate | No (default: 20) |

## License

MIT License - see LICENSE file for details

## Support

For support, email support@trendforge.ai or open an issue on GitHub.

---

Built with ❤️ by TrendForge AI Team
