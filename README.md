# FinAI — AI-Powered Personal Finance Analysis Platform

[![Live Demo](https://img.shields.io/badge/Live%20Demo-finai--mits.vercel.app-6366f1?style=flat-square&logo=vercel)](https://finai-mits.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-vishanurag%2FfinAI-181717?style=flat-square&logo=github)](https://github.com/vishanurag/finai)
[![Next.js](https://img.shields.io/badge/Next.js-14.2-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?style=flat-square&logo=postgresql)](https://supabase.com/)
[![Prisma](https://img.shields.io/badge/Prisma-5.22-2D3748?style=flat-square&logo=prisma)](https://www.prisma.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?style=flat-square&logo=openai)](https://platform.openai.com/)

**FinAI** is a full-stack, AI-powered personal finance analysis platform that converts unstructured Indian bank statement PDFs into structured transactions, interactive visualizations, payment-medium breakdowns, and actionable expense-reduction insights.

> **Live Application:** [https://finai-mits.vercel.app/](https://finai-mits.vercel.app/)  
> **Source Code:** [https://github.com/vishanurag/finai](https://github.com/vishanurag/finai)  
> **Academic Context:** Minor Project Report (B.Tech CSE, Jan–May 2026) — **Madhav Institute of Technology and Science (MITS), Gwalior**

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement & Existing Gaps](#problem-statement--existing-gaps)
- [Scope](#scope)
- [Who Benefits / Profits from FinAI](#who-benefits--profits-from-finai)
- [Use Cases](#use-cases)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [How It Works (PDF → AI → Dashboard Pipeline)](#how-it-works-pdf--ai--dashboard-pipeline)
- [Database Design (PostgreSQL + Prisma)](#database-design-postgresql--prisma)
- [Technology Stack](#technology-stack)
- [API Endpoints](#api-endpoints)
- [Engineering Trade-offs & Design Decisions](#engineering-trade-offs--design-decisions)
- [Known Limitations & Roadmap](#known-limitations--roadmap)
- [Performance Comparison](#performance-comparison)
- [Project Structure](#project-structure)
- [Getting Started (Local Setup)](#getting-started-local-setup)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Authors & Supervision](#authors--supervision)
- [References](#references)

---

## Overview

In the digital era, most financial activity happens across online banking, UPI, cards, and wallets. Yet analyzing personal finances remains difficult because bank statements are complex, unstructured PDFs filled with inconsistent formatting, abbreviations (`CR`, `DR`, `/CR/`, `/DR/`), and sensitive personal metadata.

**FinAI** automates this workflow:
1. Users sign in securely via **Google OAuth** (NextAuth.js).
2. Users upload an **Indian bank statement PDF**.
3. The backend reconstructs tabular rows visually using **X/Y coordinate parsing** (`pdf2json`).
4. **OpenAI `gpt-4o-mini`** extracts only transaction data (explicitly instructed to exclude account numbers, IFSC codes, customer IDs, names, and addresses), categorizes each entry, identifies the payment medium, computes balance/income/expense metrics, and generates personalized saving insights.
5. Extracted transactions are persisted in **PostgreSQL (Supabase)** via **Prisma ORM**.
6. An interactive dark-mode **Next.js + Recharts** dashboard displays spending trends, category and payment-medium pie charts, recent transactions, monthly budgets, and AI insights.

---

## Problem Statement & Existing Gaps

Many individuals struggle to manage personal finances because of:
- Lack of accessible tools for automated expense analysis
- Complex, unstructured bank statement PDFs that are hard to interpret
- Absence of personalized, actionable financial insights
- Time-consuming manual budgeting and spreadsheet entry

### Literature Survey Comparison

| Tool / System | Features | Limitations |
| :--- | :--- | :--- |
| **Mint** | Expense tracking & budgeting | Limited AI insights |
| **YNAB** | Budget planning | Manual input required |
| **Google Sheets** | Custom tracking | No automation |
| **Generic AI Fintech Tools** | Basic predictions | Privacy concerns |
| **FinAI (Proposed)** | Automated PDF parsing, AI categorization, medium detection, insights & dashboard | PDF-only right now; manual budget creation & future ML forecasting planned |

---

## Scope

### In Scope (Current Implementation)
- Secure Google OAuth authentication and protected dashboard routes
- Uploading and parsing text-based Indian bank statement PDFs
- AI-driven transaction extraction with PII stripping instructions
- Automatic classification into:
  - **Type:** `income` | `expense`
  - **Category:** `Food`, `Shopping`, `Transport`, `Housing`, `Business`, `Travel`, `Health`, `Other`
  - **Payment Medium:** `UPI`, `ATM Cash`, `Bank Transfer`, `Cheque`, `Other`
- High-level AI-generated expense optimization insights
- PostgreSQL persistence for users, sessions, transactions, and budgets
- Interactive dashboard with stat cards, 6-month area chart, category & medium donut charts, recent transactions list, and budget progress bars

### Future Scope
- Multi-bank API / Account Aggregator (AA) integration for real-time syncing
- Advanced ML/time-series predictive models for expense forecasting
- Dedicated mobile application (Android / iOS)
- Personalized conversational AI financial advisor
- Voice-based interaction and query support
- Cross-month, quarterly, and financial-year comparison tools

---

## Who Benefits / Profits from FinAI

| Stakeholder | How They Benefit / Value Gained |
| :--- | :--- |
| **Students & Young Professionals** | Understand where stipends/salaries go (UPI micro-transactions, food, shopping) without manual spreadsheets. |
| **Salaried Individuals & Families** | Track monthly budgets, monitor savings rate, spot recurring expenses, and reduce unnecessary spending. |
| **Freelancers & Solopreneurs** | Separate business vs. personal cash flow, track client credits and payment mediums quickly from bank PDFs. |
| **Small Business Owners** | Rapidly summarize bank statement inflows/outflows for basic bookkeeping before handing data to an accountant. |
| **Personal Financial Advisors / CAs** | Use structured categorization and trend visuals to review client spending habits faster during consultations. |
| **Fintech Startups & Neobanks (B2B/SaaS)** | Monetizable as a freemium personal finance manager (PFM), embedded analytics widget, or white-label advisory module. |
| **Potential Revenue Models** | Freemium subscriptions (unlimited PDF uploads / historical comparisons), API licensing to fintechs, or anonymized/opt-in financial planning tools and advisor marketplaces. |

---

## Use Cases

1. **Instant Bank Statement Audit:** Upload a monthly bank PDF and immediately see total income, total expenses, balance change, and AI-highlighted waste.
2. **UPI vs. Cash vs. Transfer Analysis:** Identify which payment channels dominate spending via the *Expenses by Medium* chart.
3. **Monthly Budget Monitoring:** Track actual category spending against monthly limits (`Food`, `Shopping`, `Transport`, `Housing`, `Health`) with visual over-budget warnings.
4. **Six-Month Spending Trend Tracking:** Spot seasonal spikes or lifestyle creep using the smooth 6-month area chart.
5. **Privacy-Conscious Quick Review:** Analyze transaction patterns without linking bank login credentials or sharing net-banking passwords.
6. **Onboarding / Demo Exploration:** Seed realistic Indian currency (INR) sample transactions and budgets via `prisma/seed.js` for presentations or testing.

---

## Key Features

- **Modern Dark-Mode UI:** Glassmorphic cards, responsive layout, gradient accents, landing page, sign-in page, and dashboard built with Tailwind CSS.
- **Passwordless Google Sign-In:** One-click OAuth onboarding powered by `next-auth` and `@auth/prisma-adapter`, with route protection in `middleware.js` for `/dashboard/:path*`.
- **Coordinate-Aware PDF Parser:** Custom `pdf2json` extractor groups text tokens by rounded Y-coordinates and inserts `|` delimiters for wide X-axis gaps to preserve Credit/Debit column alignment.
- **Structured AI Extraction:** OpenAI `gpt-4o-mini` runs with `response_format: { type: "json_object" }` and `temperature: 0.1` for deterministic, schema-bound extraction.
- **INR-Localized Visualizations (Recharts):**
  - Stat cards: Total Balance, Monthly Income, Monthly Expenses, Savings Rate
  - **Spending Trend (Last 6 Months):** Responsive AreaChart
  - **Expenses by Category:** Donut PieChart
  - **Expenses by Medium:** Donut PieChart
  - **Recent Transactions:** Latest 10 entries with category icons and color-coded amounts
  - **Monthly Budgets:** Progress bars turning amber at >75% and red when exceeding 100%

---

## System Architecture

```mermaid
flowchart LR
    U[User] -->|Browser| FE["Frontend<br/>Next.js 14 + React + Tailwind"]
    FE -->|Google OAuth| AUTH["NextAuth.js<br/>Prisma Adapter + JWT"]
    FE -->|Upload PDF| API["Next.js API Route<br/>POST /api/upload-statement"]
    API -->|X/Y Table Reconstruction| PDF["pdf2json Parser"]
    PDF -->|Sanitized Text<br/>max 30,000 chars| AI["OpenAI API<br/>gpt-4o-mini (JSON mode)"]
    AI -->|Structured Transactions<br/>& Insights| API
    API -->|Prisma ORM| DB[("PostgreSQL<br/>Supabase")]
    AUTH -->|User & Account Records| DB
    DB -->|Server Component Queries| FE
    FE -->|Recharts Visuals| U
```

### Core Modules
1. **User Interface Module** (`app/page.js`, `app/sign-in/page.js`, `app/dashboard/*`, `components/*`): Landing page, OAuth sign-in screen, navbar, and interactive analytics dashboard.
2. **Authentication Module** (`lib/authOptions.js`, `app/api/auth/[...nextauth]/route.js`, `middleware.js`): Google OAuth provider backed by Prisma Adapter with JWT session strategy and protected `/dashboard` routes.
3. **AI Analysis Module** (`app/api/upload-statement/route.js`): Parses uploaded PDFs, calls OpenAI `gpt-4o-mini`, extracts structured transaction JSON, calculates metrics, and returns actionable insights.
4. **Database Module** (`prisma/schema.prisma`, `lib/prisma.js`, `prisma/seed.js`): PostgreSQL schema hosted on Supabase, accessed through a singleton Prisma Client.
5. **Deployment Module**: Version-controlled on GitHub, deployed on **Vercel**, with **Supabase** as the managed PostgreSQL DBaaS.

---

## How It Works (PDF → AI → Dashboard Pipeline)

```mermaid
sequenceDiagram
    participant U as User
    participant D as DashboardClient
    participant A as POST /api/upload-statement
    participant P as pdf2json
    participant O as OpenAI (gpt-4o-mini)
    participant DB as PostgreSQL (Supabase)

    U->>D: Selects bank statement PDF
    D->>A: multipart/form-data (file)
    A->>A: Verify NextAuth session
    A->>P: Parse buffer & group tokens by X/Y coordinates
    P-->>A: Tabular text separated by " | "
    A->>O: Send prompt + up to 30,000 chars (JSON mode, temp 0.1)
    O-->>A: { insights, metrics, transactions[] }
    A->>DB: Insert transactions via Prisma
    A-->>D: Return count, insights & metrics
    D->>D: Show AI Insight panel & call router.refresh()
    D-->>U: Updated KPIs, charts & transaction list
```

### Privacy-Preserving Prompting
The system prompt explicitly instructs the LLM to:
- **Exclude** sensitive personally identifiable information (account numbers, IFSC codes, customer IDs, branch addresses, and account-holder names).
- Distinguish credit vs. debit using both column position (`|` separators) and statement markers (`CR`, `/CR/`, `DR`, `/DR/`).
- Emit only structured transaction records (`date`, `description`, `amount`, `type`, `category`, `medium`), aggregate `metrics`, and high-level `insights`.

---

## Database Design (PostgreSQL + Prisma)

The schema in [prisma/schema.prisma](./prisma/schema.prisma) uses PostgreSQL hosted on Supabase with six models:

```mermaid
erDiagram
    User ||--o{ Account : has
    User ||--o{ Session : has
    User ||--o{ Transaction : owns
    User ||--o{ Budget : sets

    User {
        String id PK "cuid()"
        String name
        String email UK
        DateTime emailVerified
        String image
        DateTime createdAt
    }

    Account {
        String id PK "cuid()"
        String userId FK
        String type
        String provider
        String providerAccountId
        String refresh_token
        String access_token
        Int expires_at
        String token_type
        String scope
        String id_token
        String session_state
    }

    Session {
        String id PK "cuid()"
        String sessionToken UK
        String userId FK
        DateTime expires
    }

    VerificationToken {
        String identifier
        String token UK
        DateTime expires
    }

    Transaction {
        String id PK "cuid()"
        String userId FK
        Float amount
        String type "income | expense"
        String category
        String medium
        String description
        DateTime date
    }

    Budget {
        String id PK "cuid()"
        String userId FK
        String category
        Float limit
        Float spent
        Int month "1-12"
        Int year
    }
```

### Key Constraints & Indexes
- `Account`: `@@unique([provider, providerAccountId])`, cascades on user delete
- `VerificationToken`: `@@unique([identifier, token])`
- `Transaction`: `@@index([userId])` for fast per-user queries
- `Budget`: `@@unique([userId, category, month, year])` ensuring one budget per category per month per user

---

## Technology Stack

| Layer | Technology | Role in Project |
| :--- | :--- | :--- |
| **Framework** | Next.js `14.2.35` (App Router) | Full-stack SSR, Server Components, API Routes |
| **UI Library** | React `18`, Tailwind CSS `3.4` | Responsive dark-mode UI and glassmorphic design |
| **Icons & Charts** | `lucide-react`, `recharts` `2.13` | Area chart, Donut/Pie charts, category iconography |
| **Authentication** | `next-auth` `4.24`, `@auth/prisma-adapter` | Google OAuth 2.0 + JWT sessions |
| **Database & ORM** | PostgreSQL (Supabase), Prisma `5.22` | Schema management, migrations, type-safe queries |
| **PDF Parsing** | `pdf2json` `4.0.2` | Active coordinate-based PDF table reconstruction |
| **AI Analysis** | OpenAI SDK `6.32` (`gpt-4o-mini`) | Active transaction extraction, categorization & insights |
| **Hosting & VCS** | Vercel, GitHub | Serverless deployment, CI/CD from repository |

> **Note on Dependencies:** `package.json` also includes `@google/generative-ai`, `pdf-parse`, `multer`, and `date-fns` from prototyping/alternative integrations referenced in the project report. The active upload pipeline currently uses `pdf2json` and OpenAI `gpt-4o-mini`.

---

## API Endpoints

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET/POST` | `/api/auth/[...nextauth]` | Public | NextAuth Google OAuth handler (sign-in, callback, session, sign-out) |
| `POST` | `/api/upload-statement` | Required (Session) | Accepts `multipart/form-data` with a `file` PDF field, parses & analyzes via OpenAI, persists transactions, returns `{ success, message, count, insights, metrics }` |

**Error responses from `POST /api/upload-statement`:**
- `401` — Unauthorized (no active session)
- `400` — No file uploaded, empty/image-only PDF, or no transactions found by AI
- `429` — OpenAI API quota exceeded
- `500` — Missing `OPENAI_API_KEY`, PDF read failure, or invalid AI JSON output

---

## Engineering Trade-offs & Design Decisions

| Decision | Trade-off | Rationale |
| :--- | :--- | :--- |
| **Coordinate-based PDF parsing (`pdf2json`) vs. Bank APIs (Account Aggregator)** | Cannot read scanned/image PDFs or auto-sync live balances; bank formats vary widely. | Works immediately across Indian banks without regulatory onboarding, credentials sharing, or paid aggregator fees. |
| **OpenAI `gpt-4o-mini` vs. Regex / Custom ML Models** | Per-request API cost, latency, external dependency, and occasional parsing variance on messy statements. | Dramatically faster to build and far more resilient to arbitrary bank narration formats (UPI refs, merchant codes, `CR`/`DR` flags). |
| **Prompt-level PII stripping vs. Local Redaction Pipeline** | Raw text still leaves the server toward OpenAI's API; relies on prompt compliance rather than deterministic local scrubbing. | Keeps MVP pipeline simple while explicitly instructing the LLM not to echo account numbers, IFSC codes, or personal identifiers. A production version should redact sensitive regex patterns *before* calling any external LLM. |
| **30,000-character PDF text cap** | Very long multi-page annual statements may be truncated during extraction. | Controls token usage, cost, and latency within `gpt-4o-mini` context and serverless API timeout limits. |
| **JWT Session Strategy with Prisma Adapter** | User records still live in Postgres, while session validation runs via JWT (compatible with `next-auth/middleware`). | Fast edge/middleware route protection without extra database round-trips on every request. |
| **Server-side DB aggregations + Immediate AI `uiMetrics`** | Dashboard cards temporarily prefer `uiMetrics` returned by the upload API over historical DB totals, and `statCards` percentage change badges (`+12.5%`, etc.) are currently static placeholders. | Provides instant feedback right after uploading a statement, even if the PDF covers a previous month outside the current-month DB query window. |
| **No transaction deduplication on re-upload** | Uploading the same PDF twice creates duplicate rows in `Transaction`. | Simplified initial ingestion loop; can be solved with a unique hash on `(userId, date, amount, description)` in future iterations. |
| **Static `Budget.spent` field** | Budgets aren't automatically recalculated from newly uploaded `Transaction` rows yet. | Keeps budget seeding/testing simple while transaction ingestion matures. |

---

## Known Limitations & Roadmap

Based on both Chapter 4 (Milestone 5) / Chapter 6 of the report and the current codebase:

- [ ] **Scanned / Image PDFs:** Image-only bank statements are unreadable without OCR.
- [ ] **Deduplication:** Re-uploading an overlapping statement inserts duplicate transactions.
- [ ] **Historical & Cross-Period Comparison:** Dashboard aggregations currently focus on the current month and last 6 months; add month-over-month, quarterly, and financial-year comparison views.
- [ ] **Dynamic KPI Deltas & Accurate Tiles:** Replace hardcoded change badges (`+12.5%`, `+5.2%`, `-3.1%`, `+2.4%`) with real computed period-over-period percentages.
- [ ] **Live Budget Sync & CRUD:** Allow users to create/edit budgets and auto-update `spent` from `Transaction` records.
- [ ] **Pre-LLM Local PII Redaction:** Strip account numbers, PAN, phone numbers, and IFSC codes locally before sending text to OpenAI/Gemini.
- [ ] **Multi-Model Fallback:** Wire up the installed `@google/generative-ai` SDK as an alternative/fallback to OpenAI `gpt-4o-mini`.
- [ ] **Additional Visuals:** Add histograms/bar charts and exportable CSV/PDF reports.
- [ ] **Multi-Bank API & Mobile App:** Account Aggregator integration, voice queries, and dedicated mobile client.

---

## Performance Comparison

From Chapter 5 (Experimental Setup: Windows 11, 8 GB RAM, Node.js, PostgreSQL, Vercel + Supabase):

| Parameter | Traditional Manual Method | FinAI |
| :--- | :--- | :--- |
| **Time Taken** | High | Low |
| **Accuracy** | Medium | High |
| **Automation** | Low | High |
| **Insights** | Limited | Advanced (AI-driven) |

---

## Project Structure

```text
FinanceApp/
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/route.js   # NextAuth Google OAuth route
│   │   └── upload-statement/route.js     # PDF parsing + OpenAI analysis API
│   ├── dashboard/
│   │   ├── DashboardClient.jsx           # Interactive charts, upload UI & AI insights
│   │   └── page.js                       # Server component fetching Prisma aggregates
│   ├── sign-in/page.js                   # Google Sign-In page
│   ├── globals.css                       # Global dark-mode & glassmorphism styles
│   ├── layout.js                         # Root layout with Providers
│   └── page.js                           # Landing / marketing page
├── components/
│   ├── Navbar.jsx                        # Top navigation bar
│   └── Providers.jsx                     # SessionProvider wrapper
├── lib/
│   ├── authOptions.js                    # NextAuth config (Google + Prisma + JWT)
│   └── prisma.js                         # Prisma client singleton
├── prisma/
│   ├── schema.prisma                     # PostgreSQL database schema
│   └── seed.js                           # Sample INR transaction & budget seeder
├── middleware.js                         # Protects /dashboard/:path*
├── next.config.js                        # Next.js config (Google avatar domain)
├── tailwind.config.js                    # Tailwind CSS configuration
└── package.json                          # Dependencies and npm scripts
```

---

## Getting Started (Local Setup)

### Prerequisites
- **Node.js** 18+ and npm
- **PostgreSQL** database (local or [Supabase](https://supabase.com/))
- **Google Cloud OAuth 2.0 credentials** ([Google Cloud Console](https://console.cloud.google.com/))
- **OpenAI API key** ([OpenAI Platform](https://platform.openai.com/))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/vishanurag/finai.git
   cd finai
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**  
   Create a `.env` file in the root directory using the variables listed in [Environment Variables](#environment-variables).

4. **Push the database schema**
   ```bash
   npm run db:generate
   npm run db:push
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

6. *(Optional)* **Seed sample data**
   - Sign in once via Google so your user exists in the `User` table.
   - Copy your user `id` from PostgreSQL (`SELECT id FROM "User";`).
   - Replace `REPLACE_WITH_YOUR_USER_ID` in [prisma/seed.js](./prisma/seed.js).
   - Run:
     ```bash
     npm run db:seed
     ```

### Useful Scripts

| Script | Command | Description |
| :--- | :--- | :--- |
| Dev server | `npm run dev` | Start Next.js in development mode |
| Production build | `npm run build` | Build for production |
| Start server | `npm run start` | Run production build |
| Lint | `npm run lint` | Run ESLint |
| Generate Prisma Client | `npm run db:generate` | Regenerate Prisma Client |
| Push schema | `npm run db:push` | Sync `schema.prisma` to PostgreSQL |
| Run migrations | `npm run db:migrate` | Run Prisma dev migrations |
| Seed database | `npm run db:seed` | Populate sample INR data |

---

## Environment Variables

```env
# PostgreSQL connection string (Supabase or local)
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"

# NextAuth configuration
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-random-secret"

# Google OAuth 2.0 (Google Cloud Console)
# Authorized redirect URI: <NEXTAUTH_URL>/api/auth/callback/google
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# OpenAI API
OPENAI_API_KEY="sk-your-openai-api-key"
```

---

## Deployment

FinAI is deployed using **Vercel** (frontend & serverless API routes) and **Supabase** (managed PostgreSQL DBaaS):

1. Push your repository to GitHub.
2. Import the repository into [Vercel](https://vercel.com/).
3. Configure all environment variables from above in Vercel Project Settings (update `NEXTAUTH_URL` to your production URL, e.g., `https://finai-mits.vercel.app`).
4. Add `<PRODUCTION_URL>/api/auth/callback/google` as an Authorized Redirect URI in Google Cloud Console.
5. Deploy — `postinstall` automatically runs `prisma generate`.

---

## Authors & Supervision

**Department of Computer Science & Engineering**  
**Madhav Institute of Technology and Science (MITS), Gwalior** *(Jan–May 2026)*

- **Anurag Vishwakarma** (`0901CS243D03`) — [@vishanurag](https://github.com/vishanurag)
- **Udipt Kushwaha** (`0901CS243D12`)

**Under the Guidance of:**  
- **Prof. Mona Pandey Sharma** — Assistant Professor, Dept. of CSE, MITS Gwalior

**Departmental Coordination & Approval:**  
- **Dr. Gagandeep Kaur** — Departmental Project Coordinator, Assistant Professor, Dept. of CSE, MITS Gwalior  
- **Dr. Manish Dixit** — Professor & Head, Dept. of CSE, MITS Gwalior

---

## References

- [Next.js Documentation](https://nextjs.org/docs)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Google Gemini AI Documentation](https://ai.google.dev)
- [PostgreSQL Documentation](https://www.postgresql.org/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [Prisma ORM Documentation](https://www.prisma.io/docs)
- [NextAuth.js Documentation](https://next-auth.js.org)
- [Vercel Documentation](https://vercel.com/docs)
- [IBM — Financial Analytics](https://www.ibm.com/topics/financial-analytics)
