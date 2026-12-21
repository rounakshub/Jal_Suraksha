# 💧 Jal Suraksha
### AI-Powered Water Quality Monitoring & Public Health Early Warning Platform

**Connecting community health reports, water-quality indicators, and artificial intelligence to support early identification of potential waterborne disease outbreaks.**

![Next.js](https://img.shields.io/badge/Next.js-15.3.3-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)
![Firebase](https://img.shields.io/badge/Firebase-10.12.3-orange?style=for-the-badge&logo=firebase)
![Genkit](https://img.shields.io/badge/Google_Genkit-1.14.1-blue?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-8E75B2?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 01. Project Overview

Access to safe drinking water and timely identification of waterborne diseases remain important public-health challenges, particularly in rural and underserved communities.

Traditional reporting mechanisms can make it difficult to identify emerging health patterns, correlate symptoms with water-quality conditions, and communicate potential risks quickly.

**Jal Suraksha** is an AI-assisted public-health monitoring platform designed to bring these activities into a unified digital environment.

The application collects community health reports alongside water-quality observations, processes relevant information using AI-powered analysis, and provides tools for identifying potential outbreak hotspots and generating risk assessments.

By combining structured reporting, real-time data synchronization, and generative AI, the platform aims to support faster information gathering and more informed public-health monitoring.

## 02. Core Objectives

- Establish a centralized platform for community health and water-quality reporting.
- Identify potential disease outbreak patterns through AI-assisted analysis.
- Evaluate regional outbreak risk using health, environmental, and water-quality information.
- Generate alerts for areas requiring further investigation.
- Make reporting and public-health awareness more accessible through multilingual support.
- Provide a unified dashboard for reviewing reports and monitoring emerging situations.

---

## 03. Key Functional Modules

### 🏥 Community Health Reporting

A dedicated reporting interface allows users to submit information about potential health and water-quality concerns.

Collected information includes:

- Reporter identification.
- Village or geographical area.
- Reported symptoms.
- Number of affected individuals.
- Water pH measurements.
- Water turbidity measurements.
- Additional observations and descriptions.

Submitted reports are stored in Firebase Cloud Firestore and synchronized with the application through real-time listeners.

### 🧠 AI-Based Outbreak Risk Assessment

The platform integrates Google Gemini through Genkit to evaluate potential public-health risks.

The risk prediction workflow considers four major dimensions:

| Assessment Parameter | Weight |
|---|---:|
| Symptom Severity & Case Numbers | 40% |
| Water Quality | 30% |
| Environmental Factors | 20% |
| Geographic Concentration | 10% |

The AI workflow produces:

- A numerical risk score between 0 and 100.
- An explanatory assessment of the identified risk factors.
- Context-specific recommendations.
- Language-based output support.

The prediction interface also supports direct submission of regional health reports, water-quality information, and seasonal conditions for assessment.

### 🚨 Intelligent Alert Generation

Jal Suraksha includes an AI-powered alert generation workflow that examines submitted reports to identify potential outbreak situations.

The analysis considers:

- Concentration of cases within a village.
- Report frequency and case numbers.
- Severity of reported symptoms.
- Water-quality irregularities.
- Multiple reports originating from the same geographical area.

Generated alerts contain:

| Attribute | Description |
|---|---|
| Alert ID | Unique alert identifier |
| Village | Potentially affected location |
| Severity | Low, Medium, or High |
| Status | Open, Investigating, or Closed |
| Reports | Number of associated reports |
| Time | Alert generation time |

The alert management interface also provides search, severity filtering, and status filtering.

### 📩 AI-Powered SMS Report Analyzer

To explore reporting through conventional mobile communication, the platform includes an SMS analysis module.

It uses Gemini-powered structured extraction to interpret unformatted SMS messages and identify relevant reporting information.

Supported information includes:

- Village or location.
- Symptoms.
- Water pH.
- Turbidity.
- Number of reported cases.
- Reporter identity or IoT sensor identification.

The extracted information is returned in a structured format, making it easier to process reports originating from low-tech communication channels.

### 📊 Monitoring Dashboard

The central dashboard provides an overview of the collected information and analysis results.

Its interface includes:

- Total report statistics.
- Active alert indicators.
- Average water pH.
- Average turbidity.
- Report visualization.
- Recent alert information.
- Outbreak simulation functionality.
- Quick AI-based risk assessment.

The dashboard is designed to provide a consolidated view of community health reporting and potential water-quality concerns.

### 🌍 Multilingual Accessibility

The application incorporates a language management system to make its interface more accessible.

Currently supported interface languages include:

| Language | Code |
|---|---|
| English | en |
| Bengali | bn |
| Assamese | as |
| Bodo | brx |

The AI risk assessment workflow also accepts a requested response language, allowing generated summaries and recommendations to follow the selected language.

### 📢 Community Awareness & Campaign Management

A dedicated awareness module provides an interface for organizing public-health awareness campaigns.

Features include:

- Campaign creation.
- Campaign information cards.
- Campaign detail views.
- Language-based filtering.
- Awareness content organization.

This module is intended to support communication around safe drinking water, hygiene, and preventive public-health practices.

---

## 04. Application Architecture

Jal Suraksha follows a component-based architecture built around Next.js, Firebase, and Google Genkit.

The application separates its user interface, data management, authentication, and AI processing responsibilities.

```text
                 ┌──────────────────────┐
                 │      USER INPUT      │
                 │                      │
                 │ Health Reports       │
                 │ Water Quality Data   │
                 │ SMS Reports          │
                 │ Regional Information │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │    NEXT.JS FRONTEND  │
                 │                      │
                 │ Dashboard            │
                 │ Reporting Interface  │
                 │ Alert Management     │
                 │ Risk Prediction      │
                 └──────────┬───────────┘
                            │
                ┌───────────┴────────────┐
                │                        │
                ▼                        ▼
       ┌─────────────────┐     ┌──────────────────┐
       │ FIREBASE        │     │ GOOGLE GENKIT    │
       │                 │     │                  │
       │ Authentication  │     │ Gemini 2.5 Flash │
       │ Cloud Firestore │     │ AI Workflows     │
       │ Offline Cache   │     │ Structured Output│
       └────────┬────────┘     └────────┬─────────┘
                │                       │
                ▼                       ▼
       ┌─────────────────┐     ┌──────────────────┐
       │ Report Storage  │     │ Risk Assessment  │
       │ Data Sync       │     │ Alert Generation │
       │ User Sessions   │     │ SMS Extraction   │
       └─────────────────┘     │ Outbreak Simulation│
                               └─────────┬────────┘
                                         │
                                         ▼
                              ┌────────────────────┐
                              │   RESULT OUTPUT    │
                              │                    │
                              │ Risk Scores        │
                              │ Potential Alerts   │
                              │ Recommendations    │
                              │ Structured Reports │
                              └────────────────────┘
```

---

## 05. AI Implementation

The project uses Google Genkit to define structured AI workflows with schema-based inputs and outputs.

Four dedicated AI flows are implemented:

| AI Workflow | Implementation |
|---|---|
| Risk Prediction | `risk-prediction-flow.ts` |
| Alert Generation | `alert-generation-flow.ts` |
| SMS Report Analysis | `sms-report-analysis.ts` |
| Outbreak Simulation | `simulate-outbreak-flow.ts` |

### Model Configuration

The application uses:

**Google Gemini 2.5 Flash**

Configured through the Genkit Google AI plugin.

```typescript
import { genkit } from 'genkit';
import { googleAI } from '@genkit-ai/googleai';

export const ai = genkit({
  plugins: [googleAI()],
  model: 'googleai/gemini-2.5-flash',
});
```

Zod schemas are used to define structured input and output formats for the AI workflows.

This helps maintain predictable data structures when generating risk assessments, alerts, and extracted SMS information.

---

## 06. Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 15 | Application framework |
| React 18 | User interface development |
| TypeScript | Type-safe application development |
| Tailwind CSS | Styling and responsive layouts |
| shadcn/ui | Reusable interface components |
| Firebase Authentication | User authentication |
| Firebase Cloud Firestore | Report storage and synchronization |
| Google Genkit | AI workflow orchestration |
| Gemini 2.5 Flash | AI-powered analysis |
| Zod | Schema validation |
| React Hook Form | Form management |
| Recharts | Data visualization |
| Lucide React | Interface icons |
| Next Themes | Theme management |

---

## 07. Repository Structure

```text
Jal_Suraksha/
│
├── src/
│   │
│   ├── ai/
│   │   ├── flows/
│   │   │   ├── alert-generation-flow.ts
│   │   │   ├── risk-prediction-flow.ts
│   │   │   ├── simulate-outbreak-flow.ts
│   │   │   └── sms-report-analysis.ts
│   │   │
│   │   ├── genkit.ts
│   │   └── dev.ts
│   │
│   ├── app/
│   │   ├── alerts/
│   │   ├── awareness/
│   │   ├── login/
│   │   ├── prediction/
│   │   ├── reports/
│   │   ├── settings/
│   │   ├── sms-analyzer/
│   │   ├── users/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── alerts-table.tsx
│   │   ├── app-header.tsx
│   │   ├── dashboard-nav.tsx
│   │   ├── reports-chart.tsx
│   │   └── sms-analyzer.tsx
│   │
│   ├── context/
│   │   ├── AuthContext.tsx
│   │   ├── I18nContext.tsx
│   │   └── ReportsContext.tsx
│   │
│   ├── hooks/
│   └── lib/
│       ├── firebase.ts
│       ├── campaigns-data.ts
│       └── utils.ts
│
├── docs/
│   └── blueprint.md
│
├── public/
│   └── manifest.json
│
├── package.json
├── package-lock.json
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

---

## 08. Getting Started

### Prerequisites

Make sure the following are installed:

- Node.js (compatible with Next.js 15).
- npm.
- Git.
- Firebase project with Authentication and Cloud Firestore enabled.
- Google AI API key for Gemini access.

### Step 1: Clone the Repository

```bash
git clone https://github.com/rounakshub/Jal_Suraksha.git

cd Jal_Suraksha
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env.local` file in the project root.

Add your Google AI API key:

```env
GOOGLE_GENAI_API_KEY=your_google_ai_api_key
```

The Firebase client configuration is currently defined in:

```text
src/lib/firebase.ts
```

For production deployments, move Firebase configuration into appropriately named public environment variables and configure the required Firebase security rules.

### Step 4: Start the Development Server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:9002
```

### Step 5: Start the Genkit Development Environment

In a separate terminal:

```bash
npm run genkit:dev
```

For automatic flow reloading during development:

```bash
npm run genkit:watch
```

### Step 6: Production Build

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

---

## 09. Data Management & Authentication

Firebase provides the application's authentication and report-storage infrastructure.

### Authentication

The login interface supports:

- Email and password authentication.
- Phone number authentication through OTP.
- Firebase authentication state monitoring.

### Cloud Firestore

The ReportsContext manages report operations.

Implemented capabilities include:

- Adding new health reports.
- Retrieving stored reports.
- Listening for real-time database updates.
- Maintaining synchronized application state.

### Offline Persistence

Firestore IndexedDB persistence is enabled to support local caching and improve data availability when network connectivity is interrupted.

Actual offline submission and synchronization behaviour should be validated against the configured Firebase environment.

---

## 10. Future Development

Jal Suraksha establishes a foundation for AI-assisted community health surveillance. The following improvements could extend its capabilities:

- Geographic outbreak visualization using interactive maps.
- Automated GPS-based reporting and location clustering.
- Integration with IoT water-quality monitoring devices.
- Dedicated SMS gateway integration for automated report ingestion.
- Firebase Cloud Messaging for regional emergency notifications.
- Automated anomaly detection using configurable time-window thresholds.
- Role-based access control for administrators, ASHA workers, and healthcare officials.
- Advanced historical analytics and outbreak trend forecasting.
- Automated report exports in PDF and CSV formats.
- Enhanced offline-first reporting and synchronization.

---

## 11. Important Disclaimer

Jal Suraksha is an experimental public-health monitoring and decision-support project.

AI-generated risk scores, recommendations, and alerts are intended to assist information analysis and should not be interpreted as confirmed medical diagnoses, laboratory findings, or official outbreak declarations.

All potential health emergencies and water-quality concerns must be independently verified by qualified public-health professionals and appropriate testing authorities.

---

## 12. License

This project is distributed under the MIT License.

---

<div align="center">

### JAL SURAKSHA

**Safer Water. Healthier Communities. Smarter Monitoring.**

*Leveraging technology and artificial intelligence to support proactive public-health surveillance.*

</div>
