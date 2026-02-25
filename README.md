<div align="center">
  
  # 🧠 Second Brain (Project Phoenix) 
  
  <p align="center">
    <strong>A lightning-fast, highly intelligent personal knowledge management system.</strong>
    <br />
    Capture ideas effortlessly, visualize connections, and chat directly with your thoughts.
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/React-18.x-blue?style=for-the-badge&logo=react" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
    <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  </p>
</div>

<br />

> 💡 **Project Phoenix** is built to eliminate the friction in your workflow. It acts exactly as you want a "Second Brain" to act: fast, reliable, and deeply interconnected.

---

## ✨ Core Features

*   **⚡ Frictionless Capture:** Write down thoughts, meeting notes, or fleeting project ideas instantly.
*   **🕸️ Interactive Knowledge Graph:** Explore the web of your ideas. The system maps your notes on a beautiful, 2D force-directed physics graph. 
*   **🤖 "Ask Your Brain" (AI Chat):** Chat with your knowledge base. Powered by OpenAI, the built-in assistant strictly references your notes to answer questions.
*   **🔗 Auto-Linking Engine:** Say goodbye to isolated notes! The system analyzes keywords and context, automatically generating links between related entries to uncover hidden connections.
*   **📚 Elegant Library:** Search, filter, and organize your expanding database with an aesthetic and modern user interface.

<br />

## 🛠️ The Technology Stack

This application is engineered as a modern, full-stack monorepo maximizing developer experience and performance:

### 🎨 Frontend
| Tech | Purpose |
| ---- | ------- |
| **React 18** + **Vite** | Blazing fast client-side application |
| **TypeScript** | End-to-end type safety |
| **Tailwind CSS** + **Shadcn UI** | Exquisite, accessible, and responsive components |
| **Framer Motion** | Silky smooth micro-animations and page transitions |
| **React Force Graph** | Interactive canvas rendering for the knowledge graph |
| **TanStack Query** | Flawless asynchronous state management & caching |

### ⚙️ Backend
| Tech | Purpose |
| ---- | ------- |
| **Node.js** + **Express** | Fast, flexible API routing and server logic |
| **Drizzle ORM** | Type-safe, high-performance database querying |
| **PostgreSQL** | Robust persistence layer for notes and links |
| **OpenAI API** | Natural language processing mapping your exact keywords to vector-like contexts (RAG) |

<br />

## 🚀 Quick Start Guide

Ready to spin up your Second Brain? Follow these simple steps.

### 📋 Prerequisites
Make sure you have these installed:
*   [Node.js](https://nodejs.org/) (v18 or higher)
*   A running **PostgreSQL** database instances
*   An **OpenAI API Key**

### 💻 Installation

**1. Clone the repository**
```bash
git clone <your-repo-url>
cd <repository-name>
```

**2. Install all dependencies**
```bash
npm install
```

**3. Configure Environment Variables**
Create a `.env` file in the root folder and add your specific credentials:
```env
DATABASE_URL="postgresql://user:password@localhost:5432/second_brain"
AI_INTEGRATIONS_OPENAI_API_KEY="your-openai-api-key"

# (Optional) If you are using a proxy or alternative base URL for OpenAI:
# AI_INTEGRATIONS_OPENAI_BASE_URL="https://api.openai.com/v1"
```

**4. Initialize the Database Schema**
Push the Drizzle ORM schema to shape your target PostgreSQL database:
```bash
npm run db:push
```

**5. Fire it up! 🔥**
Start the application (this runs both the frontend and backend simultaneously):
```bash
npm run dev
```
> 🎉 Your app is now live! Simply open `http://localhost:5000` in your browser.

<br />

## 📁 Architecture Overview

Clean, modular, and easy to navigate structure:

```text
📦 project-root
 ┣ 📂 client                 # ⚛️ React SPA (Managed by Vite)
 ┃ ┣ 📂 src/components       # Reusable UI elements (Shadcn + Radix)
 ┃ ┣ 📂 src/pages            # Core views: Capture, Library, Graph, Chat
 ┃ ┗ 📂 src/lib              # Frontend utilities and query clients
 ┃
 ┣ 📂 server                 # ⚙️ Express Backend API
 ┃ ┣ 📜 index.ts             # Server entry point
 ┃ ┣ 📜 routes.ts            # Core API (CRUD, Search, AI Interaction)
 ┃ ┗ 📜 storage.ts           # Database interaction layer 
 ┃
 ┣ 📂 shared                 # 🤝 Shared Types & Schemas
 ┃ ┗ 📜 schema.ts            # Drizzle definitions & Zod validation
 ┃
 ┣ 📜 drizzle.config.ts      # ORM configurations
 ┗ 📜 package.json           # Dependencies and scripts
```

<br />

## 🧠 Under The Hood: AI & Linking

*   **Smart Linking:** When a note is saved, the engine aggressively scans titles and content across your entire database. When matches are found, it generates an `ai_generated` link—bridging disparate thoughts completely automatically.
*   **Retrieval-Augmented Generation (RAG):** When asking questions in the **Chat** tab, the system extracts the vital keywords, queries the PostgreSQL database for those context markers, and passes the most relevant 5 notes directly into the OpenAI context window. The result? A highly accurate, cited response—with zero hallucinations.

<br />

## 📄 License

This software is licensed under the **MIT License**. Check out the `LICENSE` file for more details.

---
<div align="center">
  <i>Built with ❤️ for focused thinkers and fast builders.</i>
</div>
