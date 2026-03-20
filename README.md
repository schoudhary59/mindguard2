# MindBridge v2 — World-Class Mental Health Platform

> **Disrupting digital mental health: CBT therapy, AI sessions, mood tracking, dementia risk assessment, and personalised health recommendations — in one clean, accessible platform.**

[![Live Demo](https://img.shields.io/badge/Live-Demo-teal)](https://mindbridge-platform.netlify.app)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

---

## 🌟 Features

### Core Clinical
- **AI Therapy Sessions** — Voice-enabled CBT chatbot with adaptive responses, SUDS tracking, crisis detection
- **Mood Log** — Simple emoji-based daily check-ins with 7-day trend chart
- **7-Column Thought Records** — Full CBT thought record: situation, automatic thought, distortion tagging, evidence for/against, balanced thought, emotion shift
- **Activity & Behavioural Activation** — Pleasure/mastery logging with progress tracking (Jacobson et al., 1996)
- **Symptom Scores** — PHQ-9, GAD-7, WSAS trend tracking with severity bands
- **12-Module Programme** — Full transdiagnostic CBT protocol (Barlow Unified Protocol)

### Signature Feature: Dementia Risk Assessment
- **Validated DRS Formula** — Exact implementation of Walters et al. (2016), BMC Medicine 14:6
- Developed on 800,013 UK primary care patients
- Predicts 5-year dementia risk using age, BMI, SBP, smoking, depression, stroke, diabetes, AF, alcohol, deprivation quintile
- **"Get Free Expert Recommendations"** — AI-generated personalised health plan based on risk score
- Recommendations cover: depression treatment, alcohol cessation, BP control, weight management, physical activity, diet (MIND/Mediterranean), cognitive reserve, sleep
- Each recommendation includes specific action steps + evidence citation

### Platform
- **FHIR R4 Patient Import** — 10 patient records from uploaded bundles with auto-calculated DRS
- **Sign in / Sign up** — Email + Google OAuth ready (UI complete, connect backend)
- **Browse without account** — Full access without sign-in
- **Crisis Safety System** — Keyword detection → immediate safety overlay with emergency numbers
- **Audio Library** — Articles with progress tracking + guided breathing exercises
- **Fully responsive** — Desktop sidebar + mobile bottom navigation

---

## 🚀 Deploy to Vercel (2 minutes)

```bash
# 1. Clone / unzip
git clone https://github.com/YOUR_USERNAME/mindbridge.git
cd mindbridge

# 2. Install Vercel CLI (if not installed)
npm i -g vercel

# 3. Deploy
vercel --prod
```

Vercel detects this as a static site automatically. No build step needed.

### Or drag-and-drop on Netlify
1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag the project folder onto the "Deploy manually" dropzone
3. Done — live in 30 seconds

---

## 📁 Project Structure

```
mindbridge/
├── index.html          # Complete SPA — all features, zero dependencies
├── README.md           # This file
├── LICENSE             # MIT License
├── .gitignore
└── vercel.json         # Vercel config (optional, for custom headers)
```

---

## 🔌 Connecting Real Services

The current version uses in-memory state. To make it production-persistent:

### Authentication (Google OAuth)
```js
// Replace signInWithGoogle() with:
const { user } = await supabase.auth.signInWithOAuth({ provider: 'google' })
```

### Database (Supabase — recommended)
```bash
npm install @supabase/supabase-js
```
```js
import { createClient } from '@supabase/supabase-js'
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)

// Save mood entry
await supabase.from('mood_entries').insert({ user_id, score, note, created_at: new Date() })
```

### AI Session (Anthropic Claude API)
```js
// Replace AI_RESPONSES array with real API calls:
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: { 'x-api-key': ANTHROPIC_KEY, 'content-type': 'application/json' },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 500,
    system: CLINICAL_SYSTEM_PROMPT, // See docs/SYSTEM_PROMPT.md
    messages: conversationHistory
  })
})
```

---

## 🧠 Dementia Risk Score Formula

Implements Appendix B from: **Walters K et al. (2016)**. Predicting dementia risk in primary care: development and validation of the Dementia Risk Score (DRS) using routinely collected data. *BMC Medicine* 14:6.

```
P = 0.20921×(age−65.608) − 0.00339×(age−65.608)²
  − 0.0616×(BMI−27.501) + 0.002508×(BMI−27.501)²
  + 0.12854×I(female) − 0.13199×I(antihypertensive)
  + 0.04477×(calYear−2003.719) + [deprivation coefficients]
  − 0.06792×I(ex-smoker) − 0.08657×I(current-smoker)
  + 0.443535×I(alcohol) + 0.833612×I(depression)
  + 0.252833×I(aspirin) + 0.577207×I(stroke/TIA)
  + 0.220728×I(AF) + 0.286701×I(diabetes)

Risk (%) = 100 × [1 − 0.9969^exp(P)]
```

---

## 📊 Evidence Base

| Module | Reference |
|--------|-----------|
| Transdiagnostic CBT | Barlow et al. (2017) Unified Protocol |
| Thought records | Beck (1979) Cognitive Therapy |
| Behavioural Activation | Jacobson et al. (1996), Dimidjian et al. (2006) |
| MBCT / Mindfulness | Segal, Williams & Teasdale (2013) |
| Graded Exposure | Foa & Kozak (1986) |
| Dementia Risk Score | Walters et al. (2016), BMC Medicine 14:6 |
| Dementia recommendations | Livingston et al., Lancet (2020) |
| MIND Diet | Morris et al., Alzheimer's & Dementia (2015) |

---

## ⚖️ Clinical Disclaimer

MindBridge is a supportive tool and does **not** replace therapy with a licensed clinician. It is not a crisis service. Practitioners should supervise clinical use. In an emergency, contact 112 / 999 / 911.

---

## 📄 License

MIT © 2026 MindBridge
