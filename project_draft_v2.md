# Folio OS — Project Draft v2
### AI-Powered Portfolio Intelligence Platform for Designer-Engineers
**Final Year Project | B.Tech in AI & Data Science**
**Student:** [Your Name] | **College:** [Your College] | **Stream:** B.Tech AI & Data Science
**Duration:** May 2025 – March 2026 | **Solo Project**

> **Design philosophy for this project:**
> It is not about completing all the features. It is about doing fewer things with genuine depth —
> real edge case handling, honest AI limitations, and a product that is actually useful to real people.

---

## Table of Contents

1. [The Problems We Are Solving](#1-the-problems-we-are-solving)
2. [Project Overview](#2-project-overview)
3. [Why This Is Original](#3-why-this-is-original)
4. [Target Users — Deep Profile](#4-target-users--deep-profile)
5. [Scope Decision — Why 3 Modules, Not 5](#5-scope-decision--why-3-modules-not-5)
6. [System Architecture](#6-system-architecture)
7. [Module 01 — Auto Case Study Generator](#7-module-01--auto-case-study-generator)
8. [Module 02 — JD Skill-Gap Analyzer](#8-module-02--jd-skill-gap-analyzer)
9. [Module 03 — AI Portfolio Critic](#9-module-03--ai-portfolio-critic)
10. [User Flows & Edge Cases](#10-user-flows--edge-cases)
11. [Tech Stack](#11-tech-stack)
12. [Database Schema](#12-database-schema)
13. [UI/UX Design Plan](#13-uiux-design-plan)
14. [Project Roadmap](#14-project-roadmap)
15. [Accuracy & Honest Limitations](#15-accuracy--honest-limitations)
16. [Research Angle & Paper Scope](#16-research-angle--paper-scope)
17. [Evaluation Metrics](#17-evaluation-metrics)
18. [Risks & Mitigations](#18-risks--mitigations)
19. [Folder Structure](#19-folder-structure)
20. [References & Tools](#20-references--tools)

---

## 1. The Problems We Are Solving

This is the most important section of this document. Before writing a single line of code,
every decision in this project must trace back to a real, felt problem that a real person
experiences. These are not manufactured problems. These are things the project author
experiences personally, and that hundreds of thousands of designer-engineer students
experience every year.

---

### Problem 1 — There is no format for hybrid work

**Who feels it:** Every student who designs AND codes.

**What happens:** A designer-engineer finishes a project. They built the UI in Figma, wrote
the frontend in React, and ran a small user study. Now they need to show this work. On
Behance, it looks like a design project with no engineering depth. On GitHub, it looks like
a code repository with no design thinking. There is no existing format that holds both worlds
in one place in a way that feels honest and complete.

**The consequence:** They present their best work in a format that undersells it. Recruiters
read a design portfolio and think "can they code?" or read a GitHub and think "do they
understand users?" The hybrid nature — which is the person's actual superpower — becomes
invisible.

**What Folio OS solves:** Module 01 generates case studies using a structure built
specifically for designer-engineers. The sections — Problem, Role, Process, Design
Decisions, Technical Decisions, Outcome, Skills — are designed to hold both design thinking
and engineering evidence simultaneously. The format itself is the fix.

---

### Problem 2 — Getting honest feedback is nearly impossible

**Who feels it:** Every student preparing a portfolio without access to a senior mentor.

**What happens:** A student finishes their portfolio and wants feedback. Their friends say
"it looks great." Their parents say "I don't understand it but it looks professional." Their
professors give generic advice about adding more projects. Getting someone senior — a
working designer or engineer at a good company — to review a student portfolio honestly
and specifically is either expensive, inaccessible, or takes weeks of cold outreach.

**The deeper problem:** Even when feedback is given, it is often subjective and
non-actionable. "Your typography feels off" is not useful. "Your body text is 12px at
400 weight and the line height is too tight — increase to 1.6 and it becomes readable"
is useful. The gap between the feedback students receive and the feedback they need
is enormous.

**What Folio OS solves:** Module 03 provides structured AI critique scored on 8 specific
criteria, available at any time, for free. The feedback is not "looks good" — it is:
"Storytelling score: 5/10. Your problem statement exists but gives no context for
why this problem matters. Specifically: add 1–2 sentences explaining who the user is
and what they currently do without your solution. That single addition will move this
to a 7." That is the specificity students need and cannot currently get.

---

### Problem 3 — Students apply to jobs with invisible skill gaps

**Who feels it:** Every final year student applying for design-engineering roles.

**What happens:** A student sees a job posting for a Product Designer role at a startup.
The description mentions Figma, user research, prototyping, React knowledge preferred,
data-driven design, design systems, and stakeholder communication. The student thinks
"I know Figma, I've done some research, I have React experience — I'm a good fit" and
applies. They get rejected. They don't know why.

**The real reason:** The JD mentioned "design systems" 3 times with a required qualifier.
The student's portfolio has no evidence of design systems work. The recruiter spent 8
seconds on the portfolio, didn't see it, and moved on. The student had the skill
conceptually but had never built a case study demonstrating it.

**The deeper problem:** Students do not have a systematic way to compare what a job
actually requires against what their portfolio actually proves. They rely on gut feeling
and they are wrong more often than they know.

**What Folio OS solves:** Module 02 extracts every required skill from a job description
using NLP, then compares it — systematically, not by gut — against every case study in
the user's portfolio. It tells them: "Of 19 skills this role requires, your portfolio
demonstrates 11 strongly, 4 partially, and is missing 4 entirely. The 4 missing skills
are: Design Systems, Usability Testing documentation, Handoff process, and Motion Design."
Now the student knows exactly what to build before applying.

---

### Problem 4 — The blank page problem in case study writing

**Who feels it:** Students who have good work but cannot write about it.

**What happens:** A student has 6 screenshots of a well-designed app they built. They
know they need to turn this into a case study for their portfolio. They open Notion.
They stare at a blank page. They don't know: How long should it be? What sections?
How much process to show? How to write about design decisions without sounding like
they are explaining the obvious? They close the tab and do it later. It never gets done.

**The consequence:** Good work stays invisible. Students who are strong designers but
weak writers end up with worse portfolios than students who are average designers but
good writers. The portfolio system rewards writing ability as much as design ability,
which is an unfair and arbitrary filter.

**What Folio OS solves:** Module 01 removes the blank page entirely. Upload your
screenshots, answer 3 quick questions about the project, and receive a complete
structured draft in under 60 seconds. The draft is not perfect — it is not meant to be.
It is meant to be 70% of the way there so that the remaining 30% (editing, adding
personal voice, verifying accuracy) is actually doable in 20 minutes instead of
never.

---

### Problem 5 — Designer-engineers don't know what "good" looks like for their specific niche

**Who feels it:** Students who exist between two worlds and don't have role models in either.

**What happens:** A design student can look at Behance and understand what a strong
design portfolio looks like. A CS student can look at GitHub and understand what strong
code contribution looks like. A designer-engineer has no equivalent reference point. The
people who do this job well — product designers who code, UI engineers who design — are
rare, and their portfolios are not collected or studied anywhere.

**What Folio OS solves:** Over time, as users add case studies and receive critique scores,
the platform accumulates a dataset of designer-engineer portfolios with quality signals
attached. This enables future features (not in V1) — but more immediately, the 8-criteria
critique rubric in Module 03 itself defines what "good" looks like. It is a codified
standard for this persona, which does not currently exist in any public form.

---

### The Connecting Thread

All 5 problems share one root cause:

> **Designer-engineers are underserved by every existing tool because they are treated
> as either designers or engineers — never both simultaneously.**

Behance, Dribbble, GitHub, LinkedIn, resume builders, portfolio site generators — every
tool was built for one persona. Folio OS is the first tool built for the hybrid. That
is the thesis. That is the problem. That is why this project exists.

---

## 2. Project Overview

**Project Name:** Folio OS

**Tagline:** *Your portfolio, understood by AI.*

**What it is:** A web application with 3 AI/ML modules that work together to help
designer-engineers build better portfolios, understand their skill gaps, and receive
honest structured feedback — all without needing a mentor, a network, or money.

**What it is not:**
- Not a portfolio site builder (Framer, Webflow already do that)
- Not a resume generator (not enough depth)
- Not a generic career platform (LinkedIn already exists)
- Not a chatbot (this is a structured product with specific workflows, not a conversation)

**The core loop:**

```
Upload work → AI generates case study draft → User edits and publishes
     ↓
Paste job description → AI shows skill gaps → User knows what to build next
     ↓
Run AI critique → Get scored feedback → User improves their portfolio
     ↓
Repeat — portfolio gets better over time
```

---

## 3. Why This Is Original

A thorough search of existing tools reveals no product that does what Folio OS does
for this specific user. Here is the honest competitive landscape:

| Tool | What it does | Gap |
|---|---|---|
| Behance | Visual portfolio display | No AI, no engineering context, no feedback |
| GitHub | Code portfolio | No design, no case study structure |
| LinkedIn | Job applications + profile | Shallow, not a portfolio tool, no AI analysis |
| Notion templates | Manual case study writing | No AI, no analysis, just a blank template |
| Framer / Webflow | Portfolio website builder | Display only, no intelligence layer |
| Resume.io | Resume building | Not a portfolio tool at all |
| Adobe Portfolio | Portfolio hosting | Display only, no AI |
| Read.cv | Clean portfolio profiles | No AI, no analysis, no case study generation |
| Contra | Freelancer profiles | Not for students, no AI feedback |

**The gap:** None of these tools combine (1) AI-assisted content generation specifically
for design-engineering hybrid work, (2) NLP-based skill gap analysis against real job
descriptions, and (3) multimodal AI critique scored on a rubric designed for this
persona. Folio OS does all three.

**Original academic contributions:**
1. A skills taxonomy for designer-engineer hybrid roles built from real JD data
2. A multimodal portfolio critique framework evaluated against human expert baselines
3. A case study generation pipeline for visual + technical project documentation
4. Empirical data on what skills designer-engineer roles actually require in India (2025)

---

## 4. Target Users — Deep Profile

### Primary User

**Who they are:**
A 3rd or 4th year B.Tech student in AI/DS, CSE, IT, or a related stream. They use Figma.
They can write HTML/CSS/JavaScript or Python. They have built things — apps, dashboards,
tools — but struggle to present them. They are applying for roles with titles like:
Product Designer, UI Engineer, Design Technologist, Frontend Developer, Full-Stack Designer.

**What their day looks like:**
They have 3 tabs open: their Figma file, a job posting they found on LinkedIn, and a blank
Notion document where they've been trying to write a case study for 3 weeks. They have
the work. They don't have the words, the structure, or the feedback to know if what they're
building is right.

**What they need:**
- Structure: a clear format for hybrid work
- Speed: a first draft they can edit, not a blank page
- Honesty: real feedback, not "looks nice"
- Clarity: specific knowledge of what's missing for the jobs they want

**What they don't need:**
- Another portfolio template
- A chatbot that answers general questions
- Another networking platform

### Secondary User

**Who they are:**
A recent graduate (0–2 years experience) updating their portfolio for a job switch. Slightly
more work experience, same fundamental problems — no structured feedback, unclear skill gaps,
no time to write case studies from scratch.

### Out of scope for V1:
- Senior designers / engineers (different problems, different needs)
- Non-technical designers (the engineering angle of the critique won't apply)
- Students with no work at all (the product needs something to analyze)

---

## 5. Scope Decision — Why 3 Modules, Not 5

The original draft proposed 5 modules. After honest evaluation, this is the revised position:

**Build 3 modules with genuine depth.**

The original Module 04 (collaborator matching) and Module 05 (analytics dashboard) are
valuable features. They are not the product. The product is the intelligence layer —
generation, gap analysis, critique. If those 3 modules are built well, with real edge
case handling, accurate models, and a polished UI, that is a stronger thesis and a
more useful product than 5 modules built shallowly.

**The rule applied to every decision in this project:**

> Would a real designer-engineer student use this twice? If the answer requires the
> feature working perfectly — build it properly or don't build it.

### What "properly" means for each module:

**Module 01 — Case study generator:**
Properly means: handles low-quality images gracefully, detects when uploads are not
design work, flags hallucinated content clearly, allows section-by-section regeneration,
never loses user data on failure, and produces output that users actually publish
(not just screenshot for a demo).

**Module 02 — Skill-gap analyzer:**
Properly means: handles vague JDs, catches synonym variations, works even when the
portfolio is empty (shows ideal state vs current state), gives prioritized gap list
not just a list, and saves history so users can track gap closure over time.

**Module 03 — AI portfolio critic:**
Properly means: scores are explainable with specific evidence, handles portfolios with
only one case study gracefully, has fallback when LLaVA runs out of VRAM, and the
feedback tone is calibrated — direct but constructive, not harsh and not empty.

---

## 6. System Architecture

### High-level overview

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                             │
│               React 18 + Tailwind CSS + Framer Motion        │
│                                                              │
│  /dashboard  /portfolio  /case-study/new                     │
│  /critique   /gap-analyzer  /profile/[id]                    │
└─────────────────────┬───────────────────────────────────────┘
                      │  REST API (JSON)
┌─────────────────────▼───────────────────────────────────────┐
│                      FastAPI Backend                          │
│                                                              │
│  Auth layer │ File handler │ AI router │ DB layer            │
└──────┬──────────────┬──────────────┬───────────────────────┘
       │              │              │
       ▼              ▼              ▼
   SQLite DB     File storage    AI module pipeline
   (SQLAlchemy)  (local /uploads)  │
                                   ├── Module 01 (BLIP-2 + OCR + LLM)
                                   ├── Module 02 (spaCy + taxonomy)
                                   └── Module 03 (LLaVA via Ollama)
```

### Key architectural decisions and why

**SQLite over PostgreSQL:**
SQLite requires zero setup, runs as a file, and is sufficient for a solo project with
under 1000 users. If the project scales, migration to PostgreSQL via Supabase free tier
is a 2-hour task. Don't over-engineer the database for a project that starts with 30 users.

**FastAPI over Django/Flask:**
FastAPI is Python (same language as the AI modules), has automatic API documentation,
supports async (important for slow AI operations), and is closer to production-grade than
Flask. Django is overkill for this scope.

**LLaVA via Ollama over raw transformers:**
Ollama handles VRAM memory management automatically, which is critical on the RTX 3050.
It also manages model loading/unloading, so the full 4GB VRAM is not occupied when
Module 03 is not running. Using raw transformers + bitsandbytes is a fallback if needed.

**Groq API for Module 01 LLM:**
Groq provides LLaMA 3.1 70B inference for free (with rate limits). This is faster
than running a local 7B model and produces substantially better case study text.
Cache all outputs in SQLite — if the same content is regenerated, return the cached
version without an API call.

---

## 7. Module 01 — Auto Case Study Generator

### What it solves
Problem 1 (no format for hybrid work) and Problem 4 (blank page problem).

### What it does
Accepts raw uploads — screenshots, Figma exports, PDFs — asks 3 context questions,
runs a vision + OCR + LLM pipeline, and produces a structured, editable case study
draft in under 60 seconds.

### The 3 context questions (asked before AI runs)
These are not optional friction — they are quality inputs that significantly improve
output. Without them, the LLM hallucinates more.

1. "Describe this project in one sentence." (free text, required)
2. "What was your role?" (dropdown: Solo designer-engineer / Design lead / Engineering
   lead / Contributor)
3. "What tools did you use?" (tag input with typeahead from taxonomy)

### Pipeline — step by step

```
User uploads files
      ↓
Validation layer
  - Accept: PNG, JPG, PDF, ZIP
  - Max: 10 files, 20MB each
  - Image quality check: warn if resolution < 800px wide
  - Design work classifier: warn if images don't look like UI/design work
      ↓
Preprocessing
  - Resize to 1024px max (BLIP-2 input limit)
  - PDF → images via pdf2image
  - Contrast enhancement for OCR
      ↓
BLIP-2 image captioning (runs locally on RTX 3050)
  - Model: Salesforce/blip2-opt-2.7b (~3GB VRAM)
  - Input: each image
  - Output: text description of each image
  - Track confidence per image
      ↓
Tesseract OCR
  - Pre-process: grayscale, denoise, threshold
  - Extract all visible text from images
  - If OCR confidence < 60%: do not include in LLM prompt (noise > signal)
      ↓
Content bundle assembly
  - Combine: user context answers + BLIP-2 captions + high-confidence OCR text
  - Order images by filename (ask user to number them if order matters)
      ↓
LLM generation (Groq API — LLaMA 3.1 70B)
  - System prompt: designer-engineer portfolio coach persona
  - User prompt: structured template with content bundle
  - Output format: JSON with 7 sections
  - Post-process: flag any section where LLM used phrases indicating uncertainty
      ↓
Editable draft rendered in Tiptap editor
  - Each section independently editable
  - AI confidence indicator per section
  - "Regenerate this section" button per section
  - Auto-save every 30 seconds
```

### Case study structure output

```markdown
## [Project Title — AI suggested, user editable]

### Problem
What problem does this solve, for whom, and why does it matter?

### My Role
What the user did specifically (not "I was on the team").

### Process
Steps taken — not just "I did research" but what kind, how, what was found.

### Design Decisions
3–5 key decisions made and the reasoning behind each.
This section is for BOTH design and engineering decisions.

### Technical Decisions
What was built, what stack was chosen and why, what technical challenges were solved.
(This section distinguishes Folio OS case studies from pure design portfolios.)

### Outcome
What was delivered. If metrics exist, show them. If not, describe what changed.

### Skills Demonstrated
Auto-generated tags from the content. User can add/remove.
```

### Edge cases

**Low resolution or dark images:**
BLIP-2 produces generic captions ("a dark interface with some text"). Detected by
checking if caption contains fewer than 8 meaningful words. If detected: warn user
with specific tip ("Try re-exporting at 2x resolution from Figma") and flag the
section as "Low confidence — please review carefully."

**Images are not design work:**
Run a lightweight classifier before BLIP-2. If images are photos of people, nature,
or random objects — show warning: "These don't look like design or engineering screenshots.
Are you sure you want to continue?" User can override. Never block completely.

**PDF is text-only:**
Detect on upload — if PDF has no raster images on first 3 pages, skip BLIP-2 entirely.
Run OCR + LLM only. Inform user: "This looks like a text document — generating case
study from text only. For better results, add screenshots of the actual product."

**Multiple unrelated projects in one upload:**
Ask after upload: "Are all these files from the same project?" If no: prompt to split
into separate uploads. This is important — a mixed upload produces an incoherent case
study that damages trust in the system.

**LLM invents metrics or outcomes:**
System prompt explicitly instructs: "Only describe what is directly visible or stated.
Never invent quantitative outcomes, user numbers, or impact metrics not present in the
provided content." Post-process output: scan for number patterns (e.g. "40%", "2x")
that were not in the source content. Flag them with inline warning: "This figure was
not found in your uploads — please verify."

**API timeout or failure:**
Files are saved to disk immediately on upload, before any AI processing begins.
If pipeline fails at any stage: save progress, show specific failure point, offer retry.
Never lose user files. Never show a blank error screen.

**Section regeneration:**
"Regenerate" for a section sends: original content bundle + previous section output +
instruction "The previous output was: [text]. The user was not satisfied. Generate
an improved version focusing on [criterion]." Output should improve on second pass.
Limit: 3 regenerations per section per session (API cost management).

---

## 8. Module 02 — JD Skill-Gap Analyzer

### What it solves
Problem 3 (invisible skill gaps before applying).

### What it does
User pastes a job description. NLP pipeline extracts required skills. System compares
against the user's portfolio skill profile. Outputs a visual gap heatmap with prioritized
actions.

### The skills taxonomy — the most important data asset in this project

Built by collecting and manually labeling 500+ real job descriptions for designer-engineer
roles from Internshala, Naukri, and LinkedIn. Categories:

```
Design skills (~60 skills):
  Figma, Sketch, Adobe XD, Framer, Prototyping, Wireframing, User Research,
  Usability Testing, Design Systems, Typography, Color Theory, Iconography,
  Motion Design, Interaction Design, Information Architecture, Accessibility,
  Visual Design, Brand Design, Illustration...

Engineering skills (~60 skills):
  React, HTML, CSS, JavaScript, TypeScript, Python, Git, REST APIs, Node.js,
  SQL, Firebase, Tailwind CSS, Next.js, Vue.js, Flutter, React Native,
  GraphQL, Docker, AWS basics, Figma Dev Mode, Storybook...

AI/DS skills (~40 skills):
  Machine Learning, NLP, Computer Vision, TensorFlow, PyTorch, Scikit-learn,
  Data Visualization, Pandas, NumPy, Jupyter, HuggingFace, Prompt Engineering,
  Data Analysis, Statistics, A/B Testing...

Process & soft skills (~40 skills):
  Agile, Scrum, Design Thinking, Stakeholder Communication, Presentation,
  Cross-functional Collaboration, Project Management, Documentation,
  Design Critique, Mentoring...
```

**Synonym map — critical for accuracy:**
Every skill has an alias list. Examples:
- "Prototyping tools" → [Figma, Adobe XD, Sketch, InVision, Framer, Marvel]
- "Version control" → [Git, GitHub, GitLab, Bitbucket]
- "Frontend development" → [HTML, CSS, JavaScript, React, Vue, Angular]
- "Statistical analysis" → [Statistics, Data Analysis, R, SPSS, Pandas]
Without this map, accuracy drops from ~80% to ~55% on real JDs.

### Pipeline — step by step

```
User inputs JD (paste or URL)
      ↓
URL handling:
  - If URL: attempt fetch with requests
  - If fetch fails (login required): prompt user to paste text
  - If text: proceed directly
      ↓
Text cleaning:
  - Remove boilerplate ("Equal opportunity employer", benefits sections)
  - Extract the core requirements section
  - Minimum length check: if < 100 words, warn "This JD may be too short for accurate analysis"
      ↓
Role detection:
  - Extract role title using regex + NLP
  - Show detected role: "Analyzing for: Product Designer"
  - User can correct if wrong
      ↓
Skill extraction:
  - spaCy PhraseMatcher against taxonomy (fast, exact matches)
  - spaCy NER for skills not in taxonomy
  - Zero-shot classifier (bart-large-mnli) for inferred skills
  - Synonym resolution: map all variants to canonical skill name
  - Output: {skill: confidence, required_level: "required"|"preferred"|"nice-to-have"}
      ↓
Portfolio comparison:
  - For each extracted skill: check user's skill profile
  - Skill profile built from: case study skill tags + text mentions in case study content
  - Score evidence strength:
      STRONG: skill in 2+ case studies with detailed demonstration
      PARTIAL: skill mentioned once or listed as tag without case study evidence
      MISSING: skill not found in portfolio
      ↓
Gap calculation + prioritization:
  - Count: X of Y required skills demonstrated
  - Separate required vs preferred gaps
  - Cross-reference with all JDs user has analyzed: "Figma is required in 8/9 JDs you've analyzed"
      ↓
Output: heatmap + prioritized action list
```

### Results output design

**The heatmap:**
Grid where each cell is a skill. Color: dark green (strong) → light green (partial)
→ amber (partial, important) → red (missing, required) → gray (missing, nice-to-have).
Hover on any cell: see which case studies demonstrate it (or "not found").

**Prioritized action list:**
Not just "missing skills." Ranked by: (frequency across user's analyzed JDs) × (required
vs preferred weight). Example output:

```
Build these next — highest impact on your target roles:

1. Design Systems  [Required in 7/9 JDs you've analyzed]
   → Add a case study showing a component library you built or contributed to.

2. Usability Testing  [Required in 6/9 JDs]
   → Document a testing session — even a small one with 3 users counts.

3. Motion Design  [Preferred in 5/9 JDs]
   → Add After Effects or Framer animations to an existing case study.
```

### Edge cases

**Vague JD ("rockstar designer who gets things done"):**
If fewer than 5 skills extracted with confidence > 0.6: show warning at top of results.
"This job description doesn't list specific skills clearly. The analysis below may be
incomplete." Still show what was found. Never show a broken or empty screen.

**Skill described differently than taxonomy:**
"Experience with design tools" does not map to any specific skill. Classified as a
meta-skill. Response: "This JD mentions general design tool proficiency — Figma is the
standard for this role. Your portfolio shows [status]."

**User has no case studies:**
Do not block the feature. Run JD analysis and show all skills as "Not yet assessed."
Below: "Add case studies to see how you match." Show the ideal state — what SHOULD be
in the portfolio for this role — even with no current work. This gives a roadmap to
a brand new user.

**Same JD analyzed twice:**
Detect duplicate JDs by text similarity hash. If same JD is submitted again: show
previous results with delta from last time. "Since your last analysis of this JD,
you've added evidence for: React, Prototyping. Still missing: Design Systems."

**URL is a LinkedIn job (requires login):**
Detect redirect to login page. Response: "This link requires LinkedIn login to view.
Please paste the job description text directly." Clear, specific, not a generic error.

---

## 9. Module 03 — AI Portfolio Critic

### What it solves
Problem 2 (getting honest feedback is nearly impossible) and Problem 5 (no reference
for what good looks like in this niche).

### What it does
User submits their portfolio (via Folio OS public profile or uploaded screenshots).
LLaVA reads each page visually and textually. System produces structured critique
scored on 8 criteria with specific, actionable feedback per criterion.

### The 8 criteria — and why each one matters

| # | Criterion | Why it matters for designer-engineers specifically |
|---|---|---|
| 1 | Visual hierarchy | Proves the user understands layout and communication — a core design skill |
| 2 | Storytelling | Proves the user can communicate context and process, not just output |
| 3 | Problem clarity | Proves the user identifies real problems before jumping to solutions |
| 4 | Process depth | Proves the user shows their thinking, not just the final result |
| 5 | Skill proof | Proves the skills listed are actually demonstrated with evidence |
| 6 | Technical credibility | Proves the engineering side — does code or technical thinking appear? |
| 7 | Outcome articulation | Proves the user can measure or describe impact |
| 8 | Hybrid coherence | Proves the portfolio works as a designer-engineer piece, not just a designer's or just an engineer's |

Criterion 8 (Hybrid coherence) is unique to Folio OS. It does not exist in any
existing portfolio critique rubric because no existing rubric was built for this persona.

### Pipeline — step by step

```
User chooses critique input:
  Option A: "Critique my Folio OS portfolio"
    → System auto-screenshots each published case study page
    → Uses playwright (headless browser) to render and capture
  Option B: Upload screenshots of external portfolio
    → Accept: PNG, JPG (max 20 images)
      ↓
Context collection (optional but improves quality):
  - "What role is this portfolio targeting?" (pre-fills from profile)
  - "Is there anything specific you want critique on?" (free text)
  - "Did any of these projects ship to real users?" (yes/no/some)
      ↓
Image preprocessing:
  - Resize to 1280px max width (LLaVA optimal input)
  - Group images by case study (for multi-image portfolios)
      ↓
LLaVA 1.6 analysis (runs locally via Ollama on RTX 3050):
  - Model: llava-v1.6-mistral-7b (~5GB, managed by Ollama)
  - For each criterion: send relevant images + criterion-specific prompt
  - Output: JSON {score: int, evidence_good: str, evidence_weak: str, action: str}
  - If VRAM insufficient: automatic fallback to Groq vision API
      ↓
Score consistency check:
  - If score >= 7 AND feedback is negative in tone: flag inconsistency
  - Adjust score to match feedback tone (trust the feedback words over the number)
  - Mark flagged criteria as "manually reviewed score"
      ↓
Aggregate results:
  - Weighted overall score (criteria 3, 4, 5 weighted higher — most predictive of portfolio success)
  - Delta from previous critique if one exists
  - Priority improvement list (lowest scores that have highest impact)
      ↓
Results rendered in frontend:
  - Animated radar chart (8 axes, scores draw in on load)
  - Overall score counts up
  - Per-criterion cards below: score + evidence + action
  - Comparison panel (if previous critique exists): shows delta
```

### The critique prompt (simplified version)

```
You are a senior portfolio reviewer at a top product design and engineering company.
You have reviewed thousands of portfolios from designer-engineers — people who
both design products and build them with code.

You are reviewing the attached portfolio image(s).
Target role: {role}
Criterion to evaluate: {criterion_name}
Definition: {criterion_definition}

Evaluate ONLY what is directly visible in the images provided.
Do not invent or assume information not present.

Respond in JSON:
{
  "score": <integer 1-10>,
  "what_works": "<1-2 sentences on specific visible strengths>",
  "what_is_missing": "<1-2 sentences on specific visible gaps>",
  "one_action": "<one concrete, specific action to improve this criterion>",
  "confidence": "<high|medium|low — how much visual evidence was available>"
}

Be direct. Do not soften feedback. Frame every weakness as a fixable action.
A score without specific evidence is not acceptable.
```

### Edge cases

**Portfolio has only one case study:**
Run critique on available material. Mark criteria that require multiple case studies
(e.g., "Portfolio coherence") as "Needs more work to assess — based on 1 case study."
Do not give a low score for having limited work — that penalizes beginners unfairly.
Note: "Run this critique again after adding 2+ case studies for complete results."

**Portfolio is all engineering, no visual design:**
Detect image type — if screenshots are code editors, terminals, data dashboards only:
adjust criteria weights. "Visual hierarchy" becomes less relevant; "Technical credibility"
becomes primary. Inform user: "This appears to be an engineering-focused portfolio —
critique adjusted accordingly."

**LLaVA gives a contradictory score:**
Score of 8/10 but feedback says "no clear narrative present." Post-processing detects
this. The feedback words take precedence over the number. Score adjusted to 4–5
with note: "Score adjusted for consistency with feedback."

**VRAM overflow:**
Ollama handles memory automatically but can still fail on very large images or when
other GPU processes are running. If Ollama fails: log the error, switch to Groq cloud
vision API silently. User sees: "Running extended analysis (may take slightly longer)."
No crash, no data loss.

**Critique takes longer than 3 minutes:**
Set a hard timeout. If 3 minutes elapse: save partial results (criteria already scored),
display them, and show: "Analysis still running for [remaining criteria] — results will
update automatically." Do not ask user to wait indefinitely.

**User disagrees with a score:**
Allow user to flag any criterion: "I disagree with this score." Flagged criteria go
into a feedback log. After 20+ users flag the same criterion type consistently, that
is signal to adjust the scoring prompt. This is how the system improves over time.

**Calibrating tone — the most important quality decision:**
Test the critique prompt against 10 real portfolios before launch. Collect ratings:
"Was this feedback useful?" (yes/no) + "Was the tone appropriate?" (too harsh /
just right / too gentle). Adjust prompt until majority says useful + just right.
This calibration is a research contribution in itself.

---

## 10. User Flows & Edge Cases

### Onboarding flow

```
Land on homepage
    ↓
Sign up (email + password)
    ↓
Onboarding wizard — 3 screens:
  Screen 1: "What stream are you in?" + "What roles are you targeting?"
  Screen 2: "Add your current skills" (typeahead from taxonomy, 5 minimum)
  Screen 3: "Upload your first project to get started" (skip allowed)
    ↓
Empty state dashboard — single CTA:
  "Upload a project → get a case study in 60 seconds"
  (Not multiple options — one clear first action)
```

**Onboarding edge cases:**

- User has no work to upload: allow skip. Show example case study so they understand
  what the output looks like. "Come back when you have screenshots of any project —
  even a class assignment."
- User doesn't know their target role: role selection is skippable. Module 02 will
  prompt them to add a role before analysis.
- Email already registered: inline error with link to login. Never a generic toast.
- User types a skill not in taxonomy: accept it as a free-form tag, add to their profile,
  flag for taxonomy review. Never block the user from proceeding.

### Full user journey (end-to-end)

```
Day 1: Sign up → answer 3 onboarding questions
Day 1: Upload 4 screenshots of a college project
Day 1: Get case study draft → spend 20 minutes editing it → publish
Day 2: Paste a job description from a company they want to apply to
Day 2: See skill gap heatmap → discover Design Systems is missing
Day 3: Run AI critique on their one published case study
Day 3: Discover storytelling score is 4/10 → read specific feedback → edit case study
Day 5: Upload a second project → publish second case study
Day 7: Re-run critique → storytelling score improved to 7/10
Day 10: Paste same job description → see Design Systems still missing → know what to build
Week 3: Finish a new project demonstrating Design Systems → upload and publish
Week 4: Re-run gap analysis → skill now shows as STRONG → ready to apply
```

This is the loop the product must make possible. Every design and engineering decision
is measured against this journey.

---

## 11. Tech Stack

### Frontend

| Technology | Version | Purpose | Why this choice |
|---|---|---|---|
| React | 18 | UI framework | Component-based, well-known, job-relevant |
| Tailwind CSS | 3 | Styling | Utility-first, fast iteration, no CSS file chaos |
| Framer Motion | 10 | Animations | Your motion design background is a feature here |
| Recharts | 2 | Data visualization | React-native, clean API, free |
| Tiptap | 2 | Rich text editor | Headless, extensible, used by Notion-like apps |
| React Router | 6 | Routing | Standard, file-based routing optional |
| Zustand | 4 | State management | Lighter than Redux, cleaner than Context for this scale |
| Axios | 1 | HTTP client | Cleaner than fetch for file uploads with progress |

### Backend

| Technology | Version | Purpose | Why this choice |
|---|---|---|---|
| FastAPI | 0.110 | API server | Python, async, auto-docs, fast |
| SQLAlchemy | 2 | ORM | Works with SQLite, easy migration to Postgres later |
| SQLite | — | Database | Zero setup, sufficient for V1 |
| python-jose | 3 | JWT auth | Standard for FastAPI auth |
| python-multipart | — | File upload handling | Required for FastAPI file uploads |
| APScheduler | 3 | Background jobs | For scheduled snapshot tasks if analytics added later |
| Pydantic | 2 | Data validation | Built into FastAPI, catches errors before they reach AI |

### AI/ML

| Technology | Purpose | Module | Runs where |
|---|---|---|---|
| BLIP-2 (blip2-opt-2.7b) | Image captioning | 01 | Local RTX 3050 |
| Tesseract OCR | Text from images | 01 | Local CPU |
| Groq API (LLaMA 3.1 70B) | Case study LLM generation | 01 | Cloud (free) |
| spaCy (en_core_web_sm) | Skill extraction NLP | 02 | Local CPU |
| facebook/bart-large-mnli | Zero-shot skill classification | 02 | Local CPU |
| Ollama + LLaVA 1.6 | Multimodal portfolio critique | 03 | Local RTX 3050 |
| Pillow | Image preprocessing | 01, 03 | Local CPU |
| pdf2image | PDF to images | 01 | Local CPU |
| playwright | Portfolio screenshotting | 03 | Local CPU |

### Deployment (all free tier)

| Service | What it hosts | Free tier limits |
|---|---|---|
| Vercel | React frontend | Unlimited static, 100GB bandwidth |
| Render | FastAPI backend | 750 hours/month (enough for a project) |
| Supabase | Optional PostgreSQL upgrade | 500MB, 2 projects |
| GitHub | Version control + CI | Free for public/private repos |

**Note on AI models in deployment:** The heavy AI models (BLIP-2, LLaVA) run locally
on the student's machine for development and demo. For production deployment, they
are replaced by cloud API calls (Groq, Together AI) which have free tiers. The
architecture is designed for this swap — the AI module router abstracts which backend
is used.

---

## 12. Database Schema

```sql
-- Users
CREATE TABLE users (
  id          TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  name        TEXT NOT NULL,
  email       TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  bio         TEXT,
  avatar_url  TEXT,
  target_roles TEXT,       -- JSON array: ["Product Designer", "UI Engineer"]
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Skill profiles (built automatically from case studies)
CREATE TABLE skill_profiles (
  id          TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  user_id     TEXT REFERENCES users(id) ON DELETE CASCADE,
  skills_json TEXT NOT NULL,  -- {"Figma": 0.9, "React": 0.7, ...}
  updated_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Case studies
CREATE TABLE case_studies (
  id           TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  user_id      TEXT REFERENCES users(id) ON DELETE CASCADE,
  title        TEXT NOT NULL,
  content_md   TEXT NOT NULL,
  skills_json  TEXT,           -- JSON array of skill tags
  images_json  TEXT,           -- JSON array of image file paths
  is_published BOOLEAN DEFAULT FALSE,
  generated_by TEXT DEFAULT 'ai',  -- 'ai' | 'manual'
  ai_confidence_json TEXT,    -- per-section confidence scores
  created_at   DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- AI critique reports
CREATE TABLE critiques (
  id            TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  user_id       TEXT REFERENCES users(id) ON DELETE CASCADE,
  portfolio_snapshot TEXT,    -- JSON: what was critiqued (case study IDs or uploaded file refs)
  target_role   TEXT,
  scores_json   TEXT NOT NULL,  -- JSON: {criterion: {score, what_works, what_missing, action, confidence}}
  overall_score REAL NOT NULL,
  model_used    TEXT,           -- 'llava-local' | 'groq-vision'
  user_disagreements TEXT,      -- JSON: [criterion] flagged by user
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- JD analyses
CREATE TABLE jd_analyses (
  id            TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  user_id       TEXT REFERENCES users(id) ON DELETE CASCADE,
  jd_text       TEXT NOT NULL,
  jd_hash       TEXT NOT NULL,  -- SHA256 for deduplication
  role_title    TEXT,
  company_name  TEXT,
  extracted_skills_json TEXT NOT NULL,  -- JSON: [{skill, confidence, required_level}]
  gap_results_json TEXT NOT NULL,       -- JSON: {skill: "STRONG"|"PARTIAL"|"MISSING"}
  match_score   REAL,                   -- percentage of required skills matched
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Uploaded files (source of truth for all uploads)
CREATE TABLE uploaded_files (
  id          TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  user_id     TEXT REFERENCES users(id) ON DELETE CASCADE,
  file_path   TEXT NOT NULL,
  file_type   TEXT NOT NULL,   -- 'image/png', 'application/pdf', etc.
  file_size   INTEGER,
  upload_status TEXT DEFAULT 'uploaded',  -- 'uploaded' | 'processing' | 'done' | 'failed'
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 13. UI/UX Design Plan

### Design principles

**Clarity over decoration.**
Every element must earn its presence. If removing it doesn't change how the user
understands or uses the page, remove it.

**Motion communicates state, not aesthetics.**
Framer Motion is used to show that something happened, not to make things look fancy.
The critique radar animating in = results are ready. A section fading in = it was
just generated. Motion has meaning.

**The product feels like it was designed by someone who gets design-engineering.**
It should not look like a startup template. It should not look like a student project.
It should look like something a senior product designer at a good company would build
as a side project — considered, confident, slightly opinionated.

**Accessible by default, not as an afterthought.**
Minimum 4.5:1 contrast ratio everywhere. Keyboard navigation for all flows. Screen
reader labels on all interactive elements. This is especially important for a tool
that is supposed to help people build better products.

### Figma file structure

```
Folio OS — Design System
├── 00 Tokens
│   ├── Color system (light + dark)
│   ├── Typography scale (5 sizes, 2 weights)
│   ├── Spacing scale (4px base unit)
│   ├── Border radius tokens
│   └── Shadow tokens (minimal — 1 elevation level)
├── 01 Components
│   ├── Buttons (primary, secondary, ghost, destructive)
│   ├── Form elements (input, textarea, select, checkbox, toggle)
│   ├── Cards (default, featured, case study)
│   ├── Badges + tags
│   ├── Navigation (sidebar, top bar)
│   ├── Empty states (each page has a designed empty state)
│   └── Loading states (skeleton screens, not spinners)
├── 02 Pages
│   ├── Landing page
│   ├── Sign up / Log in
│   ├── Onboarding wizard (3 screens)
│   ├── Dashboard (empty + filled)
│   ├── Portfolio (empty + filled)
│   ├── Case study — upload + generation flow
│   ├── Case study — editor
│   ├── AI Critique — input + results
│   ├── JD Gap Analyzer — input + heatmap results
│   └── Public profile page
├── 03 Key interaction moments
│   ├── Critique reveal animation (storyboard)
│   ├── Gap heatmap hover states
│   ├── Case study editor — section regenerate flow
│   └── Onboarding completion state
└── 04 Error + edge case screens
    ├── Low quality image warning
    ├── Vague JD warning
    ├── VRAM fallback notice
    ├── API timeout + retry
    └── Empty state — no case studies yet
```

**Note:** Design ALL error and edge case screens in Figma before writing code.
This is where most student projects fail — the happy path is designed and the
error states are an afterthought. In a quality product, every state is designed.

### Key designed moments

**The critique reveal:**
Scores do not appear all at once. The radar chart axes draw in one by one. Then the
overall score counts from 0 to the final number over 1.5 seconds. Then criterion
cards slide up from below, staggered 80ms apart. The animation takes 3–4 seconds total
and makes the results feel earned and significant. Built with Framer Motion.

**The gap heatmap:**
Each skill cell in the heatmap has: default state (filled with color), hover state
(cell lifts slightly, tooltip appears with skill name + evidence), and click state
(panel slides in from right showing which case studies demonstrate this skill, or
what to build to demonstrate it). The heatmap should feel like a designed data
artifact, not a colored table.

**The empty state:**
When a user first arrives at the dashboard with no case studies, the empty state is
not a sad gray box with "No content yet." It shows: a preview of what their dashboard
will look like (ghost/skeleton version of the full dashboard), with a single clear
action: "Upload your first project." The empty state sells the product to the user
who is already signed up.

---

## 14. Project Roadmap

### Guiding rule for each phase:
**Do not move to the next phase until the current phase works correctly on bad inputs,
not just good ones.**

---

### Phase 1 — Foundation (May – June 2025)
**Goal:** Working app skeleton. Design complete. Auth works. Profile works.

Key tasks:
- Write final version of this document
- Complete full UI design in Figma including ALL error states and empty states
- Set up GitHub repo, React + Tailwind frontend, FastAPI + SQLite backend
- Implement auth (signup, login, JWT, protected routes)
- Build profile page with skill tag editor (typeahead from taxonomy)
- Build empty state dashboard
- Design the skills taxonomy v1 (start with 100 skills, expand in Phase 3)

Exit criteria: User can sign up, set up profile, see their empty dashboard.

---

### Phase 2 — Module 01 (July 2025)
**Goal:** Case study generator working end-to-end including error handling.

Key tasks:
- Set up BLIP-2 locally — test on 10 real screenshots to calibrate
- Build image quality detector (warn on low-res)
- Build design work classifier (warn on non-design uploads)
- Build OCR pipeline with confidence filtering
- Build LLM prompt template — test 5 versions, pick best
- Build Tiptap editor with section regeneration
- Build file safety layer (save before processing)
- Test entire flow on: good input, low-res images, text-only PDF, mixed upload

Exit criteria: Upload 4 real screenshots → get a publishable (after editing) case study.
The AI confidence flags appear correctly. Section regeneration works.

---

### Phase 3 — Module 02 (August 2025)
**Goal:** JD skill-gap analyzer working with a real, useful taxonomy.

Key tasks:
- Collect 500 JDs (2 weeks — start in late July)
- Build synonym map manually (most important quality task in this module)
- Set up spaCy pipeline + custom PhraseMatcher
- Test zero-shot classifier on 20 unseen JDs — measure F1
- Build gap calculation logic
- Build heatmap visualization in React
- Build "what to build next" section
- Test on: detailed JD, vague JD, non-tech JD, user with no case studies

Exit criteria: Paste any designer-engineer JD → get accurate heatmap in < 5 seconds.
Vague JD shows appropriate warning, not broken output.

---

### Phase 4 — Module 03 (September – October 2025)
**Goal:** AI portfolio critic working with calibrated, trustworthy feedback.

Key tasks:
- Install Ollama, pull LLaVA 1.6, test on RTX 3050
- Test VRAM limits — document when fallback triggers
- Build VRAM overflow fallback to Groq vision API
- Build playwright portfolio screenshotter (Option A)
- Build 8-criterion scoring prompts — test and refine each
- Build score consistency post-processor
- Build criteria radar chart with Framer Motion animation
- Calibrate tone: test on 10 real portfolios, collect feedback, iterate prompt
- Build critique history + delta comparison

Exit criteria: Submit a real portfolio → get scored critique in < 3 minutes. Scores
match feedback tone. Fallback to cloud works without crash.

---

### Phase 5 — Integration + Polish (November – December 2025)
**Goal:** Three modules work together as a product, not three separate tools.

Key tasks:
- Connect Module 01 output to Module 02 skill profile (published case studies update skill profile automatically)
- Connect Module 03 re-run to show delta (improvement since last critique)
- Build full onboarding wizard
- Mobile responsive UI (all pages work on phone)
- Performance: frontend loads in < 2 seconds, API responses feel instant except AI processing
- Accessibility audit: contrast ratios, keyboard nav, screen reader labels
- Complete all empty state and error state screens

Exit criteria: A new user can sign up, complete onboarding, upload a project, run a
gap analysis, run a critique — all without confusion or errors.

---

### Phase 6 — Deploy, Test, Document (January – March 2026)
**Goal:** Live product, real users, thesis-quality documentation.

Key tasks:
- Deploy frontend on Vercel, backend on Render
- Swap local AI models for cloud API equivalents in production
- Onboard 20–30 real beta users from college
- Collect structured feedback (SUS usability scale questionnaire)
- Run 2 iteration sprints based on feedback
- Write research paper (6–8 pages, IEEE format)
- Create demo video (3–5 minutes — use motion design skills here)
- Final college presentation

Exit criteria: Live URL that works. 20+ real users. Paper draft. Demo video.

---

## 15. Accuracy & Honest Limitations

This section exists because accuracy and honesty are more important than making
the project sound impressive. Every limitation listed here is also a research
finding. Documenting limitations honestly is what separates a research paper from
a product brochure.

### Expected accuracy by module

| Module | Metric | Realistic expectation | Why not higher |
|---|---|---|---|
| 01 — Case study gen | User satisfaction (1–5) | 3.5–4.0 / 5 | LLM will still sometimes hallucinate or miss context |
| 01 — Case study gen | First draft publishable after editing | ~70% of cases | Depends heavily on image quality and context provided |
| 02 — Skill extraction | F1 score on test JDs | 0.78–0.85 | Synonym map handles most variance; novel terms will miss |
| 02 — Gap analysis | User agreement with results | ~80% | 20% will feel gaps are wrongly categorized |
| 03 — Critique scores | Correlation with human expert | 0.65–0.72 Pearson r | Vision AI is weakest on "outcome" criteria it cannot see |
| 03 — Critique | User finds feedback actionable | ~75% | Some criteria will produce generic suggestions |

### The 5 core limitations — stated honestly

**Limitation 1: Module 01 cannot verify truth.**
The case study generator can describe what it sees. It cannot know if what it describes
is accurate. A prototype screenshot described as "a fully functional app" may never have
had a real user. Mitigation: framing in the UI ("AI draft — please verify all claims
before publishing"), hallucination detection for numeric claims, and user editing as
the mandatory final step.

**Limitation 2: Module 02 accuracy drops on unusual JDs.**
The skills taxonomy is built from designer-engineer job descriptions in the Indian tech
market in 2025. A JD from a niche field, a non-tech company, or written in unusual
phrasing will produce lower accuracy. This is stated clearly in the UI when it happens.
Expansion of the taxonomy over time is the long-term fix.

**Limitation 3: Module 03 cannot assess what it cannot see.**
Outcome and impact criteria depend on real-world information that is not visible in a
screenshot. A portfolio page that shows "Used by 10,000 students" cannot be verified
by a vision model. LLaVA will score this section based on how it is presented visually,
not whether the claim is true. This is disclosed in the UI.

**Limitation 4: LLaVA performance is hardware-dependent.**
On the RTX 3050 in the development machine, critique processing time is 60–180 seconds
depending on portfolio size and system load. On the deployed server (Render free tier,
CPU only), this becomes 5–15 minutes without model optimization. The production version
must use cloud vision APIs (Groq, Together AI) — this is accounted for in the architecture.

**Limitation 5: The system improves with use but the research version is fixed.**
A production version of Folio OS would collect user feedback (disagreement flags,
satisfaction ratings) and use it to improve prompts and the taxonomy over time. The
research version submitted for evaluation is a fixed snapshot. This is a limitation
of the academic timeline, not the architecture.

---

## 16. Research Angle & Paper Scope

### Paper title (working)
*"Folio OS: A Multimodal AI System for Portfolio Intelligence and
Career Skill-Gap Analysis in Designer-Engineer Students"*

### Research questions
1. Can a multimodal LLM provide structured portfolio critique that correlates meaningfully
   with human expert evaluation for designer-engineer portfolios?
2. How accurately can NLP extract required skills from job descriptions in the
   designer-engineer hiring domain, and what taxonomy design choices most affect accuracy?
3. Does AI-assisted case study generation reduce the time and effort required for
   students to document their work, and what are the quality tradeoffs?

### Original contributions
1. **A designer-engineer skills taxonomy** — built from 500+ real JDs, the first
   publicly available taxonomy specifically for this hybrid role persona.
2. **A multimodal portfolio critique framework** — 8 criteria designed for design-engineering
   hybrid portfolios, with LLM scoring evaluated against human expert baseline.
3. **A case study generation pipeline** — combining image captioning (BLIP-2), OCR,
   and LLM prompting for visual + technical project documentation.
4. **Empirical data** on what skills designer-engineer roles in India actually require
   in 2025, and how student portfolios compare.

### Evaluation methodology
- Module 01: User study (n=20 students). Measure time to publishable case study (AI-assisted
  vs from scratch). Collect satisfaction ratings. Measure edit distance between generated
  and final published version.
- Module 02: Annotate 50 JDs manually for skills. Measure F1 of NLP extraction.
  Survey 20 users: "Do these gap results match your own assessment?" Measure agreement %.
- Module 03: 10 portfolios critiqued by both Folio OS and a human expert (senior
  designer-engineer). Measure Pearson correlation between scores. Survey users on
  actionability of feedback.

### Target venues
- ICSE Student Research Track
- IEEE EDUCON
- ACM CHI Student Research Competition
- Any UGC-listed journal

---

## 17. Evaluation Metrics

| Module | Metric | Target | How measured |
|---|---|---|---|
| 01 | User satisfaction (1–5) | > 3.8 avg | Post-generation survey |
| 01 | Time to publishable draft | < 25 min (AI) vs > 60 min (manual) | Timed user study |
| 01 | Hallucination rate | < 15% of generated sections flagged | Manual review of 50 generated case studies |
| 02 | Skill extraction F1 | > 0.78 | Compare against 50 manually labeled JDs |
| 02 | User agreement with gaps | > 80% | Post-analysis survey |
| 02 | Gap closure tracking | Users close 1+ gaps within 4 weeks | Analytics (with user consent) |
| 03 | Correlation with human expert | > 0.65 Pearson r | 10-portfolio human vs AI comparison study |
| 03 | Feedback actionability | > 70% users take action on feedback | Follow-up survey at 2 weeks |
| 03 | Processing time | < 3 min (local) / < 10 min (cloud fallback) | Automated timing |
| System | End-to-end uptime | > 95% | Render monitoring |
| System | Frontend load time | < 2 seconds | Lighthouse score |
| System | SUS usability score | > 70 (acceptable) | Standard SUS questionnaire |

---

## 18. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| LLaVA OOM on RTX 3050 | Medium | High | Ollama manages memory; fallback to Groq cloud vision on failure |
| LLM hallucination damages trust | High | High | Confidence flags, numeric claim detection, mandatory editing before publish |
| JD scraping blocked | Medium | Medium | Use Internshala + Naukri + manual collection; start in late July |
| BLIP-2 captions too vague | Medium | Medium | Image quality pre-check + supplementary OCR + user context inputs |
| Not enough beta users | Low | Medium | Lock in 30 classmates by November; offer portfolio review sessions as incentive |
| Scope creep | High | High | Module 01–03 is the MVP. Nothing else ships until these three are solid |
| Running out of Groq free credits | Low | Low | Cache all LLM outputs; use Groq efficiently; Together AI as backup |
| Calibration of critique tone fails | Medium | High | Test on 10 portfolios in Phase 4 before any users touch it |

### Absolute MVP (if timeline compresses):
If everything takes longer than planned, these three things must ship:
1. Module 01 — case study generator (the core unique feature)
2. Module 03 — AI portfolio critique (the highest-value feature)
3. A basic profile page with published case studies

Module 02 (skill gap) can be simplified to a manual skills checklist without NLP
if the taxonomy and NLP work takes too long. The intelligence layer can be
added in a Phase 2 after the thesis.

---

## 19. Folder Structure

```
folio-os/
├── README.md                  ← project overview, setup instructions
├── project_draft.md           ← this document
├── .gitignore
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/        ← reusable UI components
│   │   │   ├── ui/            ← base components (Button, Input, Badge, etc.)
│   │   │   ├── CaseStudyCard.jsx
│   │   │   ├── SkillHeatmap.jsx
│   │   │   ├── CritiqueRadar.jsx
│   │   │   ├── SkillTag.jsx
│   │   │   ├── EmptyState.jsx
│   │   │   └── LoadingSkeleton.jsx
│   │   ├── pages/
│   │   │   ├── Landing.jsx
│   │   │   ├── Auth.jsx        ← handles signup + login
│   │   │   ├── Onboarding.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Portfolio.jsx
│   │   │   ├── CaseStudyNew.jsx    ← Module 01 upload + generation
│   │   │   ├── CaseStudyEdit.jsx   ← Tiptap editor
│   │   │   ├── Critique.jsx        ← Module 03
│   │   │   ├── GapAnalyzer.jsx     ← Module 02
│   │   │   └── Profile.jsx         ← public profile
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   ├── useCaseStudy.js
│   │   │   └── useCritique.js
│   │   ├── store/              ← Zustand stores
│   │   │   ├── authStore.js
│   │   │   └── portfolioStore.js
│   │   ├── api/                ← all API calls
│   │   │   ├── auth.js
│   │   │   ├── caseStudies.js
│   │   │   ├── critiques.js
│   │   │   └── jdAnalysis.js
│   │   ├── utils/
│   │   │   ├── constants.js
│   │   │   └── formatters.js
│   │   └── App.jsx
│   ├── package.json
│   └── tailwind.config.js
│
├── backend/
│   ├── main.py                 ← FastAPI app entry point
│   ├── database.py             ← SQLAlchemy engine + session
│   ├── models.py               ← SQLAlchemy table models
│   ├── schemas.py              ← Pydantic request/response schemas
│   ├── auth.py                 ← JWT auth utilities
│   ├── config.py               ← environment variables
│   ├── routers/
│   │   ├── users.py
│   │   ├── case_studies.py
│   │   ├── critiques.py
│   │   └── jd_analysis.py
│   ├── ai_modules/
│   │   ├── __init__.py
│   │   ├── case_study_gen.py       ← Module 01 full pipeline
│   │   │   ├── image_processor.py  ← BLIP-2 + quality check + classifier
│   │   │   ├── ocr_engine.py       ← Tesseract wrapper with confidence filtering
│   │   │   └── llm_generator.py    ← Groq API + prompt template + hallucination check
│   │   ├── skill_extractor.py      ← Module 02 full pipeline
│   │   │   ├── taxonomy_loader.py  ← loads skills taxonomy + synonym map
│   │   │   ├── jd_parser.py        ← spaCy + PhraseMatcher + zero-shot
│   │   │   └── gap_calculator.py   ← comparison logic + prioritization
│   │   └── portfolio_critic.py     ← Module 03 full pipeline
│   │       ├── screenshotter.py    ← playwright portfolio capture
│   │       ├── llava_engine.py     ← Ollama wrapper + fallback to Groq
│   │       └── score_processor.py  ← consistency check + aggregation
│   ├── data/
│   │   ├── skills_taxonomy.json    ← the 200-skill taxonomy
│   │   ├── synonym_map.json        ← skill aliases
│   │   └── jd_dataset/            ← collected JDs for training + evaluation
│   ├── uploads/                    ← user uploaded files (gitignored)
│   ├── requirements.txt
│   └── folio_os.db                 ← SQLite file (gitignored)
│
├── design/
│   ├── figma_exports/
│   └── lottie_animations/     ← After Effects → Lottie JSON files
│
├── research/
│   ├── paper_draft.md
│   ├── evaluation/
│   │   ├── jd_annotation_set.csv   ← 50 manually labeled JDs
│   │   ├── portfolio_study.csv     ← human vs AI critique comparison
│   │   └── user_study_results.csv
│   └── literature_review.md
│
└── demo/
    ├── script.md
    └── assets/
```

---

## 20. References & Tools

### Papers to cite (read these, understand them, cite them properly)

- Devlin et al. (2019). BERT: Pre-training of Deep Bidirectional Transformers for
  Language Understanding. NAACL.
- Li et al. (2023). BLIP-2: Bootstrapping Language-Image Pre-training with Frozen
  Image Encoders and Large Language Models. ICML.
- Liu et al. (2023). LLaVA: Visual Instruction Tuning. NeurIPS.
- Reimers & Gurevych (2019). Sentence-BERT: Sentence Embeddings using Siamese
  BERT-Networks. EMNLP.
- Williams et al. (2018). A Broad-Coverage Challenge Corpus for Sentence Understanding
  through Inference. (MNLI — used for bart-large-mnli).

### Free tools and services

| Tool | URL | What for |
|---|---|---|
| Groq API | groq.com | Free LLaMA 3.1 70B + vision inference |
| Ollama | ollama.ai | Local LLaVA management |
| Hugging Face | huggingface.co | BLIP-2, bart-large-mnli, Sentence-BERT |
| spaCy | spacy.io | NLP pipeline |
| Tiptap | tiptap.dev | Rich text editor |
| Vercel | vercel.com | Frontend hosting |
| Render | render.com | Backend hosting |
| Supabase | supabase.com | Optional DB upgrade |

### Datasets to build / collect

| Dataset | Source | Size target | When |
|---|---|---|---|
| Designer-engineer JDs | Internshala, Naukri, LinkedIn | 500+ JDs | Late July 2025 |
| Manually annotated JD skills | Annotate the above | 50 JDs fully labeled | August 2025 |
| Classmate portfolios for eval | College network | 20 portfolios | October 2025 |
| Human expert critique baseline | Senior designer-engineer (find a mentor) | 10 portfolios critiqued | October 2025 |

---

*Version 2.0 — Updated after scope review and userflow analysis.*
*This is a living document. Every significant decision made during the project should be
reflected here. Decisions made for quality reasons should be documented with reasoning,
not just outcomes.*

*The goal is not to impress. The goal is to build something that helps real people.*
