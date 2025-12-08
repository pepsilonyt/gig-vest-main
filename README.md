# 💰 GIG-vest | Financial Empowerment for Gig Workers

<div align="center">

![GIG-vest Banner](https://img.shields.io/badge/GIG--vest-Financial_Intelligence-green?style=for-the-badge)
[![Live Demo](https://img.shields.io/badge/Demo-Live-success?style=for-the-badge)](http://44.200.122.3)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen?style=for-the-badge)]()

**The first financial platform designed specifically for India's gig economy workers**

[Live Demo](http://44.200.122.3) | [Features](#-key-features) | [Tech Stack](#-tech-stack) | [Try It Now](#-quick-start-for-judges)

</div>

---

## 🎯 Problem Statement

India's gig economy is booming with **77+ million gig workers** earning irregular, unpredictable incomes. Traditional banking and financial tools fail them because:

- ❌ Credit scores don't account for gig income volatility
- ❌ No tools to manage irregular cash flows
- ❌ Scattered investments across platforms (stocks, FDs, NPS, EPF)
- ❌ No automated savings for financial goals
- ❌ Limited access to personalized financial advice

**GIG-vest solves this.**

---

## 💡 Our Solution

GIG-vest is an **AI-powered financial intelligence platform** that:

✅ **Aggregates** all your financial accounts (Bank, Demat, FD, NPS, EPF) in one place  
✅ **Predicts** your income patterns using AI  
✅ **Automates** goal-based savings with ASBA-like buffering  
✅ **Provides** real-time financial coaching via "GIG-Pilot" AI  
✅ **Empowers** gig workers to invest, save, and grow wealth confidently  

---

## 🚀 Key Features

### 1️⃣ **Smart Dashboard**
- Real-time wallet balance tracking
- Income vs. expense breakdown
- Interactive transaction history
- AI-generated financial insights

### 2️⃣ **GIG-Pilot AI Coach** 🤖
- Conversational AI powered by Google Gemini
- Personalized financial advice based on YOUR data
- Answers questions like:
  - *"Can I afford a ₹80,000 bike?"*
  - *"How much should I save this month?"*
  - *"What's my spending trend?"*
- Multi-turn conversations with context retention

### 3️⃣ **Investment Aggregation** 📊
- **One-click connect** to Bank, Demat, FD, NPS, EPF accounts
- **Unified portfolio view** showing total net worth
- Real-time holdings with current market prices
- Mock adapters for sandbox demo (ready for real APIs)

### 4️⃣ **ASBA-like Goal Buffering** 🎯 *(Hackathon Innovation)*
Our **unique innovation** for this hackathon:

**How it works:**
1. **Create a goal** (e.g., "Emergency Fund - ₹2,00,000")
2. **AI calculates** optimal allocation % based on your income history
3. **Incoming payments are auto-split**:
   - Suggested portion → Goal (e.g., 18%)
   - Excess → Blocked as buffer (like ASBA in IPOs)
4. **Buffer protects you** when income is low (released to cover shortfalls)

**Why this matters:**
- Eliminates mental overhead of "how much to save?"
- Protects goals during income volatility
- Transparent audit trail of every allocation

**Demo Flow:**
- Simulate a ₹50,000 payment
- Watch AI allocate ₹9,000 to goal
- See ₹16,350 blocked as buffer
- View audit logs of every decision

### 5️⃣ **Investments & Trading**
- Live stock/ETF prices (mock data)
- Buy/Sell interface with real-time quotes
- Portfolio performance tracking
- Support for Stocks, ETFs, Mutual Funds, Commodities, Crypto

### 6️⃣ **Gig Job Marketplace**
- Browse verified gig opportunities
- Filter by platform, difficulty, pay type
- Apply directly from the app

### 7️⃣ **Secure Payments** (Demo)
- Send/Request money
- Payment history with rich metadata
- AES-256 encryption for sensitive data

---

## 🛠️ Tech Stack

### **Frontend**
- **React 18** with Vite
- **TailwindCSS** + Custom Design System
- **Framer Motion** for animations
- **Lucide Icons** for modern UI
- **Recharts** for data visualization

### **Backend**
- **FastAPI** (Python 3.11)
- **SQLAlchemy** ORM with SQLite
- **JWT Authentication**
- **Google Gemini AI** for GIG-Pilot
- **Pydantic** for data validation

### **Infrastructure**
- **Docker** containerization
- **Nginx** reverse proxy
- **AWS EC2** for hosting
- **CI/CD** via custom deployment scripts

### **Security**
- AES-256 encryption for sensitive data (`crypto_utils.py`)
- JWT-based authentication
- Environment variable management
- SQL injection prevention via ORM

---

## 🎨 Design Philosophy

- **Premium Aesthetics**: Glassmorphism, gradients, smooth animations
- **Dark Mode** support throughout
- **Responsive Design**: Mobile-first approach
- **Accessibility**: Semantic HTML, ARIA labels
- **Performance**: Code-split bundles, lazy loading

---

## 📊 Data & Analytics

**Current Demo Database (Live Production):**
- **159 transactions** spanning 6 months
- **6 investment holdings** (Stocks, ETFs, Commodities)
- **5 connected financial sources** (Bank, Demat, FD, NPS, EPF)
- **2 active goals** (New Bike, Goa Trip)
- **1 demo user** with realistic financial profile

All dates are **dynamic** (generated as "today" to appear fresh).

---

## 🧪 Quick Start for Judges

### 🌐 **Option 1: Live Demo (Recommended)**

**URL:** [https://spiffy-raindrop-3a4f52.netlify.app/](https://spiffy-raindrop-3a4f52.netlify.app/)

**Demo Credentials:**
```
Email: demo@gigvest.com
Password: password123
```

**What to Try:**
1. 📈 **Dashboard**: See AI-generated insights
2. 🤖 **AI Coach**: Ask "Can I afford a trip to Goa?" in the chat
3. 🎯 **Financial Goals**: Navigate to "Financial Goals" → Simulate a ₹50,000 payment
4. 📊 **Investments**: View aggregated portfolio
5. 💼 **Gig Jobs**: Browse opportunities

---

### 💻 **Option 2: Local Setup**

**Prerequisites:**
- Node.js 18+
- Python 3.11+
- Docker (optional)

**Clone & Run:**
```bash
git clone <repository-url>
cd gig_vest

# Backend
cd gig_vest
pip install -r requirements.txt
python seed_v2.py  # Seed demo data
uvicorn server:app --reload --port 8000

# Frontend (new terminal)
cd gig-vest-ui
npm install
npm run dev
```

**Environment Variables:**
Create `gig_vest/.env`:
```env
GEMINI_API_KEY=your_api_key_here
ENCRYPTION_KEY=your_32_byte_key_here
SECRET_KEY=your_jwt_secret
```

---

## 🏆 Why GIG-vest Wins

### **Innovation** 💡
- **First-of-its-kind** ASBA-like buffering for goal savings
- AI-driven allocation that adapts to income volatility
- Unified financial aggregation for gig workers

### **Impact** 🌍
- **77M+ gig workers** in India (target market)
- Addresses real pain point: irregular income management
- Scalable to other emerging markets

### **Technical Excellence** 🔧
- Production-ready code with unit tests
- Clean architecture (services, routers, models)
- Comprehensive audit logging
- Security-first approach (encryption, JWT)

### **User Experience** ✨
- Beautiful, premium UI/UX
- Conversational AI that feels human
- Instant feedback and visual confirmations

### **Completeness** 📦
- Full-stack implementation
- Live deployment on AWS
- Realistic seed data
- Clear documentation

---

## 📁 Project Structure

```
gig_vest/
├── gig_vest/               # Backend (FastAPI)
│   ├── routers/            # API endpoints
│   │   ├── financials.py   # NEW: Investment aggregation & goals
│   │   ├── insights.py     # AI insights & chat
│   │   ├── investments.py  # Trading
│   │   └── ...
│   ├── services/           # Business logic
│   │   ├── goals_service.py  # NEW: ASBA-like buffering logic
│   │   └── llm.py          # AI integration
│   ├── adapters/           # NEW: Mock financial providers
│   ├── models.py           # Database models
│   ├── database.py         # SQLAlchemy setup
│   ├── seed_v2.py          # Demo data generator
│   └── tests/              # Unit tests
│
├── gig-vest-ui/            # Frontend (React + Vite)
│   └── src/
│       ├── components/
│       │   ├── FinancialGoals.jsx  # NEW: Goals & buffering UI
│       │   ├── Dashboard.jsx
│       │   ├── AgentPage.jsx       # AI Coach
│       │   └── ...
│       └── context/        # Auth, state management
│
└── docker-compose.prod.yml  # Production deployment
```

---

## 🔐 Security Features

- **AES-256 Encryption**: All financial provider tokens encrypted at rest
- **JWT Authentication**: Secure, stateless user sessions
- **SQL Injection Protection**: Parameterized queries via SQLAlchemy ORM
- **Environment Variables**: Sensitive keys never committed to Git
- **Audit Logging**: Every financial decision tracked with rationale

---

## 🚧 Future Roadmap

- [ ] Real API integration (Setu/Finvu for Account Aggregation)
- [ ] Credit scoring for gig workers
- [ ] Tax optimization recommendations
- [ ] Peer-to-peer lending marketplace
- [ ] Mobile app (React Native)
- [ ] WhatsApp bot for expenses tracking

---

## 📊 Testing & Quality

**Unit Tests:**
```bash
pytest gig_vest/tests/
```

**Coverage:**
- ✅ Goal allocation logic
- ✅ ASBA-like buffering (excess, shortfall)
- ✅ Investment operations
- ✅ Encryption utilities

**Manual Testing:**
- ✅ End-to-end user flows
- ✅ AI chat conversations
- ✅ Payment simulation
- ✅ Responsive design (mobile/desktop)

---

## 👥 Team & Acknowledgments

**Built for:** [Hackathon Name]  
**Tech Partners:** Google Gemini AI  
**Inspiration:** ASBA (Application Supported by Blocked Amount) from IPO process

---

## 📞 Contact & Support

**Live Demo:** [http://44.200.122.3](http://44.200.122.3)  
**Email:** demo@gigvest.com  

---

<div align="center">

### 🌟 Thank You, Judges! 🌟

**GIG-vest is more than a platform—it's financial freedom for millions.**

*Try the ASBA-like buffering feature and see the future of gig economy finance.*

</div>
