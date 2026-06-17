<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4C1D95,40:6C3BD5,80:8B5CF6,100:A78BFA&height=180&section=header&text=Liftmax%20Platform&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Industrial%20Client%20Web%20Solution%20%E2%80%94%20Portfolio%20Version&descAlignY=68&descSize=16&descColor=C4B5FD" width="100%"/>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Status-Portfolio%20Showcase-8B5CF6?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Stack-React%20%2B%20Python-6C3BD5?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge"/>
</div>

---

## ⚠️ Important Notice

> **This is a sanitized portfolio version of a production client project.**
>
> All sensitive data has been removed for security and client confidentiality. This repository exists solely to demonstrate engineering work and is **not** the production codebase.

**Removed for security:**
- ✅ All `.env` files and API credentials
- ✅ Client business data, pricing, and contact information
- ✅ Internal documents and quote templates with real values
- ✅ Database connections and production endpoints
- ✅ Asset files containing client branding under license
- ✅ Internal comments referencing client-specific operations

---

## About the Project

End-to-end web platform and process automation suite originally developed for an industrial equipment company in São Paulo specializing in forklifts and pallet jacks. The full production system covers digital presence, automated PDF document generation, and operational workflow automation — engineered and delivered as a solo freelance engagement.

This showcase demonstrates the architecture, UI engineering, and automation patterns used in the production deployment.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React · Vite · JavaScript |
| Styling | CSS Modules · Custom Design System |
| Backend Automation | Python · ReportLab (PDF generation) |
| Workflow Orchestration | n8n |
| Media Processing | FFmpeg (promotional video pipeline) |
| Deployment | Static hosting |

---

## Architecture Highlights

- **Component-driven SPA** built with modular React components
- **Automated PDF generation pipeline** producing branded business documents with custom typography (Montserrat)
- **Workflow automation** orchestrating recurring business tasks via n8n
- **Strict-layout template engine** for documents requiring exact visual reproduction
- **Secure credential lifecycle management** isolating all secrets via environment variables

---

## Local Setup

```bash
# Install dependencies
npm install

# Copy the environment template
cp .env.example .env

# Add your own values to .env (no real credentials are provided)

# Run the development server
npm run dev
```

> **Note:** A `.env.example` is provided as a configuration template. The actual production environment variables are not included in this repository.

---

## Project Structure

```
lifmax/
├── public/              # Static assets
├── src/
│   ├── components/      # React components
│   ├── pages/           # Route-level views
│   ├── styles/          # Design system & CSS
│   └── utils/           # Helper functions
├── .env.example         # Environment variable template
├── .gitignore           # Excludes secrets and build artifacts
└── package.json
```

---

## Security Practices

This repository follows production security standards:

- No secrets, credentials, or API keys are committed
- `.gitignore` explicitly excludes `.env*`, build artifacts, and local databases
- All sensitive references have been removed from source code and comments
- Client-confidential business logic has been replaced with generic patterns

---

## Author

**Murilo Caniloi Ambrosio**
Full Stack Developer · AI Integration · Process Automation

- 🌐 [GitHub](https://github.com/murilocaniloiambrosio-ai)
- 💼 [LinkedIn](https://linkedin.com/in/murilo-caniloi-06a3a82b7)
- 📧 [murilocaniloi@gmail.com](mailto:murilocaniloi@gmail.com)

---

## License

MIT License — see [LICENSE](LICENSE) for details.

This portfolio version is released under MIT. The production deployment and any client-confidential assets remain under separate agreement with the client.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4C1D95,40:6C3BD5,80:8B5CF6,100:A78BFA&height=100&section=footer" width="100%"/>
</div>
