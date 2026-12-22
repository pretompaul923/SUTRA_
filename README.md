SUTRA — Tradition, Reimagined

Luxury Bangladeshi Fashion, AI Virtual Try-On, Tri-Party Live Shipments & Atlassian Jira Operations Platform

SUTRA blends authentic Bangladeshi handloom craftsmanship — Dhakai Jamdani, Mirpur Katan, Tangail Muslin, Zardozi Anarkali, Nakshi Kantha Kurti, Royal Panjabi, Comilla Khadi, and Couture Gowns — with modern commerce technology: AI Virtual Try-On (Solo & Duo/Couple), a bilingual live-inventory AI Stylist (English / বাংলা), 64-district Bangladesh checkout, real-time tri-party shipment logistics, and an Atlassian Jira Cloud / Forge operations bridge.

Table of Contents

Key Features

Curated 10-Piece Collection (USD Pricing)

Project Structure

Quick Start (Local Development)

Production Build

Atlassian Jira Cloud API Setup (Vercel)

API Proxy Endpoints (/api/atlassian)

Environment Variables (.env.example)

Optional Full-Stack Backend & Forge Companion

Security Notes

Troubleshooting

Key Features

1. Luxury Storefront & Localization

Dual Themes: Switch instantaneously between Obsidian Dark and Warm Muslin Light with Cormorant Garamond editorial headings and Plus Jakarta Sans UI typography.

Full Bilingual Support (EN / বাংলা): One-click language toggle in the header and mobile drawer updates navigation, hero copy, product names/origins/fabrics/descriptions, modals, shipments, Jira statuses, and the AI Stylist.

USD ($) Pricing: All prices and shipping rates convert cleanly from BDT at 1 USD = ৳120 (configured via BDT_PER_USD).

Live Filtering: Filter by category (Saree, Salwar & Three-Piece, Kurti, Panjabi, Shirts & Couture), occasion (Bridal, Festive, Editorial, Heritage), and keyword/SKU search.

Wishlist, Detail Modal & Bag: Persistent localStorage wishlist and shopping bag with size selection, live stock badges, and quantity controls.

2. Security-First Authentication (Zero Demo Accounts)

Clean Auth UI: Obsidian-plum centered card with Sign In, Create Account, Forgot Password, and always-visible Sign In and Sign Out controls across mobile, tablet, and desktop headers.

No Pre-Seeded Demo Accounts: Patrons register and authenticate strictly with their own credentials (optional guest browsing stays available).

3-Step Google / Gmail Sign-In Flow: Self-contained modal (no blocked browser popups) guiding through:

Gmail address, full name, and role (buyer, seller, admin)

Password verification (hashed client-side via Web Crypto SHA-256 with fallback)

Mandatory 6-digit 2FA verification with countdown timer, resend, paste support, and simulated top-right delivery banner

2FA Security Vault: Signed-in users can view their Base32 setup key and live rotating 6-digit TOTP preview from the account menu or My Account view.

3. AI Virtual Try-On Studio

Solo & Duo / Couple Modes: Preview individual couture draping or paired couple looks.

Model Presets & Local Upload: Choose from curated vertical portrait model presets (object-[center_20%] framing with safe fallback) or upload your own photo (handled strictly in browser RAM).

Engine Selector & Compositor: Supports FASHN AI tryon-v1.6 and Replicate IDM-VTON selections with a CORS-safe HTML5 Canvas preview compositor and an interactive Before / After split slider plus fit/harmony verdict in EN/বাংলা.

4. Bilingual SUTRA AI Stylist

Floating Concierge Drawer: Grounded directly on live catalogue, stock, bag, delivery, shipment, and Jira data.

EN / বাংলা / Banglish NLU: Accurately handles SKU lookups (STR-001–STR-010), budget queries (e.g., "saree under $200", "$200 এর নিচে শাড়ি"), cheapest/most expensive/low-stock queries, 64-district delivery rates, payment methods, return policies, shipment delays, and Jira status—while politely redirecting off-topic questions.

Optional Live Gemini Key: Enter a GEMINI_API_KEY inside the drawer's key icon (kept strictly in RAM for the current session) to enhance replies with gemini-2.0-flash, automatically falling back to the built-in deterministic NLU if omitted or unavailable.

5. 64-District Bangladesh Checkout

Full Coverage: All 64 districts grouped with dynamic shipping tiers:

Dhaka Metro: $0.67 (৳80)

Greater Dhaka Suburbs (Gazipur, Narayanganj, Munshiganj, Manikganj, Narsingdi): $1.00 (৳120)

Nationwide (All Other Districts): $1.25 (৳150)

Orders $125.00+ (৳15,000+): Complimentary

Payment Gateways: COD (Cash on Delivery), bKash, Nagad, and SSLCommerz.

Atomic Checkout Sync: Placing an order automatically deducts product stock, logs an order, dispatches a live shipment, and creates a tracking ticket in the Jira Ops feed.

6. Tri-Party Live Shipments & Reverse Logistics

Shared Role Views: Switch cleanly between Buyer, Seller, and Admin perspectives with cross-tab synchronization via browser storage events.

6-Stage Lifecycle: Order Confirmed → Artisan QC → Dispatched → In Transit Hub → Out for Delivery → Delivered.

Interactive Bangladesh SVG Route Map: Plots live forward routes (gold), Reach Down / Delay Alerts (rose), and Buyer → Seller Return Pickups (violet) with bilingual city labels.

Audit Feed: Chronological log recording every creation, stage advance, Reach Down flag, return pickup, and Jira sync event.

7. Atlassian Jira Cloud & Forge Ops Hub

Dual Modes: Toggle between Local Simulation (instant offline testing) and Vercel Proxy (/api/atlassian) for live Jira Cloud REST API v3 sync.

Live Operations: Sync tickets (GET), create shipment/delay/return/low-stock tasks (POST with ADF v1 descriptions), transition workflow statuses (To Do → In Progress → Resolved via PATCH with rollback on error), and adjust SKU stock with automatic low-stock alerts (≤ 2 units).

Curated 10-Piece Collection (USD Pricing)

SKU

Name

Category

Occasion

Origin

Price (USD)

STR-001

Royal Midnight Dhakai Jamdani

Saree

Editorial

Rupganj, Narayanganj

$237.50

STR-002

Crimson Bridal Mirpur Katan

Saree

Bridal

Mirpur Benarashi Palli, Dhaka

$350.00

STR-003

Moonlit Ivory Tangail Jamdani Muslin

Saree

Heritage

Pathrail, Tangail

$179.17

STR-004

Emerald Zardozi Anarkali

Salwar & Three-Piece

Bridal

Banani Atelier, Dhaka

$200.00

STR-005

Champagne Tissue Three-Piece

Salwar & Three-Piece

Festive

Gulshan Couture House, Dhaka

$137.50

STR-006

Indigo Nakshi Kantha Kurti

Kurti

Heritage

Jashore & Mymensingh

$48.33

STR-007

Nawab Obsidian Velvet Panjabi

Panjabi

Bridal

Old Dhaka Atelier

$120.83

STR-008

Ivory Rajshahi Silk Panjabi

Panjabi

Festive

Rajshahi Silk City

$98.33

STR-009

Terracotta Comilla Khadi Shirt

Shirts & Couture

Heritage

Chandina, Cumilla

$35.00

STR-010

Amethyst Draped Muslin Gown

Shirts & Couture

Editorial

Dhanmondi Studio, Dhaka

$260.00

(Pricing converts from base BDT values using BDT_PER_USD = 120 inside src/App.jsx.)

Project Structure

SUTRA/
├── api/
│   └── atlassian.ts         # Vercel serverless proxy for Jira Cloud REST API v3
├── src/
│   ├── App.jsx              # Complete SUTRA React 19 application
│   ├── index.css            # Tailwind CSS v4 entry & base typography
│   └── main.jsx             # React root mount
├── .env.example             # Safe environment variable template (no secrets)
├── .gitignore               # Excludes node_modules, dist, .env, .vercel
├── index.html               # Entry HTML with Google Fonts & responsive viewport
├── package.json             # Dependencies & npm scripts
├── README.md                # Project documentation
├── tsconfig.json            # TypeScript config (JSX + serverless API)
├── vercel.json              # Vercel SPA fallback & /api/* rewrite rules
└── vite.config.ts           # Vite 6 + React + Tailwind v4 configuration


Quick Start (Local Development)

Prerequisites

Node.js 18+ (recommended 20+ or 22+)

npm 9+

Installation & Run

# 1. Unzip or clone the project
unzip SUTRA-Project.zip
cd SUTRA

# 2. Install dependencies
npm install

# 3. Copy environment template (optional for local simulation)
cp .env.example .env

# 4. Start the Vite development server
npm run dev


Open http://localhost:5173 in your browser. All storefront, Try-On, Bilingual Stylist, Checkout, Tri-Party Shipment, and Local Jira Simulation features work immediately without external API keys.

Production Build

# Build optimized production bundle to dist/
npm run build

# Preview production build locally on port 4173
npm run preview


Atlassian Jira Cloud API Setup (Vercel)

To connect live Jira Cloud issues without exposing your API token in browser code or hitting CORS restrictions:

Create / Rotate Your API Token at Atlassian API Tokens.

Add Environment Variables in Vercel Dashboard → Project Settings → Environment Variables:

Variable

Example

Description

ATLASSIAN_DOMAIN

your-site.atlassian.net

Jira Cloud domain (without https:// or trailing /)

ATLASSIAN_EMAIL

you@domain.com

Email associated with the Atlassian account

ATLASSIAN_API_TOKEN

<rotated-token>

Secret API token (server-only)

JIRA_DEFAULT_PROJECT_KEY

STR

Target Jira project key

Verify vercel.json Rewrites (ensures /api/* routes are not overridden by the SPA fallback):

{
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/api/$1" },
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}


Deploy to Vercel and open /api/atlassian in your browser to confirm live JSON results.

Inside the app's Atlassian Jira Ops tab, switch mode to Vercel Proxy (/api/atlassian) and click Test & Sync Live Jira.

API Proxy Endpoints (/api/atlassian)

Method

Purpose

Request Body / Query

GET

Fetch latest Jira issues via /rest/api/3/search/jql

?projectKey=STR

POST

Create a new Jira Task with ADF v1 description

{ "summary": "...", "description": "...", "priority": "High", "labels": ["sutra-shipment"], "projectKey": "STR" }

PATCH

Transition an issue status

{ "issueKey": "STR-101", "targetStatus": "In Progress" }

OPTIONS

CORS preflight handler

—

Environment Variables (.env.example)

# Atlassian Jira Cloud REST API v3 Proxy (Server-Only)
ATLASSIAN_DOMAIN=your-site.atlassian.net
ATLASSIAN_EMAIL=you@example.com
ATLASSIAN_API_TOKEN=replace-with-your-rotated-atlassian-api-token
JIRA_DEFAULT_PROJECT_KEY=STR

# Optional AI Shopping Assistant LLM Enhancement (Server or RAM session)
GEMINI_API_KEY=

# Optional Dedicated Virtual Try-On Providers (Server-Only)
VTON_PROVIDER=fashn
FASHN_API_KEY=
REPLICATE_API_TOKEN=

# Optional Supabase Authentication & Database
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=


Optional Full-Stack Backend & Forge Companion

When pairing this frontend bundle with the extended SUTRA repository workspace:

Express & Supabase Backend: Configure VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, and payment gateway credentials (SSLCOMMERZ_*, BKASH_*, NAGAD_*). Apply supabase/migrations/001_sutra_schema_and_rls.sql in Supabase and register <VITE_SUPABASE_URL>/auth/v1/callback in Google Cloud Console for native OAuth.

Atlassian Forge Companion (forge-sutra-merchant-intelligence/): Provides Jira Project Page, Global Page, and Web Trigger modules (nodejs22.x). Deploy via forge login, forge register, forge lint, forge deploy, and forge install --product jira.

Security Notes

Never hardcode API tokens or secrets in src/, index.html, or any VITE_* variable — anything bundled into frontend code is publicly visible.

Never commit .env to GitHub; verify .env and .env.local remain listed in .gitignore.

Rotate any token shared in chat or logs immediately in Atlassian Account Security and update it solely in Vercel Environment Variables.

Client-side OTP & Local Storage Auth: The standalone SPA bundle simulates 2FA code delivery via a top-right banner and stores local test accounts in localStorage with SHA-256 hashes. For real production user authentication and TOTP/SMS delivery, connect a server backend (e.g., Supabase Auth with MFA enabled).

Troubleshooting

Issue

Fix

Missing ATLASSIAN_DOMAIN, ATLASSIAN_EMAIL, or ATLASSIAN_API_TOKEN

Add all three keys in Vercel → Settings → Environment Variables and trigger a Redeploy.

Objects are not valid as a React child in a CDN preview

Ensure react, react-dom, and lucide-react resolve to the same major React version. Running locally via npm run dev uses matching React 19 packages and avoids this mismatch.

Images fail to load offline

ProductPhoto and ModelPhoto automatically retry fallback URLs and show styled luxury placeholders if the network is unavailable.

Jira PATCH status transition reverts

Confirm the targetStatus name (To Do, In Progress, Resolved) matches a valid transition in your Jira project workflow.

Want to reset local demo shipments / cart / accounts

Open browser DevTools → Application → Local Storage and clear keys starting with sutra_.
