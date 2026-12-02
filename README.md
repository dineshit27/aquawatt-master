# AquaWatt — Smart IoT Utility Monitoring Platform

<p align="center">
  <img src="images/aquawattbanner.jpg" alt="AquaWatt Project Banner" width="100%">
</p>

<h3 align="center">Every Drop. Every Watt. Zero Blind Spots.</h3>

<p align="center">
  An IoT-powered platform for monitoring water consumption, understanding resource usage, and turning sensor data into actionable insights through AI.
</p>

<p align="center">
  <a href="https://aquawatt-io.onrender.com/">
    <img src="https://img.shields.io/badge/Live%20Demo-AquaWatt-2563EB?style=for-the-badge" alt="Live Demo">
  </a>
  <img src="https://img.shields.io/badge/IoT-ESP32-000000?style=for-the-badge&logo=espressif" alt="ESP32">
  <img src="https://img.shields.io/badge/AI-Gemini-4285F4?style=for-the-badge&logo=google" alt="Gemini AI">
  <img src="https://img.shields.io/badge/MCP-Integrated-8B5CF6?style=for-the-badge" alt="MCP Integration">
</p>

---

## Overview

AquaWatt is a full-stack IoT utility monitoring platform designed to help users understand their water and electricity usage through connected hardware, a web dashboard, analytics, and AI-powered assistance.

The project combines IoT hardware with cloud infrastructure to collect, manage, and visualize utility data. It aims to make resource consumption easier to understand while providing insights that can support more efficient usage and conservation.

Beyond conventional monitoring, AquaWatt integrates an AI assistant and a Model Context Protocol (MCP) server, allowing supported utility data and analytical tools to be accessed by compatible AI clients.

## Key Features

| Feature | Description |
|---|---|
| 💧 Water Monitoring | Tracks water flow and consumption using connected flow-sensor hardware. |
| 📊 Usage Analytics | Visualizes consumption data, trends, and historical insights. |
| 🖥️ IoT Dashboard | Centralized dashboard for utility data and device information. |
| 📡 Device Monitoring | View registered devices and available device status and readings. |
| 🤖 AI Assistant | AI-powered assistance for understanding utility usage and platform data. |
| 🔍 Water Usage Analysis | Analyzes water consumption patterns and provides insights. |
| 🚨 Leak Insights | Provides explainable analysis to identify potentially unusual water usage. |
| ⚡ Electricity Monitoring | Electricity monitoring integration with hardware currently undergoing calibration and validation. |
| 🔗 MCP Integration | Exposes supported AquaWatt data and tools to compatible AI clients through MCP. |
| 📈 Sustainability Reports | Generates utility and sustainability summaries from available data. |
| 🔐 Authentication | User authentication with supported email and OAuth providers. |
| 🌐 Cloud Deployment | Deployed web platform with backend API and MCP endpoint. |

## Architecture

```mermaid
flowchart TD
    A[IoT Sensors] --> B[ESP32]
    B --> C[Wi-Fi Connectivity]
    C --> D[AquaWatt Backend]
    D --> E[Supabase Database]
    D --> F[Analytics & Processing]
    E --> G[Web Dashboard]
    F --> G
    F --> H[AI Assistant]
    D --> I[MCP Server]
    I --> J[Compatible AI Clients]
    H --> G
```

## Hardware

### Current Hardware Setup

| Component | Purpose | Status |
|---|---|---|
| ESP32 DevKit | IoT controller and connectivity | Integrated |
| FS-S401 Water Flow Sensor | Water flow measurement | Verified working |
| INA219 Current/Power Sensor | Electricity measurement integration | Calibration pending |
| 16×2 LCD Display | Local display output | Integrated |

### Hardware Status

- Water-flow readings have been verified using the FS-S401 sensor.
- ESP32 is used as the IoT controller.
- INA219 integration is present, but electricity readings are not yet calibrated and validated.
- Electricity analytics are therefore dependent on validated sensor data becoming available.

> AquaWatt currently does not claim validated household AC electricity measurements or complete electrical monitoring accuracy.

## AI & MCP Integration

AquaWatt integrates AI capabilities and an MCP server to make utility data and supported analytical operations accessible to AI-powered workflows.

### MCP Capabilities

The MCP server exposes supported tools including:

- Device status and device listing
- Latest sensor readings
- Water consumption retrieval
- Water usage analysis
- Water consumption comparisons
- Possible leak analysis
- Electricity data retrieval when available
- Electricity usage analysis when supported by validated readings
- Active alerts
- Sustainability reports
- Utility overview

### MCP Endpoint

```text
https://aquawatt-io.onrender.com/mcp
```

The endpoint supports authenticated MCP connections for compatible clients.

### MCP Resources

Available resources provide access to supported information such as:

- Device information
- Hardware status
- Device-specific readings
- Water usage data
- Daily consumption information
- Alerts

### MCP Prompts

AquaWatt also includes prompts designed for utility analysis and reporting, including:

- Daily Resource Briefing
- Water Anomaly Review
- Electricity Readiness Check
- Sustainability Coach
- Facility Audit Summary

These integrations allow AquaWatt to move beyond a conventional dashboard toward an AI-accessible utility monitoring platform.


## 🛠️ Technology Stack

### 🎨 Frontend
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

### ⚙️ Backend
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
</p>

### 🗄️ Database & Authentication
<p>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Row_Level_Security-2E8B57?style=for-the-badge" />
</p>

### 🤖 AI & Integrations
<p>
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Model_Context_Protocol-6E56CF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI_Assistant-2563EB?style=for-the-badge&logo=openai&logoColor=white" />
</p>

### 🔌 Hardware & Connectivity
<p>
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/FS--S401-Water_Flow_Sensor-0D9488?style=for-the-badge" />
  <img src="https://img.shields.io/badge/INA219-Power_Sensor-F59E0B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/16x2_LCD-Display-475569?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Wi--Fi-Connectivity-0284C7?style=for-the-badge&logo=wifi&logoColor=white" />
</p>

### ☁️ Deployment & Hosting
<p>
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" />
  <img src="https://img.shields.io/badge/Cloud_Deployment-2563EB?style=for-the-badge&logo=icloud&logoColor=white" />
</p>

## Screenshots

<!-- Replace or update these paths with the latest screenshots from the deployed platform. -->

<p align="center">
  <img src="images/home.png" alt="AquaWatt Website" width="48%">
  <img src="images/hardware.jpg" alt="AquaWatt H/W Prototype" width="48%">
</p>

<p align="center">
  <img src="images/dashboard.jpg" alt="AquaWatt Water Monitoring Prototype" width="48%">
</p>

## Getting Started

### Prerequisites

- Node.js
- Bun or npm
- Supabase project
- Google Gemini API key (for AI features)
- Hardware components (optional for local software development)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/dineshit27/aquawatt-master.git
```

2. Navigate to the project directory:

```bash
cd aquawatt-master
```

3. Install dependencies:

```bash
bun install
```

Alternatively, use npm if supported by the project's package configuration:

```bash
npm install
```

4. Configure environment variables using the provided example:

```bash
cp .env.example .env
```

5. Configure the required environment variables for your local environment.

> Never commit API keys, database credentials, authentication secrets, or private tokens.

6. Start the development server using the available project scripts:

```bash
bun run dev
```

Refer to the project configuration for the exact development and production scripts.

## Environment Configuration

AquaWatt requires environment configuration for services such as:

- Supabase URL and keys
- AI provider API key
- Backend configuration
- Application URL
- Authentication configuration

Use `.env.example` as the reference for the exact environment variable names.

## Project Structure

```text
aquawatt-master/
├── components/
├── docs/
├── lib/
├── public/
├── server/
├── src/
├── supabase/
├── tests/
├── .env.example
├── README.md
└── package.json
```

> The structure above is a simplified overview. Actual directories and files may change as the project evolves.

## Roadmap

- [x] Full-stack utility monitoring platform
- [x] Water flow sensor integration
- [x] ESP32 hardware integration
- [x] Web dashboard and analytics
- [x] User authentication
- [x] AI-powered utility assistant
- [x] MCP server integration
- [x] MCP tools, resources, and prompts
- [x] Cloud deployment
- [ ] INA219 calibration and validated electricity measurements
- [ ] Expanded hardware validation
- [ ] Improved utility analytics and reporting
- [ ] Additional IoT integrations

## Project Goals

AquaWatt is being developed around three core goals:

**Monitor** — Collect and visualize available utility consumption data through IoT-connected hardware.

**Understand** — Transform raw readings into useful analytics, comparisons, and AI-assisted insights.

**Conserve** — Help users make more informed decisions about resource usage and sustainability.

## Live Demo

Explore the deployed platform:

**[https://aquawatt-io.onrender.com/](https://aquawatt-io.onrender.com/)**

Some hardware-dependent features may be limited by the availability and calibration of physical sensors.

## Contributing

Contributions, suggestions, bug reports, and ideas are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

```bash
git checkout -b feature/your-feature-name
```

## Contact

**Dinesh M**

- GitHub: [@dineshit27](https://github.com/dineshit27)
- LinkedIn: [Dinesh M](https://www.linkedin.com/in/m-dinesh-d30/)
- Email: m.dinesh.it27@gmail.com

---

<p align="center">
  Built with ❤️, IoT, AI, and a passion for sustainable technology.
</p>
