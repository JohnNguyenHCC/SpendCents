# Cloudflare Worker – SpendCents AI Proxy

This directory contains the Cloudflare Worker that securely forwards AI requests 
from the SpendCents frontend to OpenAI. It protects your API key and enables 
safe, serverless LLM integration.

---

## 🚀 Purpose

Because SpendCents runs entirely in the browser, API keys cannot be stored 
client-side. This Worker solves that by:

- Hiding your OpenAI API key  
- Validating incoming requests  
- Forwarding prompts to OpenAI securely  
- Returning safe JSON to the frontend  

---

## 📂 Folder Structure

/worker
worker.js
README.md or worker_readme.txt


---

## 🔐 Environment Variables

In the Cloudflare Worker dashboard, add: OPENAI_API_KEY = your-openai-api-key


Location:  
Workers & Pages → Your Worker → Settings → Variables

---

## ⚙️ Deployment Steps

### **1. Create a Worker**
- Log into Cloudflare  
- Go to Workers & Pages  
- Click **Create Application → Create Worker**

### **2. Replace the Script**
Paste your worker code into:

worker.js

### **3. Add API Key**
Under **Settings → Variables**, add:

OPENAI_API_KEY: your-key-here

markdown
Copy code

### **4. Deploy**
Click **Deploy** and save your Worker URL:

https://your-worker-name.yourdomain.workers.dev/

yaml
Copy code

---

## 🌐 How the Frontend Calls the Worker

Example JS call from SpendCents:

```js
fetch(WORKER_URL, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    itemName,
    itemPrice,
    vibe,
    baseline,
    todaySpent
  })
});
📥 Expected Request Format
json
Copy code
{
  "itemName": "Latte",
  "itemPrice": 4.50,
  "todaySpent": 12.00,
  "vibe": "Balanced",
  "baseline": "You're under your daily discretionary limit."
}
📤 Example Worker Response
json
Copy code
{
  "reply": "Buying a latte is fine. You're still within a comfortable spending range today."
}

