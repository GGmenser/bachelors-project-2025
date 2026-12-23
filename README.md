# 🏠 Monochrome: Modular Homes Web App

Bachelor's thesis project (2025). A website for **Monochrome**, a Romanian modular house company, with an interactive 3D globe and an AI assistant.

Click anywhere on the globe and the app finds the location, checks the current weather and asks the assistant to explain the advantages of building a modular house there.

**🔗 Live demo:** [white-island-038e3cb1e.6.azurestaticapps.net](https://white-island-038e3cb1e.6.azurestaticapps.net/)

## 📚 Documentation

The full documentation is in the [`docs`](docs) folder (in Romanian):

- [Thesis (PDF)](https://github.com/GGmenser/bachelors-project-2025/blob/main/docs/Lucrare%20Licenta%20-%20Hagatis%20Dranca%20Rares-2.pdf)
- [Thesis (Word)](https://github.com/GGmenser/bachelors-project-2025/blob/main/docs/Lucrare%20Licenta%20-%20Hagatis%20Dranca%20Rares-2.docx)
- [Project presentation (PowerPoint)](https://github.com/GGmenser/bachelors-project-2025/blob/main/docs/Prezentare%20Proiect%20Lice%C8%9B%C4%83%20-%20Hagatis%20Dranca%20Rare%C8%99.pptx)

## ✨ Features

- **Interactive 3D globe** with country borders (hold `Ctrl` to zoom)
- **Location and weather lookup** for the selected point
- **AI assistant** that covers climate adaptation, insulation, build time, logistics, permits and maintenance
- **Price estimates** from the floor area, at a base rate of 2,000 EUR/m²
- **Product, about and contact pages**, with a contact form powered by EmailJS

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Browser<br/>React + 3D globe] --> F[Azure Functions]
    U --> E[EmailJS]
    F --> G[OpenCage<br/>geocoding]
    F --> W[OpenWeather]
    F --> AI[Azure OpenAI<br/>or OpenAI]
```

## 🧰 Tech stack

| Area | Technologies |
| --- | --- |
| Front end | React 19, Vite, React Router, Bootstrap |
| 3D | Three.js, react-globe.gl |
| Back end | Azure Functions (Node.js) |
| AI | Azure OpenAI, with OpenAI as fallback |
| Hosting and CI/CD | Azure Static Web Apps, GitHub Actions |

## 🔐 Security

- AI, weather and geocoding keys are read from server-side environment variables
- Security headers: `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`

## 🚀 Run locally

Requirements: Node.js 20 and [Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local).

1. Create `api/local.settings.json` (never commit this file):

```json
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "OPENCAGE_API_KEY": "",
    "OPENWEATHER_API_KEY": "",
    "AZURE_OPENAI_ENDPOINT": "",
    "AZURE_OPENAI_API_KEY": "",
    "AZURE_OPENAI_DEPLOYMENT": ""
  }
}
```

2. Start the API:

```bash
cd api
npm install
func start
```

3. In a second terminal, from the project root, start the front end:

```bash
npm install
npm run dev
```

## 👤 Author

**Rares Hagatis-Dranca** · [GitHub](https://github.com/GGmenser) · [LinkedIn](https://www.linkedin.com/in/rares-hagatis-dranca-08aa06195/)
