<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=Ayush%20Garg&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Building%20things%20that%20think.&descAlignY=60&descSize=20" width="100%" />

</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=800&color=A78BFA&center=true&vCenter=true&multiline=true&repeat=true&width=700&height=80&lines=Research+Engineer+%40+BARC+Pragya+%7C+SWE+Intern+%40+CacheAI;GraphRAG+%7C+LLMs+%7C+Full-Stack+%7C+Chess+%E2%99%9F%EF%B8%8F;IEEE+Published+%7C+3rd+Year+CE+%40+NMIMS+MPSTME)](https://git.io/typing-svg)

</div>

---

## ⚡ tldr;

I'm a third-year Computer Engineering student at **NMIMS MPSTME, Mumbai** (GPA: 3.96) who builds things that sit at the boundary between systems and intelligence. Right now I'm doing two things simultaneously that probably shouldn't work together — writing research code for an air-gapped nuclear research cluster and shipping product for an early-stage startup. They do work together, actually. Both are about making machines smarter so people can move faster.

I've been playing chess since I was 7. That's probably relevant.

---

## 🔬 What I'm Building Right Now

### @ [BARC](https://www.barc.gov.in/) — Pragya Research Team
Building a **GraphRAG pipeline for enterprise patent summarization** on the [BigPatent dataset](https://evasharma.github.io/bigpatent/). The constraint: fully air-gapped, offline-only, running on **LLaMA 3.2 3B**. No internet. No OpenAI. No shortcuts.

The interesting parts:
- **spaCy + LLaMA ensemble** for entity extraction — rule-based backbone with neural disambiguation
- Custom **DACS metric** (Domain-Adaptive Coverage Score) for detecting coverage gaps in long documents that ROUGE and BERTScore miss
- Evaluation stack: ROUGE-L, BERTScore (offline), Faithfulness via NLI — all running on cluster without internet

The goal: prove that GraphRAG beats flat RAG on patent summarization, with ablations across 7 architectural dimensions.

### @ [CacheAI](https://github.com/ayushmgarg) — Software Engineering Intern
Building a **B2B recruitment platform** (Next.js + Supabase) — recruiter dashboards, candidate pipelines, interview scheduling, role management. The kind of product where the complexity is invisible to users but very visible in the codebase.

---

## 📄 Published Research

<table>
<tr>
<td width="60">
<img src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Ieee_logo.svg" width="50"/>
</td>
<td>

**IoT-Enabled Sustainable Vaccine Cold Chain Management Using Distributed Computing**  
*IEEE iCONECCT 2025 · Published on IEEE Xplore, April 2026*  
ColdTrace — a distributed IoT system for vaccine cold chain monitoring with edge/fog/cloud architecture, fault-tolerance, and real-time alerting. Built with Vallari Sharma & Urja Singhi.  
[→ View on IEEE Xplore](https://ieeexplore.ieee.org/)

</td>
</tr>
<tr>
<td>
<img src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Ieee_logo.svg" width="50"/>
</td>
<td>

**Cartoon Wizard — Face-Preserving AI Cartoonization**  
*IEEE iCONECCT 2025 · Published on IEEE Xplore, April 2026*  
88% identity accuracy via DeepFace + MediaPipe + Facenet512. Iterative identity preservation across 6 artistic styles.  
[→ cartoon-wizard-facepreserver](https://github.com/ayushmgarg/cartoon-wizard-facepreserver)

</td>
</tr>
</table>

---

## 🛠 Projects Worth Looking At

<table>
<tr>
<td align="center" width="50%">

### 🃏 Poker AI Engine
MCTS + Nash Equilibrium. Plays poker at a level that makes humans question their life choices. Game theory meets probability, implemented from scratch.

</td>
<td align="center" width="50%">

### 🏛️ Mr. Civil
Full grievance redressal system for citizen complaints — the kind of infrastructure project that teaches you more about architectural failure than any textbook.  
[→ View Repo](https://github.com/ayushmgarg/MrCivil_complaint-redressal-system)

</td>
</tr>
<tr>
<td align="center">

### 💬 NexusChat
Real-time chat built for a hackathon. Pressure, deadline, shipped. That's the story.  
[→ View Repo](https://github.com/ayushmgarg/NexusChat)

</td>
<td align="center">

### 🍱 FOODASM
Campus canteen automation — Flutter + Firestore, secure wallet, real-time tracking, AI food recommendations. The project that taught me team velocity matters more than individual brilliance.  
[→ View Repo](https://github.com/ayushmgarg/Foodasm-smart-canteen)

</td>
</tr>
<tr>
<td align="center">

### 🍯 HoneyPot IDS
Decoy services, real-time attack detection, AES-256-GCM encrypted forensic relay with self-destruct. TypeScript. Yes, really.  
[→ View Repo](https://github.com/ayushmgarg/HoneyPot-IDS)

</td>
<td align="center">

### 🤖 Retail Disruption Agent
29-block counter-factual triage architecture on an n8n-style workflow platform. Built at a hackathon. Does exactly what the name says.

</td>
</tr>
</table>

---

## 🧠 Stack

<div align="center">

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**AI / ML / Research**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7C3AED?style=flat-square&logoColor=white)

**Web & App**  
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Infra & Data**  
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=ayushmgarg&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=a78bfa&text_color=c9d1d9&ring_color=a78bfa" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ayushmgarg&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9&langs_count=8" />

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=ayushmgarg&theme=tokyonight&hide_border=true&background=0d1117&stroke=a78bfa&ring=a78bfa&fire=f59e0b&currStreakLabel=a78bfa)](https://git.io/streak-stats)

</div>

---

## 🌱 Beyond the Code

- ♟️ **Chess** — playing since age 7, still losing to engines, still learning from them
- 🎤 **Public Speaking** — Best Promising Speaker, HFS International (representing NMIMS)
- 🤝 **Community** — volunteer at Spark-A-Change Foundation
- 🏙️ **Based in** Mumbai, Maharashtra, India

---

## 📬 Find Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fayush--garg10-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayush-garg10/)
[![LeetCode](https://img.shields.io/badge/LeetCode-ayushg10-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/ayushg10)
[![Chess.com](https://img.shields.io/badge/Chess.com-Play%20Me-81B64C?style=for-the-badge&logo=chess.com&logoColor=white)](https://www.chess.com)
[![Email](https://img.shields.io/badge/Email-reach%20out-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ayushmgarg@gmail.com)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%" />

*"The purpose of a system is what it does."* — Stafford Beer

</div>
