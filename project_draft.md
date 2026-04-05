# Folio OS — Project Draft
### AI-Powered Portfolio Intelligence Platform for Designer-Engineers
**Final Year Project | B.Tech in AI & Data Science**
**Student:** [Your Name] | **Semester:** 7th–8th | **Duration:** May 2025 – March 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Proposed Solution](#3-proposed-solution)
4. [Target Users](#4-target-users)
5. [System Architecture](#5-system-architecture)
6. [AI & ML Modules — Detailed Breakdown](#6-ai--ml-modules--detailed-breakdown)
   - 6.1 Module 01 — Auto Case Study Generator
   - 6.2 Module 02 — JD Skill-Gap Analyzer
   - 6.3 Module 03 — AI Portfolio Critic
   - 6.4 Module 04 — Collaborator Match Engine
   - 6.5 Module 05 — Portfolio Analytics Dashboard
7. [Tech Stack](#7-tech-stack)
8. [Database Schema](#8-database-schema)
9. [UI/UX Design Plan](#9-uiux-design-plan)
10. [Project Roadmap & Milestones](#10-project-roadmap--milestones)
11. [Research Angle & Paper Scope](#11-research-angle--paper-scope)
12. [Evaluation Metrics](#12-evaluation-metrics)
13. [Risks & Mitigations](#13-risks--mitigations)
14. [Folder Structure](#14-folder-structure)
15. [References & Tools](#15-references--tools)

---

## 1. Project Overview

**Project Name:** Folio OS

**Tagline:** *Your portfolio, understood by AI.*

**One-line description:**
Folio OS is an AI-powered web platform that helps designer-engineers automatically build case studies, identify skill gaps from job descriptions, receive structured AI feedback on their portfolios, and find collaborators — all in one place.

**What this is NOT:**
- Not a portfolio builder like Framer or Webflow
- Not a resume generator
- Not a generic career platform like LinkedIn

**What this IS:**
- An intelligence layer that sits on top of your existing work
- A real AI system with 5 interconnected ML modules
- A data product that improves the more you use it
- A platform designed by and for designer-engineers

**Why it's original:**
No existing tool combines portfolio understanding (vision AI), skill gap analysis (NLP), AI critique (multimodal LLM), peer matching (embedding similarity), and growth analytics in one system targeted at this specific user persona.

---

## 2. Problem Statement

Designer-engineers — students and early-career professionals who work at the intersection of design and engineering — face a unique career challenge that no existing tool addresses.

### 2.1 The Core Pain Points

**Pain 1 — Portfolio confusion**
There is no standard structure for how a designer-engineer should present their work. Design portfolios (Behance-style) focus purely on visuals. Engineering portfolios (GitHub-style) show code but no visual thinking. There is no format for someone who does both.

**Pain 2 — No honest feedback**
Feedback on portfolios is either unavailable (no one to ask), biased (friends say "looks great"), or delayed (waiting for a mentor). There is no structured, always-available critique system.

**Pain 3 — Invisible skill gaps**
Students don't know what skills they're missing for specific job roles until they are rejected. There is no tool that reads a job description and maps it to what's present — and what's absent — in your portfolio.

**Pain 4 — Isolation in a niche**
Designer-engineers are rare. Finding peers who understand both worlds for collaboration, feedback exchange, or project partnerships is extremely difficult through existing platforms.

**Pain 5 — No growth tracking**
There is no way to measure if your portfolio is improving over time, or to track how your skill coverage changes across different types of roles.

### 2.2 Who Feels This

- Final year B.Tech / BDes students applying for product design, UI engineering, or full-stack roles
- Students from streams like AI & DS, CSE, IT, or HCI who also design
- Junior designers who can code, or junior developers who also design
- Estimated addressable user base in India alone: 100,000+ students annually across design-tech hybrid programs

### 2.3 What the Market Looks Like

| Tool | What it does | What it misses |
|---|---|---|
| Behance / Dribbble | Visual portfolio display | No AI, no skill tracking, no engineering context |
| GitHub | Code portfolio | No design, no case studies, no career intelligence |
| LinkedIn | Job applications | No portfolio understanding, no AI feedback |
| Notion portfolio templates | Manual case study building | No AI, no analysis, no matching |
| Resume.io / Kickresume | Resume building | Not a portfolio tool, no skill-gap intelligence |

**Folio OS fills the gap none of them address.**

---

## 3. Proposed Solution

Folio OS is a web application with 5 AI/ML modules that work together to give designer-engineers a complete portfolio intelligence system.

### 3.1 Core Value Proposition

> Upload your work. Get your gaps. Find your people. Watch yourself grow.

### 3.2 The 5 Modules at a Glance

| Module | Name | What it does |
|---|---|---|
| 01 | Auto Case Study Generator | Turns raw uploads (images, PDFs, Figma exports) into structured case studies using vision AI + LLM |
| 02 | JD Skill-Gap Analyzer | Reads any job description and maps it against your portfolio to show exactly what's missing |
| 03 | AI Portfolio Critic | Scores your portfolio on 8 criteria using a multimodal LLM running locally |
| 04 | Collaborator Match Engine | Uses skill embeddings to find designer-engineers whose skills complement yours |
| 05 | Portfolio Analytics | Tracks skill coverage, portfolio views, and improvement score over time |

### 3.3 User Journey (How it flows)

```
Sign up → Build profile with skill tags
    ↓
Upload work (images / PDFs / Figma exports)
    ↓
Module 01 auto-generates a case study draft
    ↓
Module 03 critiques the case study + portfolio
    ↓
Paste a JD → Module 02 shows your skill gaps
    ↓
Module 04 suggests collaborators who fill your gaps
    ↓
Module 05 tracks your progress over time
```

---

## 4. Target Users

### Primary User — The Designer-Engineer Student

**Profile:**
- 3rd or 4th year B.Tech student in AI/DS, CSE, IT, or related stream
- Has Figma skills + some coding ability (HTML/CSS/JS or Python)
- Applying for roles like: Product Designer, UI Engineer, Full-Stack Developer, Design Technologist
- Has work to show but doesn't know how to present it well
- Feels stuck between design and engineering worlds

**What they need:**
- Structure for presenting their hybrid work
- Honest feedback without having to beg mentors
- Clarity on what skills specific companies want
- A community of similar people

### Secondary User — The Junior Professional (0–2 years experience)

**Profile:**
- Just graduated, working their first job or freelancing
- Updating their portfolio for a job switch
- Needs to understand how their current skills align with the next role they want

### Out of scope (for V1):
- Senior designers / engineers (different problems)
- Non-technical designers
- Students outside design-tech overlap

---

## 5. System Architecture

### 5.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        Frontend                          │
│              React + Tailwind CSS + Framer Motion        │
│   Pages: Dashboard / Portfolio / Critique / Match / JD   │
└──────────────────────┬──────────────────────────────────┘
                       │ REST API / WebSocket
┌──────────────────────▼──────────────────────────────────┐
│                    FastAPI Backend                        │
│         Auth │ Upload │ AI Router │ Analytics            │
└──┬──────────┬────────┬────────────┬──────────────────────┘
   │          │        │            │
   ▼          ▼        ▼            ▼
SQLite    File      AI Module    Embeddings
Database  Storage   Pipeline     Store
          (local)   (5 modules)  (FAISS)
```

### 5.2 AI Pipeline Architecture

```
User Upload (image / PDF / URL)
        ↓
  Preprocessing Layer
  (resize, OCR, format normalization)
        ↓
  ┌─────────────────────────────────┐
  │       AI Module Router          │
  │  decides which module(s) to run │
  └──┬──────┬──────┬──────┬────────┘
     ↓      ↓      ↓      ↓
  Module  Module Module  Module
    01      02     03     04
     ↓      ↓      ↓      ↓
  Output aggregated → Analytics DB → Module 05
```

### 5.3 Frontend Pages

| Page | Purpose |
|---|---|
| `/` — Landing | Marketing page — what Folio OS is |
| `/signup` `/login` | Auth |
| `/dashboard` | Overview: score, skills, recent activity, Module 05 charts |
| `/portfolio` | Your case studies — generated + manually added |
| `/case-study/new` | Module 01 — upload and generate |
| `/critique` | Module 03 — run AI critique, see scored feedback |
| `/gap-analyzer` | Module 02 — paste JD, see gap heatmap |
| `/match` | Module 04 — browse and connect with collaborators |
| `/profile/[id]` | Public profile page — shareable portfolio link |
| `/settings` | Skill tags, account settings |

---

## 6. AI & ML Modules — Detailed Breakdown

---

### 6.1 Module 01 — Auto Case Study Generator

**What it does:**
A user uploads raw design work — screenshots, Figma exports, PDF decks, or a mix — and the system automatically generates a structured case study with sections: Problem, My Role, Process, Decisions, Outcome, and Skills Used.

**Why it matters:**
Most students have the work but don't know how to write about it. This removes the blank page problem entirely.

**Technical Approach:**

Step 1 — Upload and preprocess
- Accept: PNG, JPG, PDF, ZIP of images
- Resize images to 1024px max for model input
- For PDFs: convert pages to images using `pdf2image`
- For multi-image uploads: sort by filename, treat as a sequence

Step 2 — Visual understanding
- Run each image through **BLIP-2** (Bootstrapped Language-Image Pre-training) for image captioning
- Model: `Salesforce/blip2-opt-2.7b` — runs on RTX 3050 in ~3GB VRAM
- Output: a text description of each image (e.g. "A Figma wireframe showing a mobile onboarding flow with 4 screens")

Step 3 — Content extraction
- Run **Tesseract OCR** on images to extract any visible text (UI labels, headings, annotations)
- Combine image captions + extracted text into a raw content bundle

Step 4 — Case study generation
- Send raw content bundle to **LLM** (use Claude API via Anthropic — free credits available for students, or Groq's free LLaMA 3.1 endpoint)
- Prompt template:

```
You are an expert portfolio coach for designer-engineers.

Given the following raw content from a student's design project:
{raw_content}

Generate a structured case study with these sections:
1. Project Title (suggested)
2. Problem Statement (what problem does this solve?)
3. My Role (inferred from the work shown)
4. Process (steps taken, based on what's visible)
5. Key Design Decisions (what choices were made and why)
6. Outcome (what was built)
7. Skills Demonstrated (list as tags: e.g. Figma, User Research, Prototyping)

Be honest but constructive. If information is missing, note what the student should add manually.
Format as clean markdown.
```

Step 5 — Editable output
- Render generated markdown in a rich text editor (use **Tiptap** — open source)
- Student can edit, add images, rearrange sections
- Save to database as a case study object

**Models used:**
- BLIP-2 (`blip2-opt-2.7b`) — local, RTX 3050 compatible
- Tesseract OCR — local, CPU
- LLM API (Groq/LLaMA 3.1 70B — free tier, or Claude API)

**Libraries:**
```
transformers, torch, pdf2image, pytesseract, Pillow, requests
```

**Output:**
A fully structured, editable case study that the student owns and can publish to their public profile.

---

### 6.2 Module 02 — JD Skill-Gap Analyzer

**What it does:**
User pastes a job description → NLP pipeline extracts required skills → system compares against skills in the user's portfolio → outputs a visual gap heatmap showing exactly what's present, partial, or missing.

**Why it matters:**
Students apply blindly. This gives them signal before they apply — and tells them what to build next.

**Technical Approach:**

Step 1 — Build a skills taxonomy
- Collect 500–1000 real job descriptions for designer-engineer roles (Product Designer, UI Engineer, Design Technologist, Full-Stack Designer) from LinkedIn, Internshala, Naukri
- Use **spaCy** NER + manual tagging to extract skill mentions
- Build a master taxonomy of ~200 skills organized into categories:

```
Design Skills: Figma, Sketch, Adobe XD, Prototyping, Wireframing,
               User Research, Usability Testing, Design Systems,
               Typography, Motion Design...

Engineering Skills: React, HTML/CSS, JavaScript, Python, Git,
                   REST APIs, SQL, TypeScript, Node.js...

AI/DS Skills: Machine Learning, NLP, Computer Vision, TensorFlow,
              PyTorch, Data Visualization, Pandas, Scikit-learn...

Soft Skills: Communication, Storytelling, Presentation,
             Cross-functional Collaboration...
```

Step 2 — Extract skills from JD
- Input: raw job description text
- Process: spaCy pipeline + custom skill matcher using `PhraseMatcher`
- Also use a zero-shot classifier (`facebook/bart-large-mnli`) to catch skills not in vocabulary
- Output: list of required skills with confidence scores

Step 3 — Extract skills from user portfolio
- When user saves a case study, extract mentioned skills from the "Skills Demonstrated" tags + full text
- Build a user skill profile: `{skill: confidence_level}` where confidence = how many case studies demonstrate it

Step 4 — Gap calculation
- For each required skill in the JD:
  - `STRONG` — skill appears in 2+ case studies
  - `PARTIAL` — skill appears in 1 case study or only mentioned
  - `MISSING` — skill not found in portfolio

Step 5 — Visualization
- Render a **heatmap grid** using Recharts or D3.js
- Color coding: green (strong) → yellow (partial) → red (missing)
- Below heatmap: "What to build next" — specific project suggestions to fill the gaps

**Models used:**
- spaCy (`en_core_web_sm`) — local, CPU
- `facebook/bart-large-mnli` — local, can run on CPU
- Custom `PhraseMatcher` patterns from the skills taxonomy

**Libraries:**
```
spacy, transformers, pandas, recharts (frontend)
```

**Dataset you'll build:**
500+ scraped JDs tagged with skills — this is your own research dataset and a major academic contribution.

---

### 6.3 Module 03 — AI Portfolio Critic

**What it does:**
User submits their portfolio (upload screenshots or share their Folio OS public profile URL) → a multimodal LLM reads it visually and textually → outputs a structured critique scored on 8 criteria with specific, actionable feedback for each.

**Why it matters:**
Honest feedback is the rarest resource for students. This gives it on demand, consistently, at 3am if needed.

**The 8 Scoring Criteria:**

| # | Criterion | What it evaluates |
|---|---|---|
| 1 | Visual hierarchy | Is the layout clear? Does the eye know where to go? |
| 2 | Storytelling | Does each case study tell a complete story with context? |
| 3 | Problem clarity | Is the problem being solved clearly stated? |
| 4 | Process depth | Is the design/engineering process shown, not just the final result? |
| 5 | Skill proof | Are skills claimed actually demonstrated with evidence? |
| 6 | Outcome articulation | Is the impact or result of the work clearly communicated? |
| 7 | Technical credibility | Is there evidence of engineering ability alongside design? |
| 8 | Overall presentation | Is the portfolio coherent, professional, and memorable? |

Each criterion is scored 1–10 with a written explanation and 2–3 specific suggestions.

**Technical Approach:**

Step 1 — Portfolio ingestion
- Option A: User uploads portfolio screenshots (PNG/JPG)
- Option B: System screenshots the user's own Folio OS public profile pages using `playwright` (headless browser)

Step 2 — Multimodal analysis
- Run **LLaVA 1.6** (Large Language and Vision Assistant) locally
- Model: `llava-v1.6-mistral-7b` — fits in ~5GB VRAM on RTX 3050 with 4-bit quantization via `bitsandbytes`
- For each portfolio page: send image + prompt to get structured analysis

Step 3 — Scoring prompt

```
You are a senior portfolio critic for designer-engineers at top tech companies.

Analyze this portfolio page image and the text context provided.

Score the following criterion on a scale of 1-10:
Criterion: {criterion_name}
Definition: {criterion_definition}

Provide:
- Score (1-10)
- What works well (1-2 sentences)
- What needs improvement (1-2 sentences)
- Specific action to fix it (1 concrete suggestion)

Be direct and honest. Do not soften feedback to be nice.
Respond in JSON format.
```

Step 4 — Aggregate and render
- Collect scores across all 8 criteria
- Calculate overall score (weighted average)
- Render as a visual dashboard: radar chart + individual criterion cards
- Track scores over time → shows improvement trajectory in Module 05

**Models used:**
- LLaVA 1.6 (`llava-v1.6-mistral-7b`) — local on RTX 3050, 4-bit quantized
- `bitsandbytes` for quantization

**Libraries:**
```
transformers, torch, bitsandbytes, playwright, Pillow
```

**Note on RTX 3050 compatibility:**
LLaVA 1.6 Mistral 7B in 4-bit quantization requires approximately 4.5–5GB VRAM. The RTX 3050 has 4GB VRAM — this is tight. Fallback option: use **LLaVA via Ollama** (handles memory management automatically) or offload some layers to system RAM (16GB available). Both approaches have been tested on similar hardware configurations.

---

### 6.4 Module 04 — Collaborator Match Engine

**What it does:**
Converts every user's skill profile into a vector embedding, then uses cosine similarity to find users whose skills are complementary — not identical. A designer-engineer who is strong in Figma + React but weak in ML gets matched with someone who is strong in Python + ML but wants to improve their design.

**Why it matters:**
Designer-engineers are rare and isolated. Finding the right collaborator is one of the most valuable things this platform can do for a user's growth.

**Technical Approach:**

Step 1 — Build skill profiles
- Each user has a skill profile: a dictionary of `{skill: score}` where score reflects portfolio evidence strength (0.0 to 1.0)
- Example: `{"Figma": 0.9, "React": 0.7, "Python": 0.4, "ML": 0.2, "Branding": 0.8}`

Step 2 — Generate embeddings
- Use **Sentence-BERT** (`all-MiniLM-L6-v2`) to encode each user's skill profile as a text sentence
- Convert profile dict to a natural language description:
  - `"Strong in Figma, React, Branding. Moderate in Python. Learning ML and data visualization."`
- Encode this sentence → 384-dimensional vector

Step 3 — Complementary matching
- Standard similarity finds people with *similar* skills — wrong goal
- Complementary matching finds people whose strengths fill your weaknesses
- Formula: `complementary_score = cosine_similarity(your_weakness_vector, their_strength_vector)`
- Build a **gap vector** for each user: `gap_vector = 1 - skill_profile_vector` (what you're weak in)
- Match your gap vector against other users' strength vectors

Step 4 — Index and search
- Store all user embeddings in **FAISS** (Facebook AI Similarity Search) — runs on CPU, free, fast
- On match request: compute top-10 complementary users in milliseconds

Step 5 — Match UI
- Display matched users with: name, skills, complementarity score, shared interests
- Allow "collab request" — sends a simple notification
- Users can optionally add a "looking for" tag (e.g. "Looking for: ML engineer for product idea")

**Models used:**
- Sentence-BERT (`all-MiniLM-L6-v2`) — local, CPU, very lightweight (~80MB)
- FAISS — local vector index

**Libraries:**
```
sentence-transformers, faiss-cpu, numpy, scikit-learn
```

---

### 6.5 Module 05 — Portfolio Analytics Dashboard

**What it does:**
Tracks every meaningful signal about the user's portfolio journey over time — critique scores, skill coverage, profile views, gap closure rate — and visualizes it as a growth dashboard.

**Why it matters:**
Improvement is invisible without measurement. This module makes growth tangible and motivating.

**Metrics tracked:**

| Metric | Description | Update trigger |
|---|---|---|
| Overall portfolio score | Weighted average of Module 03 criteria | Each new critique run |
| Skill coverage % | % of skills in user's target role category covered | Each case study added |
| Gap closure rate | How many previously missing JD skills are now present | After re-running Module 02 |
| Case studies published | Total count + growth over time | On publish |
| Profile views | How many people viewed the public profile | Real-time |
| Criterion radar | 8-axis radar chart from Module 03 scores | Each critique |
| Skill trajectory | Line chart: skill coverage over time | Weekly snapshot |

**Technical Approach:**

Step 1 — Data collection
- All module outputs write structured records to SQLite
- Scheduled job (APScheduler) takes weekly snapshots of skill coverage

Step 2 — Analytics computation
- Pure Python + Pandas for aggregation
- No heavy ML needed here — this is clean data engineering

Step 3 — Visualization
- Frontend: **Recharts** (React-based, fully free)
- Charts: line chart (score over time), radar chart (8 criteria), bar chart (skill coverage), heatmap (skill grid)
- Design focus: this dashboard should be the most beautiful page in the app

---

## 7. Tech Stack

### Frontend
| Technology | Purpose | Why |
|---|---|---|
| React 18 | UI framework | Component-based, widely used, you know it |
| Tailwind CSS | Styling | Utility-first, fast to build beautiful UI |
| Framer Motion | Animations | Your motion design background can shine here |
| Recharts | Data visualization | React-native charting, free, beautiful |
| Tiptap | Rich text editor | For editing generated case studies |
| React Router v6 | Routing | Standard |

### Backend
| Technology | Purpose | Why |
|---|---|---|
| FastAPI | API server | Python, async, fast, great docs |
| SQLite + SQLAlchemy | Database | Zero setup, file-based, perfect for solo project |
| FAISS | Vector search | For Module 04 matching |
| APScheduler | Background jobs | Weekly analytics snapshots |
| python-jose | JWT auth | Authentication tokens |

### AI/ML
| Technology | Purpose | Module |
|---|---|---|
| BLIP-2 (`blip2-opt-2.7b`) | Image captioning | 01 |
| Tesseract OCR | Text extraction from images | 01 |
| Groq API (LLaMA 3.1 70B) | Case study generation LLM | 01 |
| spaCy (`en_core_web_sm`) | NLP skill extraction | 02 |
| `facebook/bart-large-mnli` | Zero-shot skill classification | 02 |
| LLaVA 1.6 via Ollama | Multimodal portfolio critique | 03 |
| Sentence-BERT (`all-MiniLM-L6-v2`) | Skill embeddings | 04 |
| Pandas + NumPy | Analytics computation | 05 |

### DevOps / Deployment
| Technology | Purpose |
|---|---|
| GitHub | Version control |
| Render (free tier) | Backend deployment |
| Vercel (free tier) | Frontend deployment |
| Supabase (free tier) | Optional: upgrade from SQLite for production |

### Design Tools
| Technology | Purpose |
|---|---|
| Figma | Full UI/UX design before building |
| After Effects + Lottie | Micro-animations exported as JSON |

**Total cost: ₹0** — every tool, model, and hosting option above is free.

---

## 8. Database Schema

### Users table
```sql
users (
  id          TEXT PRIMARY KEY,
  name        TEXT,
  email       TEXT UNIQUE,
  bio         TEXT,
  avatar_url  TEXT,
  target_role TEXT,
  created_at  DATETIME
)
```

### Case studies table
```sql
case_studies (
  id           TEXT PRIMARY KEY,
  user_id      TEXT REFERENCES users(id),
  title        TEXT,
  content_md   TEXT,
  skills_json  TEXT,   -- JSON array of skill tags
  images_json  TEXT,   -- JSON array of image paths
  is_published BOOLEAN,
  created_at   DATETIME,
  updated_at   DATETIME
)
```

### Critique scores table
```sql
critiques (
  id              TEXT PRIMARY KEY,
  user_id         TEXT REFERENCES users(id),
  case_study_id   TEXT,
  scores_json     TEXT,   -- JSON: {criterion: {score, feedback, suggestion}}
  overall_score   REAL,
  created_at      DATETIME
)
```

### Skill profiles table
```sql
skill_profiles (
  id           TEXT PRIMARY KEY,
  user_id      TEXT REFERENCES users(id),
  skills_json  TEXT,   -- JSON: {skill: confidence_score}
  embedding    BLOB,   -- serialized numpy array
  updated_at   DATETIME
)
```

### JD analyses table
```sql
jd_analyses (
  id           TEXT PRIMARY KEY,
  user_id      TEXT REFERENCES users(id),
  jd_text      TEXT,
  role_title   TEXT,
  gaps_json    TEXT,   -- JSON: {skill: "STRONG"|"PARTIAL"|"MISSING"}
  created_at   DATETIME
)
```

### Analytics snapshots table
```sql
analytics_snapshots (
  id               TEXT PRIMARY KEY,
  user_id          TEXT REFERENCES users(id),
  skill_coverage   REAL,
  portfolio_score  REAL,
  case_study_count INTEGER,
  snapshot_date    DATE
)
```

---

## 9. UI/UX Design Plan

### Design Philosophy
The UI should reflect the user: creative, technical, and serious. Not a startup landing page template. Not a plain admin dashboard. Something that feels like it was designed by someone who *gets* design-engineering.

**Design principles:**
- **Clarity over decoration** — every element earns its place
- **Motion with purpose** — animations communicate state, not just look good
- **Data made beautiful** — charts and scores should feel like design artifacts
- **Accessible by default** — proper contrast, keyboard nav, screen reader support

### Figma File Structure (design before you build)
```
Folio OS — Design System
├── 01 Foundations
│   ├── Color tokens
│   ├── Typography scale
│   ├── Spacing system
│   └── Component library
├── 02 Pages (Desktop)
│   ├── Landing page
│   ├── Dashboard
│   ├── Portfolio view
│   ├── Case study — new (Module 01)
│   ├── AI Critique (Module 03)
│   ├── JD Gap Analyzer (Module 02)
│   ├── Match (Module 04)
│   └── Public profile
├── 03 Pages (Mobile responsive)
└── 04 Prototype flows
```

### Key UI Moments (where design makes the difference)

**Moment 1 — The critique reveal**
When Module 03 finishes analyzing a portfolio, the scores should animate in one by one on the radar chart, with the overall score counting up. This is a designed moment — use Framer Motion.

**Moment 2 — The gap heatmap**
The skill gap grid in Module 02 should feel like a design artifact. Clean grid, meaningful colors, hover states that explain each cell. Use After Effects → Lottie for the loading animation.

**Moment 3 — The case study editor**
After Module 01 generates a case study, the editing experience should feel like Notion meets Linear — clean, fast, typographic. This is where users will spend the most time.

**Moment 4 — The match card**
When Module 04 shows a collaborator match, the card should show both skill profiles side by side, visually — your gaps filled by their strengths. This is a data visualization moment, not just a profile card.

---

## 10. Project Roadmap & Milestones

### Phase 1 — Foundation (May – June 2025)
**Goal:** Working app skeleton with auth, profile, and Figma designs complete.

- [ ] Write this project draft (done — you're reading it)
- [ ] Complete full UI design in Figma (all pages, desktop + mobile)
- [ ] Set up GitHub repo with README
- [ ] Set up React + Tailwind + React Router frontend
- [ ] Set up FastAPI + SQLite + SQLAlchemy backend
- [ ] Implement user auth (signup, login, JWT)
- [ ] Build profile page with skill tag editor
- [ ] Build basic case study view (static, no AI yet)

**Deliverable:** Working app, login works, profile works, Figma designs finalized.

---

### Phase 2 — Module 01 (July 2025)
**Goal:** Auto case study generator working end-to-end.

- [ ] Set up BLIP-2 locally (test on RTX 3050)
- [ ] Build image upload API endpoint
- [ ] Build OCR pipeline with Tesseract
- [ ] Integrate Groq API for LLM generation
- [ ] Build the case study prompt template
- [ ] Integrate Tiptap editor in frontend
- [ ] Connect upload → AI → editor → save flow

**Deliverable:** Upload 3 images, get a full case study draft in the editor.

---

### Phase 3 — Module 02 (August 2025)
**Goal:** JD skill-gap analyzer working with real JD data.

- [ ] Collect and label 500 JDs (2 weeks of scraping)
- [ ] Build skills taxonomy (~200 skills across 4 categories)
- [ ] Set up spaCy + PhraseMatcher pipeline
- [ ] Test zero-shot classifier on unseen JDs
- [ ] Build gap calculation logic
- [ ] Build heatmap visualization in React with Recharts
- [ ] Connect to user's skill profile from case studies

**Deliverable:** Paste any designer-engineer JD, get a skill gap heatmap in <5 seconds.

---

### Phase 4 — Module 03 (September – October 2025)
**Goal:** AI portfolio critic running locally on RTX 3050.

- [ ] Install Ollama + pull LLaVA 1.6 model
- [ ] Test LLaVA on sample portfolio screenshots
- [ ] Build the 8-criteria scoring prompt
- [ ] Build the portfolio ingestion pipeline (upload or screenshot)
- [ ] Build the critique results UI (radar chart + criterion cards)
- [ ] Store critique history in database

**Deliverable:** Submit portfolio screenshots, get a scored critique report in <2 minutes.

---

### Phase 5 — Module 04 + 05 (November – December 2025)
**Goal:** Matching and analytics both functional.

- [ ] Implement Sentence-BERT encoding of skill profiles
- [ ] Set up FAISS index
- [ ] Build complementary matching algorithm
- [ ] Build match UI with side-by-side skill profiles
- [ ] Build collab request notification system
- [ ] Build analytics snapshot scheduler
- [ ] Build dashboard charts (line, radar, bar, heatmap)
- [ ] Connect all modules to analytics

**Deliverable:** Can find collaborators, can see growth over time.

---

### Phase 6 — Polish, Deploy, Research (January – March 2026)
**Goal:** Deployed, real users, paper written.

- [ ] Bug fixes and performance optimization
- [ ] Mobile responsive UI
- [ ] Deploy frontend on Vercel
- [ ] Deploy backend on Render
- [ ] Onboard 20–30 real student beta users from college
- [ ] Collect feedback, run 2 iteration sprints
- [ ] Write research paper (target: 6–8 pages, IEEE format)
- [ ] Create demo video (3–5 minutes — use motion design skills here)
- [ ] Final college presentation

**Deliverable:** Live product, real users, research paper draft, demo video.

---

## 11. Research Angle & Paper Scope

### Paper Title (suggested)
*"Folio OS: A Multimodal AI System for Portfolio Intelligence and Career Skill-Gap Analysis in Designer-Engineer Students"*

### Research Contributions
1. **A novel skills taxonomy** for designer-engineer hybrid roles (collected from real JDs — this is original data)
2. **A multimodal portfolio critique framework** using vision-language models evaluated against human expert feedback
3. **Complementary skill embedding matching** — a new application of Sentence-BERT for peer collaboration, not just semantic similarity
4. **A longitudinal portfolio improvement metric** — measuring skill coverage growth over time

### Evaluation Approach
- Module 02: Compare NLP skill extraction accuracy against manual annotation (F1 score)
- Module 03: Compare AI critique scores against human expert critique scores for 20 portfolios (Pearson correlation)
- Module 04: User study — do matched collaborators actually find each other more useful than random pairs? (survey)
- Module 05: Longitudinal tracking — does using Folio OS correlate with portfolio improvement? (before/after with 30 students)

### Target Publications
- ICSE (Student Track)
- IEEE EDUCON
- ACM CHI Student Research Competition
- Any UGC-listed journal acceptable for B.Tech thesis

---

## 12. Evaluation Metrics

| Module | Metric | Target |
|---|---|---|
| 01 — Case study gen | User satisfaction rating (1–5) | > 3.8 avg |
| 01 — Case study gen | Edit time reduction vs writing from scratch | > 50% |
| 02 — Skill-gap | Skill extraction F1 score | > 0.78 |
| 02 — Skill-gap | User agreement with gap output | > 80% |
| 03 — Portfolio critic | Correlation with human expert scores | > 0.70 Pearson r |
| 03 — Portfolio critic | User action rate (did feedback lead to edit?) | > 60% |
| 04 — Matching | User rating of match quality (1–5) | > 4.0 avg |
| 04 — Matching | Collab request acceptance rate | > 30% |
| 05 — Analytics | Skill coverage improvement over 4 weeks | > 10% |
| System | End-to-end latency (upload to case study) | < 45 seconds |
| System | LLaVA critique latency | < 3 minutes |

---

## 13. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| LLaVA too slow / OOM on RTX 3050 | Medium | High | Use Ollama for memory management; fallback to Groq LLaMA API for critique |
| JD scraping blocked by LinkedIn | Medium | Medium | Use Internshala + Naukri + manual collection; start scraping early in Phase 3 |
| LLM output quality inconsistent | Medium | High | Develop and test 10+ prompt variants; use structured JSON output format |
| BLIP-2 image captions too generic | Low | Medium | Fine-tune prompts; supplement with OCR text extraction |
| Not enough beta users | Low | Medium | Lock in 30 classmates early in Phase 6; offer portfolio review sessions as incentive |
| Scope creep | High | High | Strictly follow the 6-phase roadmap; treat Module 01-03 as MVP, 04-05 as V2 |
| Running out of free API credits | Low | Medium | Use Groq (generous free tier); cache all LLM outputs in SQLite |

### MVP Definition
If time is short, ship this and call it done:
- Module 01 (case study generator) — the core unique feature
- Module 03 (AI critique) — the highest-value feature
- Basic profile + public portfolio page
- Module 02 (skill gap) as a lightweight version

Modules 04 and 05 are V2 features — valuable but not required for a strong thesis submission.

---

## 14. Folder Structure

```
folio-os/
├── README.md
├── project_draft.md          ← this file
├── .gitignore
│
├── frontend/                 ← React app
│   ├── public/
│   ├── src/
│   │   ├── components/       ← reusable UI components
│   │   │   ├── CaseStudyCard.jsx
│   │   │   ├── SkillHeatmap.jsx
│   │   │   ├── CritiqueRadar.jsx
│   │   │   ├── MatchCard.jsx
│   │   │   └── ...
│   │   ├── pages/            ← one file per route
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Portfolio.jsx
│   │   │   ├── CaseStudyNew.jsx
│   │   │   ├── Critique.jsx
│   │   │   ├── GapAnalyzer.jsx
│   │   │   ├── Match.jsx
│   │   │   └── Profile.jsx
│   │   ├── hooks/            ← custom React hooks
│   │   ├── api/              ← API call functions
│   │   ├── store/            ← state management
│   │   └── App.jsx
│   ├── package.json
│   └── tailwind.config.js
│
├── backend/                  ← FastAPI app
│   ├── main.py               ← FastAPI app entry point
│   ├── database.py           ← SQLAlchemy setup
│   ├── models.py             ← DB table models
│   ├── auth.py               ← JWT auth
│   ├── routers/
│   │   ├── users.py
│   │   ├── case_studies.py
│   │   ├── critiques.py
│   │   ├── jd_analysis.py
│   │   ├── matching.py
│   │   └── analytics.py
│   ├── ai_modules/           ← all AI/ML code lives here
│   │   ├── case_study_gen.py   ← Module 01
│   │   ├── skill_extractor.py  ← Module 02
│   │   ├── portfolio_critic.py ← Module 03
│   │   ├── match_engine.py     ← Module 04
│   │   └── analytics_engine.py ← Module 05
│   ├── data/
│   │   ├── skills_taxonomy.json
│   │   └── jd_dataset/
│   ├── requirements.txt
│   └── folio_os.db           ← SQLite database file
│
├── design/                   ← Figma exports + assets
│   ├── screenshots/
│   └── lottie/               ← After Effects → Lottie animations
│
├── research/                 ← Paper drafts
│   ├── paper_draft.md
│   └── evaluation_data/
│
└── demo/                     ← Demo video assets
    └── script.md
```

---

## 15. References & Tools

### Key Papers to Cite
- Devlin et al. (2019) — BERT: Pre-training of Deep Bidirectional Transformers
- Li et al. (2023) — BLIP-2: Bootstrapping Language-Image Pre-training
- Liu et al. (2023) — LLaVA: Visual Instruction Tuning
- Reimers & Gurevych (2019) — Sentence-BERT: Sentence Embeddings using Siamese BERT Networks
- Johnson et al. (2021) — FAISS: A Library for Efficient Similarity Search

### Free Tools & Resources
- **Groq API** — groq.com (free LLaMA 3.1 70B, extremely fast)
- **Ollama** — ollama.ai (run LLaVA locally, handles VRAM management)
- **Hugging Face** — huggingface.co (BLIP-2, Sentence-BERT, bart-large-mnli)
- **spaCy** — spacy.io (NLP pipeline)
- **FAISS** — github.com/facebookresearch/faiss
- **Tiptap** — tiptap.dev (rich text editor, free tier)
- **Render** — render.com (free backend hosting)
- **Vercel** — vercel.com (free frontend hosting)
- **Supabase** — supabase.com (free PostgreSQL if SQLite isn't enough)

### Datasets
- **Internshala JDs** — scrape designer-engineer internship listings
- **Naukri JDs** — scrape entry-level product designer / UI engineer listings
- **LinkedIn JDs** — use manual collection or existing datasets on Kaggle
- **Your own college classmates' portfolios** — ethical, accessible, and directly relevant

---

*This document is a living draft. Update it as the project evolves. Last updated: April 2025.*

*Built by a designer-engineer, for designer-engineers.*
