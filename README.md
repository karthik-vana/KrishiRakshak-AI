# KrishiRakshak AI

> Intelligent Crop Health Diagnosis & Advisory System — *IBM Granite & Watsonx AI Powered*

[![GitHub Repo](https://img.shields.io/badge/GitHub-karthik--vana/KrishiRakshak--AI-181717?logo=github)](https://github.com/karthik-vana/KrishiRakshak-AI)
[![IBM University Engagement](https://img.shields.io/badge/IBM-University_Engagement-052FAD?logo=ibm)](https://www.ibm.com/watsonx)
[![Granite Models](https://img.shields.io/badge/Model-IBM_Granite_3.3_8B-052FAD?logo=ibm)](https://www.ibm.com/granite)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss)](https://tailwindcss.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**GitHub Repository:** [https://github.com/karthik-vana/KrishiRakshak-AI](https://github.com/karthik-vana/KrishiRakshak-AI)

---

**Problem Statement:** Farmers often observe visible crop symptoms (yellowing, leaf spots, wilting, stunted growth) but many crop problems look similar. Without expert guidance, they may apply wrong pesticides, waste money, damage soil health, and reduce yields.

**KrishiRakshak AI** is a **multi-agent AI-powered crop health assistant** built using **LangFlow, IBM watsonx.ai, and IBM Granite Models**. It helps farmers diagnose crop diseases, detect pest attacks, identify nutrient deficiencies, and receive actionable treatment and prevention recommendations — all from a single photo or conversation.

---

## Table of Contents

- [Problem & Objective](#problem--objective)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Multi-Agent Architecture](#multi-agent-architecture)
- [How It Works](#how-it-works)
- [Novelty & Uniqueness](#novelty--uniqueness)
- [Project Structure](#project-structure)
- [Important Files](#important-files)
- [Quick Start](#quick-start)
- [Deployment](#deployment)
- [Future Scope](#future-scope)
- [License](#license)

---

## Problem & Objective

### The Challenge

Farmers face difficulty differentiating between:
- Fungal infections vs. bacterial diseases
- Insect damage vs. nutrient deficiency
- Environmental stress vs. pest attacks

The *Plantwise Diagnostic Field Guide* emphasizes **process-of-elimination** because many symptoms overlap. Without expert guidance, farmers may:
- Apply wrong pesticide/fertilizer
- Waste money on ineffective treatments
- Damage soil health and crop quality
- Reduce yield and productivity
- Miss early warning signs of serious crop loss

### Our Objective

Build an **AI-powered crop doctor** that helps farmers and agricultural workers:
- Diagnose crop diseases, pest attacks, and nutrient deficiencies
- Analyze symptoms from crop images and descriptions
- Differentiate between biotic and abiotic causes
- Provide simple, farmer-friendly recommendations
- Suggest safe, cost-effective, and sustainable treatments
- Reduce unnecessary pesticide and fertilizer usage
- Improve crop health, decision-making, and productivity

---

## Features

- **AI Chat Assistant** — IBM Watsonx Orchestrate-powered crop advisory chatbot
- **Image Diagnosis** — Upload crop photos for instant disease detection
- **Symptom Analysis** — Describe symptoms for AI-powered diagnosis
- **Treatment Plans** — Step-by-step treatment recommendations (chemical, organic, IPM)
- **Prevention Guide** — Proactive crop health tips
- **Health Reports** — Track crop health over time with diagnosis history
- **Dark Mode** — Full dark/light theme support
- **Responsive** — Works beautifully on desktop & mobile
- **Fast** — Built with Next.js 16 + Turbopack
- **Multi-language** — Supports Hindi, English, Tamil, Telugu, and more

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **IBM watsonx.ai** | Model deployment, RAG embeddings, AI governance |
| **IBM Granite Model** (ibm-granite-3-3-8b-instruct) | Natural language reasoning, diagnosis, recommendation generation |
| **LangFlow** | Multi-agent workflow orchestration |
| **RAG (Retrieval-Augmented Generation)** | Grounded diagnosis using Plantwise Field Guide knowledge base |
| **Vector Database (FAISS/Chroma)** | Stores crop disease knowledge embeddings |
| **Next.js 16** | React framework (App Router) |
| **TypeScript** | Type-safe JavaScript |
| **Tailwind CSS 4** | Utility-first styling |
| **Framer Motion** | Animations & transitions |
| **Radix UI** | Accessible primitives |
| **IBM Watsonx Orchestrate** | AI chatbot integration |

---

## Multi-Agent Architecture

The system uses **Agentic AI** with four specialized agents that collaborate like a team of agronomists:

| Agent | Role |
|---|---|
| **Symptom Analysis Agent** | Interprets farmer-described symptoms using process-of-elimination reasoning from the Plantwise knowledge base |
| **Diagnosis Agent** | Differentiates between biotic causes (disease, pests) and abiotic causes (nutrient deficiency, environmental stress) |
| **Treatment Recommendation Agent** | Suggests safe, cost-effective, and sustainable treatments including IPM-based approaches |
| **Prevention & Advisory Agent** | Provides preventive care guidance, seasonal crop management tips, and sustainable farming practices |

### Agentic AI Workflow (LangFlow Components)

1. **Chat Input** — Farmers describe symptoms, upload images, or ask questions
2. **IBM Watsonx AI Agent** — Orchestrates multi-agent diagnosis using IBM Granite models
3. **IBM Granite Model** (ibm-granite-3-3-8b-instruct) — Powers NLP reasoning & generation
4. **RAG Retriever** — Retrieves relevant crop disease info from Plantwise knowledge base in vector DB
5. **File Component** — Loads Plantwise Diagnostic Field Guide PDF into vector DB
6. **Multi-Agent Coordinator** — Routes tasks between the 4 specialized agents
7. **Chat Output** — Displays farmer-friendly results in simple, actionable language

---

## How It Works

1. **Capture or Describe** — Take a photo of the affected crop or describe symptoms
2. **AI Analyzes** — IBM Watsonx-powered AI cross-references thousands of known diseases
3. **Get Treatment Plan** — Receive a detailed diagnosis report with step-by-step recommendations

---

## Novelty & Uniqueness

- **Multi-Agent Crop Diagnosis** — Specialized agents collaborate for expert-level guidance
- **Plantwise Knowledge Base Integration** — Diagnoses grounded in trusted agronomic science
- **RAG-Based Trustworthy Answers** — Retrieves verified field data before generating recommendations
- **Sustainable Farming Recommendations** — Promotes IPM strategies to reduce chemical overuse
- **Farmer-Friendly Explanations** — Complex diagnosis in simple, actionable language
- **Scalable & Enterprise-Ready** — Built on IBM watsonx.ai with IBM Granite models

---

## Project Structure

```
krishirakshak-ai/
├── public/                          # Static assets (icons, images)
├── src/
│   ├── app/
│   │   ├── layout.tsx               # Root layout (fonts, theme, metadata)
│   │   ├── page.tsx                 # Landing page
│   │   ├── globals.css              # Design system & global styles
│   │   ├── chat/
│   │   │   ├── page.tsx             # AI chat page
│   │   │   └── chat-content.tsx     # Chat UI component
│   │   └── diagnosis/
│   │       ├── page.tsx             # Crop diagnosis page
│   │       └── diagnosis-content.tsx # Diagnosis UI component
│   ├── components/
│   │   ├── navbar.tsx               # Sticky navigation bar
│   │   ├── footer.tsx               # Site footer
│   │   ├── theme-provider.tsx       # Dark/light mode provider
│   │   ├── theme-toggle.tsx         # Theme toggle button
│   │   ├── ui/                      # Reusable UI primitives
│   │   │   ├── accordion.tsx, badge.tsx, button.tsx, card.tsx,
│   │   │   ├── input.tsx, textarea.tsx
│   │   ├── sections/                # Landing page sections
│   │   │   ├── hero.tsx, features.tsx, stats.tsx, how-it-works.tsx,
│   │   │   ├── diagnosis-preview.tsx, treatment.tsx, prevention.tsx,
│   │   │   ├── testimonials.tsx, faq.tsx, contact.tsx
│   │   ├── chat/
│   │   │   └── chat-widget.tsx      # IBM Watsonx Orchestrate chat widget
│   │   └── diagnosis/
│   │       ├── image-upload.tsx     # Crop image upload component
│   │       ├── symptom-form.tsx     # Symptom description form
│   │       └── result-card.tsx      # Diagnosis result display
│   └── lib/
│       └── utils.ts                 # Utility functions (cn)
├── package.json                     # Dependencies & scripts
├── tsconfig.json                    # TypeScript configuration
├── postcss.config.mjs               # PostCSS config (Tailwind)
├── app.json                         # IBM Watsonx Orchestrate configuration
├── KrishiRakshak_AI_Presentation.pptx  # Project presentation
└── README.md                        # This file
```

---

## Important Files

| File (GitHub Link) | Purpose |
|---|---|---|
| [`app.json`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/app.json) | IBM Watsonx Orchestrate integration config (Orchestration ID, host URL, agent ID, CRN) |
| [`package.json`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/package.json) | Project dependencies and scripts |
| [`layout.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/app/layout.tsx) | Root layout with metadata, fonts, theme provider |
| [`page.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/app/page.tsx) | Landing page with all sections composed |
| [`globals.css`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/app/globals.css) | Design system variables, Tailwind imports, global styles |
| [`navbar.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/navbar.tsx) | Responsive navigation with mobile menu |
| [`hero.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/sections/hero.tsx) | Hero section with CTA buttons |
| [`features.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/sections/features.tsx) | Feature grid (6 features) |
| [`how-it-works.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/sections/how-it-works.tsx) | 3-step process explanation |
| [`diagnosis-preview.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/sections/diagnosis-preview.tsx) | Sample diagnosis cards |
| [`treatment.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/sections/treatment.tsx) | Treatment plan cards (chemical, organic, IPM) |
| [`faq.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/sections/faq.tsx) | FAQ accordion (8 questions) |
| [`chat-widget.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/chat/chat-widget.tsx) | IBM Watsonx chat widget component |
| [`image-upload.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/diagnosis/image-upload.tsx) | Image upload for crop diagnosis |
| [`symptom-form.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/diagnosis/symptom-form.tsx) | Symptom description form |
| [`result-card.tsx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/krishirakshak-ai/src/components/diagnosis/result-card.tsx) | Diagnosis result card |
| [`KrishiRakshak_AI_Presentation.pptx`](https://github.com/karthik-vana/KrishiRakshak-AI/blob/main/KrishiRakshak_AI_Presentation.pptx) | Project presentation (13 slides) |

---

## Quick Start

### Prerequisites

- **Node.js** 18.18+ (recommended: 20+)
- **npm** 9+

### Installation

```bash
# Clone the repository
git clone https://github.com/karthik-vana/KrishiRakshak-AI.git
cd KrishiRakshak-AI/krishirakshak-ai

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server with Turbopack |
| `npm run build` | Create optimized production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

### IBM Watsonx Configuration

To connect the chatbot to your IBM Watsonx Orchestrate instance, edit [`app.json`](./app.json):

```json
{
  "orchestrationID": "YOUR_ORCHESTRATION_ID",
  "hostURL": "https://YOUR_REGION.watson-orchestrate.cloud.ibm.com",
  "crn": "YOUR_CRN",
  "chatOptions": {
    "agentId": "YOUR_AGENT_ID",
    "agentEnvironmentId": "YOUR_ENV_ID"
  }
}
```

### RAG Pipeline Setup

1. Obtain the **Plantwise Diagnostic Field Guide** PDF
2. Use LangFlow's File Component to ingest the PDF into a vector database (FAISS/Chroma)
3. Configure the RAG Retriever in LangFlow to use the vector store with IBM Granite embeddings

---

## Deployment

### Deploy to Vercel (Recommended)

```bash
# Push to GitHub
git init
git add .
git commit -m "Initial commit: KrishiRakshak AI"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/KrishiRakshak-AI.git
git push -u origin main
```

Then go to [vercel.com](https://vercel.com), import the repository, and deploy. Vercel auto-detects Next.js.

### Build for Production

```bash
npm run build    # Create optimized production build
npm run start    # Start production server
```

---

## Future Scope

1. **Image-Based Crop Disease Detection** — CNN-based detection of diseases directly from mobile phone crop images
2. **Drone-Based Crop Monitoring & IoT Integration** — Drone imagery and IoT soil/weather sensors for real-time field-scale monitoring
3. **Weather-Aware Recommendations** — Real-time climate data integration for disease risk alerts and adaptive treatment guidance
4. **Regional Language Support & Voice Interface** — Telugu, Hindi, and other Indian language support
5. **Yield Prediction & Crop Planning** — Historical crop health data and environment inputs to predict yields and guide seasonal planning

---

## Pages

| Route | Description |
|---|---|
| `/` | Landing page (hero, features, how-it-works, diagnosis preview, treatment, prevention, testimonials, FAQ, contact) |
| `/chat` | Full-page AI chat assistant powered by IBM Watsonx Orchestrate |
| `/diagnosis` | Crop diagnosis tool (image upload + symptom form + result card) |

---

## Design System

- **Primary Colors:** Emerald green tones (#059669 → #34D399)
- **Accent Colors:** Amber/gold (#F59E0B → #FBBF24)
- **Typography:** Inter (body) + Outfit (headings)
- **Effects:** Glassmorphism, gradient text, smooth animations
- **Dark Mode:** Full dark/light theme with system preference detection

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  Built with ❤️ for Indian farmers<br />
  <strong>KrishiRakshak AI</strong> — Protecting Harvests, One Field at a Time 🌾
</p>

<p align="center">
  <a href="https://github.com/karthik-vana/KrishiRakshak-AI">GitHub Repository</a> &bull;
  <a href="https://github.com/karthik-vana/KrishiRakshak-AI/issues">Report Issue</a>
</p>
