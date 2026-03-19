# CollabGuard: System Documentation & Specifications

## 1. Project Overview
CollabGuard is an enterprise-grade brand safety and vetting tool designed for influencer marketing teams. Brands often lose millions in PR disasters when sponsored influencers are exposed for fostering toxic or hateful communities. CollabGuard automates the vetting process by scraping a creator's recent YouTube comments and passing them through a dual-model processing pipeline to flag hate speech, toxicity, and brand-risk sentiment.

---

## 2. System Architecture

The application utilizes a decoupled, microservice-inspired architecture to separate heavy data-science workloads from the client-facing UI:

### A. The Frontend Layer (`/ythatespeech`)
- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS + Framer Motion (Red/Black/White "Glassmorphism" theme)
- **Icons:** Lucide React
- **Functionality:** Handles user authentication, input collection, state management, and high-fidelity data visualization (animated progress bars, risk badges).

### B. The API Bridge (Next.js Serverless Functions)
- **Location:** `app/api/analyze/route.ts`
- **Role:** Acts as the central orchestrator. It receives the channel name from the client browser, pings the Python microservice for data, receives the raw comments, sends those comments to the Gemini API, calculates the final mathematical weights, and logs the transaction to the Supabase database.

### C. The Machine Learning Microservice (`/ml-backend`)
- **Framework:** Python + FastAPI
- **Data Scraping:** Uses `google-api-python-client` to search for the target channel, identify the 3 most recent videos, and extract up to 60 top-level comments per video.
- **NLP Engine:** Uses `vaderSentiment` (Valence Aware Dictionary and sEntiment Reasoner). It processes each comment word-by-word to categorize them into Positive, Neutral, or Negative buckets.

### D. The LLM Engine (Google Gemini)
- **Model:** `gemini-2.5-flash` (via `@google/generative-ai` SDK)
- **Role:** Receives the raw comments from the Next.js API. Unlike traditional NLP models which look at individual words, Gemini reads the text collectively to understand context, sarcasm, and nuanced hate speech that easily bypasses traditional dictionary filters.

### E. The Database Layer (Supabase / PostgreSQL)
- **Role:** Maintains an immutable ledger of all scans, powering the Intelligence Dashboard (`/dashboard`).
- **Table Structure:** `analysis_history` storing `channel_name`, `total_comments`, `ai_hate_score`, `ml_hate_score`, `weighted_score`, and `created_at`.

---

## 3. The Dual-Model Algorithm

Relying on a single AI model for brand safety is inherently flawed. Standard NLP (VADER) is blazingly fast but misses sarcasm and modern internet slang. Generative LLMs (Gemini) understand deep context but can sometimes overreact to edgy humor.

CollabGuard solves this by combining both into a **Composite Risk Score**:

1. **ML Score Formulation:** VADER returns a compound sentiment score between 1 (pure positive) and -1 (pure negative). We normalize this into a 0-100% Risk Percentage.
2. **AI Score Formulation:** Gemini is strictly prompted to return a single 0-100 float representing contextual brand risk based on a diverse sample of the fetched comments.
3. **The Weighting Formula:** 
   `Composite Score = (VADER_Risk * 0.3) + (Gemini_Risk * 0.7)`
   
*Why 0.7 for AI?* Contextual nuance is drastically more important for modern brand safety than raw word-matching. A comment section might use "positive" words sarcastically to bully someone. The LLM catches this, giving it the definitive edge in the final calculation.

---

## 4. Core Features & Workflows

### Target Designation (Search & Scan)
- **Input:** Exact YouTube Channel Name.
- **Processing:** The system handles the entire pipeline—from ID resolution to video fetching to dual-model inferencing—in a matter of seconds.
- **Output:** A detailed breakdown of the LLM vs. NLP models, visual risk gauges, and the raw positive/neutral/negative sentiment breakdown.

### Intelligence Dashboard
- **Access:** Protected by hardcoded Admin authentication.
- **Metrics Displayed:**
  - Total Scans Performed
  - Total Cleared Creators
  - Average Network Risk
- **Verdict Logic:** The system automatically flags any creator with a Composite Risk Score **> 50%** with a red "Do Not Collab" badge, while scores **≤ 50%** receive a green "Safe to Collab" clearance.

---

## 5. Security & Limitations

- **Authentication:** Currently utilizing a hardcoded mockup (`admin`/`admin123`) for demonstration purposes. In a production environment, this must be replaced with JWT sessions or Supabase Auth.
- **API Limits:** Dependent on standard Google Cloud YouTube API v3 quotas (typically 10,000 units/day free tier) and Gemini API rate limits. High-volume enterprise usage will require paid API tiers.
- **Database Security (RLS):** Row Level Security (RLS) in Supabase is currently disabled to allow anonymous server-side inserts during local development. Production deployment requires proper RLS policies restricted to authenticated service roles.