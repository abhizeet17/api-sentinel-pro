# API Sentinel Pro

> Your browser’s live API radar with AI-assisted debugging.  
> © 2025 Anantha Abhijeet. All rights reserved.

API Sentinel Pro is a Chrome extension that turns your browser into a **real-time API monitoring HUD**.

It helps you:

- See every API/network call as it happens
- Catch errors, CORS issues, and timeouts instantly
- Detect slow calls and problematic endpoints
- Replay requests and export logs (HAR / CSV)
- Send failures to AI tools (ChatGPT, Gemini, Claude, Grok, Mistral) for faster debugging

---

## ✨ Features

- 📡 **Live API Radar**  
  Real-time visual radar for API activity with a live indicator.

- ⚠️ **Error & Slow-Call Detection**  
  Automatically flags:
  - 4xx / 5xx responses  
  - Network failures  
  - CORS / preflight issues  
  - Slow API calls above your custom threshold

- 🧠 **AI-Assisted Debugging**  
  Select a failing request and send a structured prompt to:
  - ChatGPT  
  - Gemini  
  - Claude  
  - Mistral  
  - Grok  

  The extension copies a detailed error summary to your clipboard and opens the selected AI chat so you can paste and debug quickly.

- 📊 **Analysis & Insights**  
  - Top failing endpoints  
  - Average response times  
  - Simple timeline of failures over time

- 🔁 **Replay & Export**  
  - Replay calls (same URL, method, headers, body)  
  - Export logs as HAR  
  - Export as CSV for audits or sharing

- 🎨 **Modern UI**  
  - Dark / light theme  
  - Radar-style header  
  - Glassmorphism-inspired cards  
  - Clean tabbed layout (Logs / Analysis / Settings)

---

## 🔧 Installation (from Chrome Web Store)

Once published:

1. Open the Chrome Web Store link (TBD).
2. Click **Add to Chrome**.
3. Pin **API Sentinel Pro** from the extensions menu for quick access.

---

## 🧑‍💻 Local Development

```bash
git clone https://github.com/abhizeet17/api-sentinel-pro.git
cd api-sentinel-pro

Then:

Open chrome://extensions in Chrome.

Enable Developer mode (top-right).

Click Load unpacked.

Select the api-sentinel-pro folder.

The extension should now appear in your toolbar.

🧾 Permissions

API Sentinel Pro uses the following Chrome permissions:

webRequest / webRequestBlocking
To observe network/API calls in real time.

tabs / activeTab
To identify the currently active tab and associate API calls correctly.

storage
To store user preferences (theme, thresholds, etc.) locally.

downloads
To export logs as HAR / CSV to your local machine.

clipboardWrite
To copy AI prompts, curl commands, or snippets when you click “Copy” or “Ask AI”.

The extension does not send your data to any external server controlled by the developer.
All processing happens locally in your browser.
For details, see the Privacy Policy
.

🔐 Privacy

API Sentinel Pro:

Does not collect or sell personal data

Does not send logs or API payloads to any backend server

Stores only local preferences in chrome.storage.local

For full details, see the Privacy Policy:
https://abhizeet17.github.io/api-sentinel-pro/privacy-policy.html

📜 Terms of Use

By using this extension, you agree to the Terms of Use:
https://abhizeet17.github.io/api-sentinel-pro/terms.html

🧱 Roadmap (Ideas)

More visual analytics (heatmaps, per-endpoint graphs)

Custom alert rules for specific APIs

Export to external tools (Sentry, Datadog, etc.)

More AI providers and custom prompt templates

👤 Author

Anantha Abhijeet
© 2025 – All rights reserved.
