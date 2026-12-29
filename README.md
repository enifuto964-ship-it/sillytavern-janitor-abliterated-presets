# SillyTavern & Janitor AI Uncensored Presets (`abli-1` · 131K Context)

Ready-to-import **SillyTavern Chat Completion JSON Presets** and **20-Second Janitor AI Custom Proxy Configurations** tuned specifically for **weight-level abliterated LLMs** on **[AbliHub](https://abliteratedhub.com/sillytavern)**.

> **Stop pasting 3,500-token jailbreak walls!** Traditional jailbreak presets were designed to trick censored RLHF models—on a weight-abliterated model like `abli-1`, bloated jailbreaks only pollute attention and degrade prose style. A clean, static 40-token system prompt unlocks richer prose AND hits **automatic Prefix KV-Caching (`$0.33 / 1M` tokens — ~62% cheaper swipes!)**.

---

## 1. SillyTavern 15-Second Setup

1. Generate an anonymous `ah-live-...` token (with free trial credit, zero email) at **[https://abliteratedhub.com](https://abliteratedhub.com)**.
2. Import [`Abli-1-Pure-Prose-131K.json`](Abli-1-Pure-Prose-131K.json) into SillyTavern's **Chat Completion Presets**, or enter manually under **API Connections (Plug Icon)**:

```yaml
API                    : Chat Completion
Chat Completion Source : Custom (OpenAI-compatible)
Custom Endpoint        : https://abliteratedhub.com/v1
Custom API Key         : ah-live-YOUR_TOKEN
Model ID               : abli-1
Temperature            : 0.88 – 0.94
Top P                  : 0.95
Freq / Pres Penalty    : 0.00 / 0.00
Context Size           : 32768 – 131072
```

Full guide: **[abliteratedhub.com/sillytavern](https://abliteratedhub.com/sillytavern)**

---

## 2. Janitor AI Custom Proxy Setup (Zero Bans)

1. Open any character chat on **JanitorAI.com** → click **Using janitor / API Settings** (top right) → select **Proxy / Custom**.
2. Fill in the three fields and save:

```yaml
Model Name      : abli-1
Proxy / API URL : https://abliteratedhub.com/v1/chat/completions
API Key         : ah-live-YOUR_TOKEN
```

- **Troubleshooting a dead third-party proxy?** Test CORS, latency, and streaming directly in your browser with our **[Free Online Janitor AI & OpenAI Proxy Tester](https://abliteratedhub.com/openai-proxy-tester)**.
- Full Janitor AI guide: **[abliteratedhub.com/janitor-ai-api](https://abliteratedhub.com/janitor-ai-api)**

---

## 3. Mobile & Web Frontends (RisuAI, Agnai.chat, KoboldAI Lite, Open WebUI)

- **RisuAI / Agnai / KoboldAI Lite:** Set provider to `Custom OpenAI`, Base URL `https://abliteratedhub.com/v1`, Model `abli-1` ([Mobile Setup Guide](https://abliteratedhub.com/koboldai-api)).
- **Open WebUI / LibreChat:** Add `https://abliteratedhub.com/v1` under **Connections → OpenAI API** ([Self-Hosted UI Guide](https://abliteratedhub.com/open-webui)).
- **Estimate Lorebook & Swipe Costs:** [Interactive Token & KV-Cache Cost Calculator](https://abliteratedhub.com/token-calculator).

## License
[MIT](LICENSE)
