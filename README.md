<div align="center">
  <br />
    <img src="public/readme/hero.webp" alt="Project Banner">
  <br />

  <div>
    <img src="https://img.shields.io/badge/-Next.js-black?style=for-the-badge&logoColor=white&logo=next.js&color=black"/>
    <img src="https://img.shields.io/badge/-Better Auth-black?style=for-the-badge&logoColor=white&logo=betterauth&color=black"/>
    <img src="https://img.shields.io/badge/-Shadcn-black?style=for-the-badge&logoColor=white&logo=shadcnui&color=black"/>
    <img src="https://img.shields.io/badge/-Inngest-black?style=for-the-badge&logoColor=white&logo=inngest&color=black"/><br/>
    <img src="https://img.shields.io/badge/-MongoDB-black?style=for-the-badge&logoColor=white&logo=mongodb&color=00A35C"/>
    <img src="https://img.shields.io/badge/-CodeRabbit-black?style=for-the-badge&logoColor=white&logo=coderabbit&color=9146FF"/>
    <img src="https://img.shields.io/badge/-TailwindCSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=38B2AC"/>
    <img src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6"/>
  </div>

  <h3 align="center">Signalist — Stock Market App with Alerts, Charts & AI Insights</h3>

  <div align="center">
    <p>Built by <a href="https://github.com/2405Gaurav" target="_blank"><b>Gaurav</b></a></p>
  </div>
</div>

## 📋 <a name="table">Table of Contents</a>

1. ✨ [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔋 [Features](#features)
4. 🤸 [Quick Start](#quick-start)
5. 👨‍💻 [Author](#author)

## <a name="introduction">✨ Introduction</a>

An AI-powered modern stock market application built with Next.js, Shadcn, Better Auth, and Inngest. Track real-time prices, set personalized alerts, explore company insights, and manage watchlists. The admin dashboard allows managing stocks, publishing news, and monitoring user activity, while event-driven workflows power automated alerts, AI-driven daily digests, earnings notifications, and sentiment analysis.

## <a name="tech-stack">⚙️ Tech Stack</a>

- **[Next.js](https://nextjs.org/docs)** - React framework for building full-stack web applications with server-side rendering and API routes

- **[Better Auth](https://www.better-auth.com/)** - Framework-agnostic authentication library for TypeScript with support for email/password, social sign-on, and multi-factor authentication

- **[Shadcn](https://ui.shadcn.com/docs)** - Open-source library of fully customizable, accessible React components

- **[Inngest](https://www.inngest.com/)** - Platform for event-driven workflows and background jobs, enabling reliable automated processes

- **[MongoDB](https://www.mongodb.com/)** - Flexible NoSQL database storing data in JSON-like documents with dynamic schemas

- **[Finnhub](https://finnhub.io/)** - Real-time financial data API providing stock, forex, and cryptocurrency market data

- **[CodeRabbit](https://coderabbit.ai/)** - AI-powered code review assistant for maintaining code quality

- **[TailwindCSS](https://tailwindcss.com/)** - Utility-first CSS framework for building custom, responsive designs

- **[TypeScript](https://www.typescriptlang.org/)** - Statically typed superset of JavaScript for improved code quality

- **[Nodemailer](https://nodemailer.com/)** - Node.js library for sending transactional emails and notifications

## <a name="features">🔋 Features</a>

👉 **Stock Dashboard** - Track real-time stock prices with interactive line and candlestick charts, including historical data, and filter stocks by industry, performance, or market cap

👉 **Powerful Search** - Intelligent search system to quickly find and navigate through stocks

👉 **Watchlist & Alerts** - Create personalized watchlists, set alert thresholds for price changes or volume spikes, and receive instant email notifications

👉 **Company Insights** - Explore detailed financial data including PE ratio, EPS, revenue, recent news, filings, analyst ratings, and sentiment scores

👉 **Real-Time Workflows** - Event-driven processes powered by Inngest for price updates, alert scheduling, automated reporting, and AI-driven insights

👉 **AI-Powered Analytics** - Generate personalized market summaries, daily digests, and earnings report notifications

👉 **Customizable Notifications** - Fine-tune alerts based on watchlists and preferences for a personalized experience

👉 **Admin Dashboard** - Manage stocks, publish news, and monitor user activity and engagement metrics

## <a name="quick-start">🤸 Quick Start</a>

Follow these steps to set up the project locally on your machine.

**Prerequisites**

Make sure you have the following installed:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en)
- [npm](https://www.npmjs.com/) (Node Package Manager)

**Cloning the Repository**
```bash
git clone https://github.com/2405Gaurav/signalist_stock-tracker-app.git
cd signalist_stock-tracker-app
```

**Installation**

Install the project dependencies using npm:
```bash
npm install
```

**Set Up Environment Variables**

Create a new file named `.env` in the root of your project and add the following content:
```env
NODE_ENV='development'
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# FINNHUB
NEXT_PUBLIC_NEXT_PUBLIC_FINNHUB_API_KEY=
FINNHUB_BASE_URL=https://finnhub.io/api/v1

# MONGODB
MONGODB_URI=

# BETTER AUTH
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000

# GEMINI
GEMINI_API_KEY=

# NODEMAILER
NODEMAILER_EMAIL=
NODEMAILER_PASSWORD=
```

Replace the placeholder values with your actual credentials:
- [MongoDB](https://www.mongodb.com/products/platform/atlas-database)
- [Gemini API](https://aistudio.google.com/)
- [Inngest](https://www.inngest.com/)
- [Finnhub](https://finnhub.io/)

**Running the Project**
```bash
npm run dev
npx inngest-cli@latest dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the project.

## <a name="author">👨‍💻 Author</a>

**Gaurav**

- GitHub: [@2405Gaurav](https://github.com/2405Gaurav)

---

<div align="center">
  <p>If you found this project helpful, please consider giving it a ⭐️</p>
</div>
