# CollabGuard - YouTube Creator Brand Vetting Tool

CollabGuard is a full-stack, dual-model AI & ML application designed to help brands vet YouTube creators before collaborating. It analyzes recent comment sections using VADER Sentiment Analysis (ML) and Google Gemini (LLM) to calculate a composite brand-risk score.

---

## 📁 Project Folder Structure

Your project folder (`miniprojectdemo`) should look exactly like this:

```text
miniprojectdemo/
│
├── ml-backend/                  # The Python FastAPI Microservice (ML & Data)
│   ├── venv/                    # Python virtual environment (generated during setup)
│   ├── main.py                  # The core FastAPI server & YouTube scraping logic
│   └── .env                     # Contains YOUTUBE_API_KEY
│
├── ythatespeech/                # The Next.js Frontend & API Bridge (UI & LLM)
│   ├── app/                     # Next.js App Router pages (Dashboard, Search, API)
│   ├── lib/                     # Supabase database configuration
│   ├── .env.local               # Contains Supabase keys & GEMINI_API_KEY
│   ├── package.json             # Node.js dependencies
│   └── tailwind.config.ts       # UI styling configuration
│
├── README.md                    # This setup guide
└── docs.md                      # Detailed technical specifications
```

---

## ⚙️ Prerequisites

Before you begin, ensure you have the following installed on your computer:
- **Node.js** (v18 or higher)
- **Python** (v3.8 or higher)
- **Git / Terminal** (VS Code integrated terminal, PowerShell, or Command Prompt)

---

## 🛠️ Step 1: Database Setup (Supabase)

1. Create a free project at https://supabase.com.
2. Open the **SQL Editor** in your Supabase dashboard and run this exact query:

```sql
CREATE TABLE analysis_history (
    id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
    channel_name TEXT NOT NULL,
    video_ids TEXT[] NOT NULL,
    total_comments INT,
    ai_hate_score FLOAT,
    ml_hate_score FLOAT,
    weighted_score FLOAT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Disable Row Level Security to allow anonymous inserts during development
ALTER TABLE analysis_history DISABLE ROW LEVEL SECURITY;
```

---

## 🔐 Step 2: Environment Variables

Ensure your environment variables are correctly placed in both folders.

**1. Inside `miniprojectdemo/ml-backend/`, create a `.env` file:**
```env
YOUTUBE_API_KEY=your_actual_youtube_api_key_here
```

**2. Inside `miniprojectdemo/ythatespeech/`, create a `.env.local` file:**
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
GEMINI_API_KEY=your_actual_gemini_api_key_here
```

---

## 🚀 Step 3: Start the Backend (Terminal 1)

You must run the Python backend so the frontend has something to talk to.

1. Open your terminal (or VS Code terminal).
2. Navigate to the `ml-backend` folder:
   ```bash
   cd miniprojectdemo/ml-backend
   ```
3. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
4. Activate the virtual environment:
   - **On Windows (PowerShell):** `.\venv\Scripts\activate`
   - **On Mac/Linux:** `source venv/bin/activate`
5. Install the required Python libraries:
   ```bash
   pip install fastapi uvicorn google-api-python-client vaderSentiment python-dotenv pydantic
   ```
6. Start the FastAPI server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```

---

## 💻 Step 4: Start the Frontend (Terminal 2)

1. Open a new terminal.
2. Navigate to the Next.js folder:
   ```bash
   cd miniprojectdemo/ythatespeech
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

---

## 🎮 Step 5: Using the Application

1. Open browser and go to `http://localhost:3000`.
2. Login:
   - Username: admin
   - Password: admin123
3. Enter a creator name and run scan.
4. View dashboard for results.
