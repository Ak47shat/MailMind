# 📬 MailMind

**MailMind** is a self-healing automation system that uses LLM agents and LangGraph to optimize email deliverability.  
It rewrites templates, scores spam risk, sends test batches, checks inbox placement, and applies automated fixes until performance thresholds are met.

---

## 🚀 Features

- ✅ AI-powered template optimization  
- 📊 Spam score analysis via SpamAssassin  
- 📬 Seed inbox placement testing (Gmail, Outlook)  
- 🔁 Self-healing remediation loop with LangGraph agents  
- 📈 Streamlit dashboard for campaign insights  
- 🚀 Containerized deployment with Docker  

---

## 🧰 Tech Stack

- Python 3.11  
- LangGraph + OpenAI / Gemini  
- Docker + Docker Compose  
- SpamAssassin + MailHog  
- SMTP + IMAP (smtplib, imaplib)  
- Streamlit + Plotly  
- Redis + Postgres  

---

## 🧠 System Architecture

1. **Template Engine** → Jinja2 + Premailer  
2. **Spam Analyzer** → SpamAssassin container  
3. **Seed Sender** → SMTP + MailHog  
4. **Inbox Checker** → IMAP to Gmail/Outlook  
5. **Bounce Parser** → Regex + suppression list  
6. **Agents** → LangGraph (Template Optimizer + Deliverability Fixer)  
7. **Dashboard** → Streamlit UI  

---

## 🛠️ Getting Started

```bash
# Clone the repo
git clone https://github.com/yourusername/mailmind

# Start containers
docker-compose up

# Run Streamlit dashboard
streamlit run dashboard.py

## 📊 Demo Campaign

- **Input**: Promotional email template  
- **Spam Score**: 7.2 (initial)  
- **Inbox Placement**: Spam (Gmail), Promotions (Outlook)  
- **Agent Fixes**: Subject rewrite, layout cleanup  
- **Final Score**: 2.1  
- **Inbox Placement**: Inbox (Gmail), Inbox (Outlook)  

---

## ☁️ Deployment

- Dockerized for cloud hosting  
- CI/CD via GitHub Actions  
- Compatible with Render, Railway, AWS ECS  

---

## 🔮 Future Improvements

- Postmaster API integration  
- IP pool switching  
- Real-time bounce tracking  
- Multi-language template support  

---

## 📄 License

MIT License  

---

## 👤 Author

Built by **Akshat** — inspired by real-world email deliverability engineering.
