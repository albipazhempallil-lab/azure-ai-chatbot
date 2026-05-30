# ☁️ Azure AI ChatBot

A sleek, production-ready AI chatbot frontend powered by **Azure OpenAI**, with Microsoft Identity (MSAL) login, PDF upload & analysis, and multilingual support.

---

## ✨ Features

- 🤖 **AI Chat** — Conversational AI via Azure Function API
- 🔐 **Microsoft Login** — MSAL-based Azure AD authentication (guest mode also supported)
- 📄 **PDF Upload** — Upload PDFs and ask questions about their content
- 🌍 **Multilingual** — Supports 20+ languages including Malayalam, Hindi, Tamil, Arabic, and more
- 💬 **Chat History** — Session-based conversation history for logged-in users
- 📧 **Email Notifications** — Optional email on PDF upload completion
- 🎨 **Dark UI** — Modern dark theme with Azure blue accent design

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/azure-chatbot.git
cd azure-chatbot
```

### 2. Set up environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in your values:

```env
CLIENT_ID=your-azure-client-id
API_BASE_URL=https://your-app.azurewebsites.net
API_CODE=your-azure-function-key
```

> ⚠️ Never commit `.env` to GitHub — it's already in `.gitignore`

### 3. Update `index.html` config

In `index.html`, find the CONFIG section (~line 957) and replace the hardcoded values with your own, or load them dynamically from your backend.

### 4. Run locally

```bash
npm install
npm run dev
```

Or simply open `index.html` directly in your browser (for quick testing).

---

## 🗂️ Project Structure

```
azure-chatbot/
├── index.html        ← Main app (single-file frontend)
├── .env              ← Your secrets (NOT committed to Git)
├── .env.example      ← Template for new developers
├── .gitignore        ← Protects secrets and node_modules
├── package.json      ← Project metadata and dev scripts
└── README.md         ← This file
```

---

## ⚙️ Azure Setup Required

This frontend connects to:

| Service | Purpose |
|---|---|
| Azure Function App | Chat API & PDF upload endpoint |
| Azure App Registration | MSAL login (Client ID) |
| Azure OpenAI | AI responses (configured server-side) |
| Azure Blob / Cosmos DB | PDF storage & chat history (server-side) |

---

## 🔐 Security Notes

- Your **Azure Function key** (`API_CODE`) is currently embedded in `index.html`. For production, consider proxying requests through a backend to hide the key.
- Your **Client ID** is safe to expose publicly (it's not a secret).
- Always keep `.env` out of version control.

---

## 🌐 Deployment

You can deploy this static frontend to:
- **Azure Static Web Apps** (recommended — integrates with your Azure setup)
- **GitHub Pages** (`Settings → Pages → Deploy from branch`)
- **Vercel / Netlify** (drag and drop the folder)

---

## 📝 License

MIT
