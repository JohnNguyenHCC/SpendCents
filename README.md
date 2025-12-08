# SpendCents  
### AI Micro-Advisor for Everyday Spending  
**Capstone Project – ITAI 2277 (Fall 2025)**  
**Author:** John Nguyen  
**Instructor:** Sitaram Ayyagari  

---

## Overview

SpendCents is a browser-based AI advisor that helps users make quick, informed decisions about everyday purchases. The system allows users to:

- Log purchases  
- Track daily discretionary spending  
- Get AI-refined recommendations for “Can I buy this?”  
- Switch between spending “vibes” (Balanced or YOLO)  
- View spending history  

The project integrates rule-based reasoning, an LLM agent, client-side data storage, and a secure Cloudflare Worker API proxy.

---

## Key Features

- **Add Purchase:** Log spending amounts and categories  
- **Daily Spending Climate:** Real-time summary of today’s habits  
- **AI Purchase Advisor:** Rules + LLM reasoning  
- **Vibe Switching:** Balanced vs YOLO guidance  
- **Local Data Storage:** No backend database  
- **Cloudflare Worker API Proxy:** Secures API key and handles AI prompts  
- **Fully Deployed:** Frontend on Netlify; API on Cloudflare  

---

## System Architecture

```
                 ┌─────────────────────────────┐
                 │     SpendCents Frontend     │
                 │  HTML / CSS / JavaScript    │
                 │  LocalStorage for data      │
                 └─────────────┬──────────────┘
                               │ JSON payload
                               ▼
                 ┌─────────────────────────────┐
                 │     Cloudflare Worker       │
                 │  - Hides API key            │
                 │  - Sends prompt to OpenAI   │
                 │  - Returns AI response      │
                 └─────────────┬──────────────┘
                               │ Response text
                               ▼
                 ┌─────────────────────────────┐
                 │     SpendCents Frontend     │
                 │  Displays AI recommendation │
                 └─────────────────────────────┘
```

---

## Repository Structure

```
/README.md                  ← Main documentation (this file)
/SpendCents/                ← Frontend app (HTML/CSS/JS)
/worker/                    ← Cloudflare Worker proxy code
/notebooks/                 ← Data preprocessing + ML notebooks
/docs/                      ← Technical report, user guide, slide deck
```

---

## Running the Project

### Option 1: Live Demo  
https://spendcents2.netlify.app/

### Option 2: Run Locally  
1. Clone the repo:
```
git clone https://github.com/<your_repo>.git
cd SpendCents
```

2. Open `index.html` in any browser.  
No build tools or installation required.

---

## Cloudflare Worker Setup

1. Create a Cloudflare account.  
2. Go to Workers & Pages → Create Worker.  
3. Replace the default script with the code in:
```
/worker/worker.js
```

4. Add your OpenAI key in Worker environment variables:
```
Name: OPENAI_API_KEY
Value: <your-key-here>
```

5. Deploy the Worker.  
6. Update the frontend with your Worker URL:
```js
const WORKER_URL = "https://your-worker.workers.dev";
```

---

## Machine Learning Component

The capstone includes a data and ML phase with:

- A synthetic spending dataset  
- Preprocessing (type conversion, cleaning, categorization)  
- Feature engineering  
- Training a simple classifier  
- Evaluating metrics such as accuracy and confusion matrix  

Notebooks are available in `/notebooks`.

---

## Agent Logic Overview

**Rule Logic:**  
- Daily discretionary budget estimation  
- Today’s total spend  
- Threshold comparisons  

**Vibe Effect:**  
- Balanced → more cautious  
- YOLO → more permissive  

**LLM Layer (via Worker):**  
- Receives rule outcome + spending context  
- Generates final guidance using tone + reasoning  

---

## Documentation

All supporting documents are in `/docs`, including:

- Technical Report  
- User Guide  
- Capstone Presentation (PDF)  

---

## Course Information

**Degree:** Applied Technologies – AI & Robotics  
**Course:** ITAI 2277 – Capstone Project  
**Term:** Fall 2025  

SpendCents satisfies capstone goals by integrating AI, ML, data processing, deployment, and software engineering in a single cohesive system.


