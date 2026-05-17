# 🎓 OpportUnity Hub

> **One dashboard to discover, track, and apply to internships & hackathons from Internshala, Devpost, and LinkedIn — automatically.**

---

## 📸 Features

| Feature | Description |
|---|---|
| 🤖 Auto-Scraping | BeautifulSoup + Selenium scrape Internshala, Devpost, LinkedIn hourly |
| 📧 Email Sync | Connect Gmail to extract opportunities from inbox |
| ⏰ Deadline Tracker | Urgency badges: 🔥 Today / ⚡ This week / 📅 2 weeks |
| 🔍 Smart Search | Search + filter by type, source, deadline |
| 🔖 Save & Track | Bookmark and mark opportunities as Applied |
| 🛡️ Fraud Prevention | Only verified sources shown |
| 🌙 Dark Mode UI | Glassmorphism cards, gradient highlights |

---

## 📁 Project Structure

```
student-opportunity-hub/
├── frontend/
│   ├── index.html              ← Landing page
│   ├── css/
│   │   ├── global.css
│   │   ├── landing.css
│   │   ├── dashboard.css
│   │   └── auth.css
│   ├── js/
│   │   ├── data.js             ← Mock data (replace with API calls)
│   │   └── dashboard.js        ← Dashboard interactivity
│   └── pages/
│       ├── login.html
│       ├── signup.html
│       ├── dashboard.html      ← Main dashboard
│       ├── saved.html
│       ├── applied.html
│       ├── email-sync.html
│       └── profile.html
│
├── backend/
│   ├── main.py                 ← FastAPI app entry point
│   ├── firebase_config.py      ← Firebase Admin SDK init
│   ├── requirements.txt
│   ├── routes/
│   │   ├── opportunities.py    ← GET /opportunities, POST /scrape, etc.
│   │   ├── users.py            ← Auth + profile routes
│   │   └── email_sync.py       ← Gmail parsing route
│   └── scrapers/
│       ├── runner.py           ← Orchestrates all scrapers
│       ├── internshala.py      ← BeautifulSoup scraper
│       ├── devpost.py          ← BeautifulSoup scraper
│       └── linkedin.py         ← Selenium scraper
│
└── firebase/
    └── database_structure.js   ← Firestore schema + security rules
```

---

## 🚀 Quick Start

### 1. Frontend (open directly in browser)

```bash
# No build step required!
# Just open frontend/index.html in your browser
# Or use VS Code Live Server extension
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install Chrome + ChromeDriver (for Selenium/LinkedIn scraper)
# macOS: brew install chromedriver
# Ubuntu: sudo apt install chromium-chromedriver
# Windows: download from https://chromedriver.chromium.org/
```

### 3. Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project called **opportunity-hub**
3. Enable **Firestore Database** (start in test mode)
4. Enable **Authentication** → Email/Password + Google
5. Go to Project Settings → Service Accounts
6. Click **Generate new private key** → download `serviceAccountKey.json`
7. Place `serviceAccountKey.json` in the `backend/` folder

### 4. Environment Variables

Create `backend/.env`:

```env
FIREBASE_SERVICE_ACCOUNT=serviceAccountKey.json

# Optional: Gmail API (for email sync)
GMAIL_CLIENT_ID=your-client-id
GMAIL_CLIENT_SECRET=your-client-secret
```

### 5. Run the Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

API docs available at: **http://localhost:8000/docs**

### 6. Connect Frontend to Backend

In `frontend/js/dashboard.js`, replace the mock data section:

```javascript
// Replace mock data with API call
const API_BASE = "http://localhost:8000/api";

async function loadOpportunities() {
  const res = await fetch(`${API_BASE}/opportunities`);
  const data = await res.json();
  opportunities = data.opportunities;
  renderCards();
}
```

---

## 🔌 API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/opportunities` | List all opportunities (supports `?type=internship&source=devpost`) |
| POST | `/api/scrape` | Trigger background scraper |
| POST | `/api/email-sync` | Sync Gmail inbox |
| POST | `/api/save-opportunity` | Bookmark an opportunity |
| POST | `/api/mark-applied` | Mark as applied/unapplied |
| GET | `/api/user-dashboard` | User-personalized dashboard data |
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/users/{id}` | Get user profile |
| PUT | `/api/users/{id}` | Update user profile |

---

## 🔧 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JS |
| Backend | Python 3.11+, FastAPI |
| Database | Firebase Firestore |
| Auth | mongodb |
| Scraping (static) | BeautifulSoup4, Requests |
| Scraping (dynamic) | Selenium + ChromeDriver |
| Background Tasks | FastAPI BackgroundTasks |

---

## ⚠️ Important Notes

1. **LinkedIn scraping**: LinkedIn actively blocks scrapers. The Selenium scraper works intermittently. For production, use the [LinkedIn Jobs API](https://developer.linkedin.com/) or a service like RapidAPI.

2. **Rate limiting**: Scrapers include polite delays. Don't run them too frequently or you risk IP blocks.

3. **Firebase credentials**: Never commit `serviceAccountKey.json` to git. Add it to `.gitignore`.

4. **CORS**: In production, update `allow_origins` in `main.py` to your specific domain.

---

## 🎨 Frontend Demo

The frontend works **standalone** without the backend (uses mock data in `js/data.js`).

Just open `frontend/index.html` in any modern browser.

**Demo flow:**
1. `index.html` → Landing page
2. Click "Get started" → `pages/signup.html`
3. Fill form → redirects to `pages/dashboard.html`
4. Full dashboard with 12 sample opportunities

---

*Built for students, by students. © 2025 OpportUnity Hub*
