<h1 align="center">Hi, I'm Shan 👋</h1>

<p align="center">
  CS student at BMCC (CUNY) · Undergraduate researcher · Team lead, AI Smart Glasses (NSF-funded)
</p>

<p align="center">
  I build real-time systems end to end: device to backend to the screen a person uses.<br>
  Next: trading and market infrastructure.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shanhtetsan29/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:shanhtetsan29@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

---

## 🕶️ AI Smart Glasses · real-time backend

<img src="https://raw.githubusercontent.com/shanhtetsan/ai-glasses-research/main/docs/figures/inside_real.png" width="620" alt="The glasses and their parts: heat sensor, camera, motion sensor, Wi-Fi computer (ESP32-S3) and a portable battery">

Glasses for blind and low-vision walkers. An ESP32 streams camera, thermal and motion data over
WebSockets to a FastAPI backend on Fly.io, which talks to Gemini Live and sends spoken guidance
back through an iPhone app I wrote in Swift.

- About **90% task success** so far in indoor navigation tests with blind users at VISIONS (NYC).
- Gemini sessions end after ~10 minutes, so the backend sends a frame every 0.75 s and reconnects before the cutoff.
- Every question, frame and answer is written to disk first and uploaded after the session, so a bad network can't lose study data.

**Python · FastAPI · WebSockets · Swift · C++ (ESP32) · Fly.io**
&nbsp;→ [ai-glasses-research](https://github.com/shanhtetsan/ai-glasses-research)

---

## 📊 Research Platform · full-stack dashboard

The study dashboard for the glasses: start a session, see whether data is still arriving
(LIVE / SLOW / STALE), then review every question and answer with its latency and tag what went wrong.

- Ingest API with per-session tokens, request validation and per-event results.
- 11-table Postgres schema; camera keyframes kept in private storage, not the database.

**Next.js · React · TypeScript · PostgreSQL · Prisma · Zod**
&nbsp;→ [ai-glasses-research-platform](https://github.com/shanhtetsan/ai-glasses-research-platform)

---

## 🗣️ Screen Agent · React + TypeScript

A Chrome extension that lets blind and low-vision users browse websites by talking to it.
Ask in plain English and it reads the page or clicks and types for you. The AI runs inside
the browser, so nothing leaves the user's computer.

- **84.6% task completion** in our spring pilot; rebuilt in React + TypeScript over the summer.
- Small components, one shared store and custom hooks (voice input, the agent, screen-reader announcements).
- The AI's replies are checked before the extension acts on them. 700+ tests.

**React · TypeScript · Chrome Extension · in-browser AI (WebLLM)**
&nbsp;→ [screen-agent](https://github.com/shanhtetsan/screen-agent)

---

## 🛒 Sell Me A Pen · real-time marketplace (team project)

A marketplace for CUNY students with listings, chat, video calls and Stripe checkout.
I built the real-time parts: buyer–seller chat with Socket.IO and in-app video calls with WebRTC.

**React · Node/Express · PostgreSQL · Socket.IO · WebRTC**
&nbsp;→ [frontend](https://github.com/Capstone-iii-marketplace/frontend) · [backend](https://github.com/Capstone-iii-marketplace/backend) · [live app](https://frontend-vert-one-e9v7pz4zk4.vercel.app)

---

## 📈 Markets

**Model vs Market:** my Premier League goals model against Kalshi prediction-market prices,
scored in public with Brier scores and walk-forward backtests (no look-ahead).
&nbsp;→ [model-vs-market](https://github.com/shanhtetsan/model-vs-market)

**Order Book:** a C++20 limit order book with price-time priority matching. Built while following
Coding Jesus's series, then debugged on my own setup with AddressSanitizer.
&nbsp;→ [orderbook](https://github.com/shanhtetsan/orderbook)

---

## 🧩 Also

- **Task Agent:** a study planner whose AI runs fully in the browser (React + WebLLM). → [task-agent](https://github.com/shanhtetsan/task-agent)

---

## 🛠️ Tools

**Languages:** Python · JavaScript / TypeScript · C++ · Java · Swift<br>
**Web:** React · Next.js · Node/Express · FastAPI · REST · WebSockets<br>
**Data:** PostgreSQL · Prisma · Sequelize<br>
**Infra:** Fly.io · Vercel · Git
