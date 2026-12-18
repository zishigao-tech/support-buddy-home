<p align="center">
  <img src="docs/assets/support-buddy-banner.jpg" alt="Support Buddy — Local-First Intervention & AI Companion App for Kids" width="100%" />
</p>

<h1 align="center">Support Buddy</h1>

<p align="center">
  <strong>Local-First, Privacy-First Intervention &amp; AI Companion Product for Families and Clinics Supporting Children with ASD &amp; Developmental Delays</strong><br />
  <sub>Inspired by VB-MAPP · DTT · Task Analysis · PCI · Offline-Capable · Native Tauri v2 Architecture · Authorization Required</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>简体中文</strong></a> ·
  <a href="#-why-support-buddy">Overview</a> ·
  <a href="#-core-intervention--collaboration-features">Core Features</a> ·
  <a href="#-supported-platforms--highlights">Platforms</a> ·
  <a href="#-licensing--commercial-inquiries">Licensing</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20macOS%20%7C%20Windows%20%7C%20Linux-24C8DB" alt="Cross Platform" />
  <img src="https://img.shields.io/badge/Storage-Local--First%20SQLite-0F766E" alt="Local-First SQLite" />
  <img src="https://img.shields.io/badge/Curriculum-51%20Targets%20%C2%B7%20324%20DTT%20Trials%20%C2%B7%2018%20Chains-F97316" alt="51 Targets 324 DTT Trials 18 Chains" />
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-DC2626" alt="All Rights Reserved" />
</p>

<p align="center">
  <a href="#-licensing--commercial-inquiries">
    <img src="https://img.shields.io/badge/%F0%9F%94%91%20Request%20Authorization-Commercial%20License-F97316?style=for-the-badge" alt="Request Authorization" />
  </a>
  <a href="https://github.com/zishigao-tech/support-buddy-home/issues">
    <img src="https://img.shields.io/badge/%F0%9F%92%AC%20Inquiries%20%26%20Feedback-Issues-6366F1?style=for-the-badge" alt="Inquiries & Feedback" />
  </a>
</p>

> [!CAUTION]
> **Proprietary License Notice (All Rights Reserved)**: Support Buddy is a commercial software product. This repository serves as the official public product showcase and documentation hub (no source code is hosted here). **Prior written authorization from the author is required for any use, copying, modification, redistribution, or commercial/institutional deployment.** See [Licensing & Commercial Inquiries](#-licensing--commercial-inquiries) and [LICENSE](./LICENSE).

---

## 💡 Why Support Buddy?

Parents raising children with autism spectrum disorder (ASD) or speech/developmental delays — and the therapists and clinics who work with them — face everyday barriers:

- **High jargon barrier at home**: Methods like DTT, SDs, prompt fading, and backward chaining are effective, yet intimidating for non-specialist parents to run consistently at home.
- **Fragmented clinic-to-home data**: Paper sheets make it hard to merge therapist sessions with home practice into one timeline and verify cross-setting mastery.
- **Child privacy concerns**: Cloud-only platforms routinely upload sensitive children's audio, profiles, and developmental logs to third-party servers.
- **Missing natural generalization**: Skills practiced at a desk need joyful, motivating everyday contexts (stories, drawing, playful conversation) to carry over into real life.

**Support Buddy** unifies **structured evidence-informed practice**, **therapist–parent data workflows**, and **playful AI generalization** in a **local-first, privacy-first** cross-platform application:

| Everyday Challenge | How Support Buddy Helps |
| :--- | :--- |
| Clinical jargon at home | **51 structured targets · 324 DTT trials · 18 daily-living task chains**, paired with a **Plain-Language Parent Card** layer |
| Hard to spot root blockers | **33-target Prerequisite DAG & VB-MAPP closed loop** automatically backtracks along unmastered hard prerequisites when a child gets stuck, and fast-forwards along VB-MAPP compound edges to unlock downstream targets on mastery |
| Clinic–home sync friction | Exchange per-child **`.supportbuddy` incremental sync packs** for conflict-free merging & cross-subject mastery verification |
| Time-consuming reporting | **One-handed tablet/mobile quick logging** + one-click **post-session delivery cards** & **30/90-day progress summaries** |
| Privacy & offline needs | **Local-First architecture** — core training, logging, and reporting run **100% offline** on your own device |

> [!NOTE]
> **Clinical Disclaimer**: Support Buddy is a home-practice and session-logging aid inspired by VB-MAPP, DTT, Task Analysis (chaining), and PCI principles. It does **not** replace medical diagnosis, clinical assessment, or licensed professional therapy. **AI only assists with drafting and playful generalization — all objective scoring and mastery decisions remain strictly human-led.**

---

## 🧩 Core Intervention & Collaboration Features

### 1. Three Structured Training Modules (Offline-Capable)

> [!IMPORTANT]
> **Gated Training Entry**: Children cannot accidentally enter training modules — unlocking requires a **1.5-second long press + parent/therapist verification** (30-minute window; auto-locks on app close).

| Module | Methodology | Built-In Curriculum | Skill Progression |
| :--- | :--- | :--- | :--- |
| 💬 **Language Expression** | VB-MAPP × DTT | **15 targets · 180 trials** | **Foundations (B1–B5)**: Vocalization, joint attention, pointing/gestures, name response, requesting (mand)<br />**Core (G1–G5)**: Labeling (tact), phrase building, 2-step listener instructions, Q&A (intraverbal), pragmatic functions<br />**Advanced (K1–K5)**: Coherent narration, polite refusal/retrieval, asking for help, relaying messages, phone communication |
| 🧩 **Cognition & Reasoning** | DTT | **18 targets · 144 trials** | **C1–C18**: Identical/non-identical matching, sorting/categorization, colors, shapes, functions, prepositions, quantity, size comparison, sequencing, same/different, cause & exclusion, motor imitation, emotions, daily time order, opposites & state discrimination, error-spotting (find the odd one out), event-outcome prediction |
| 🧸 **Daily Living & Problem Solving** | Task Analysis (Chaining) | **18 step-by-step chains** | **Self-Care (A1–A12)**: Cup drinking, self-feeding, dressing cooperation, toileting signals, handwashing, tidying toys, shoes, wiping table, toothbrushing, packing schoolbag, shopping with money, showering<br />**Problem Solving (P1–P6)**: Reaching out for help, stopping on "no", saying "help me", handling taken items, getting separated, first step in emergencies |

- **Trial-Level Setting Tags (`desk` / `floor` / `home` / `outdoor`)**: Filter trials by the real physical setting where you're practicing right now.
- **Dynamic Material Slots & Smart Rotation**: Pick available household props once before a session to auto-fill prompts; automatically prioritizes least-recently-practiced items, with per-trial skip, extra practice, and **custom tasks**.
- **Single-Chain Progression State Machine & Mastery Gates (VB-MAPP closed loop)**: Language + cognition targets advance one trial at a time along `Tier 1 → 2 → 3`; **node-level gates** (independent ≥80% and ≥3 trials) unlock the next trial, **stage-level gates** (2 consecutive sessions ≥80%) unlock the next tier; non-independent responses trigger **spaced retest after 1 turn** (max 2 per trial) with a new generalization variant, and repeated stalls trigger **two-level backtracking** (drop one tier first, then follow the 33-target DAG to the hard prerequisite). Mastery fast-forwards along VB-MAPP compound edges to unlock downstream targets (K4/K5/C17 capstone → LRU maintenance).
- **Pure-Image Cognition Mode (anti-position-guessing + variants + distractor gradients + error-spotting + sequence slots)**: C1–C5, C9, C10, C11, C16, C17, C18 support pure-image boards; re-testing swaps in a new generalization variant to prevent rote single-image memorization, `Tier 1/2/3` controls distractor count and similarity via **high-contrast → cross-category → same-class neighbors** gradients (with a guaranteed `fallbackPool`); `C16` opposite-pair contrast, `C17` error-spotting (tap the odd-one-out hotspot), `C18` event-outcome prediction (top context card + result options), `C10` sequencing (3 tap-to-fill slots).
- **Backward / Forward / Total-Task Chaining**: Track prompt levels (`independent / verbal / model / physical`) step by step.
- **Plain-Language Parent Guide**: Translates technical terms into clear parent-friendly wording with *"How to start · Wait 3 seconds · What to avoid · Fallback tips"*.

### 2. Prerequisite Backtracking, Therapist–Parent Sync & Reporting

- 🧠 **Prerequisite Dependency Graph (DAG)**: Maps hard and soft prerequisites across all 33 language and cognition targets to surface foundational gaps automatically.
- 🤝 **`.supportbuddy` Incremental Sync Packs**: Share single-child session history between therapists and parents and merge without conflicts to verify cross-subject stability.
- 📱 **Post-Session Delivery Cards & 30/90-Day Reports**: Generate clean, shareable visual summary cards with teacher signature, score trend dots, and home carryover tips — plus 30-day, 90-day, and all-time milestone reports.
- ⚡ **One-Handed Quick Log & Multi-Child Profiles**: Designed for busy therapists managing multiple learners on tablets or phones, writing into the exact same local ledger.
- 🎯 **Interest & Blocker-Aware Adaptive Drafting**: Optionally drafts personalized DTT trial cards or generalization storybook prompts tailored to the child's motivators and recent blockers (with deterministic local offline fallbacks).

### 3. PCI Play Stage & Optional AI Generalization Companion

- 🎈 **6-Category PCI Interactive Play Stage**: Sensory play (bubble pause for eye contact, peek-a-boo), pretend play (doctor, supermarket, kitchen), daily-life scenarios, cooperative games, rhythm music duets, and shared reading.
- 🧸 **4 Distinct AI Companions**: Voice conversation (1-on-1 realtime or group), multimodal image Q&A (discuss photos or drawings), **Magic Drawing Studio** (speech/doodle to art & animation), **Storybook Studio** (4-page character-consistent bilingual audio storybooks with cinema playback, **printable A4 PDF**, and video export), and cooperative mini-games (including a 9-level local SVG puzzle).
- ✨ **Cross-Module Learning Moments**: Capture spontaneous breakthroughs from chat, storybooks, drawing, or games in one tap and fold them directly into monthly/quarterly reports.

### 4. Local-First Privacy & Child Safety

- 💾 **Local SQLite Storage**: All progress logs, profiles, and creations stay on your device by default (with optional private clinic sync backend deployment).
- 🔐 **Encrypted API Key Vault**: Keys are stored in a local encrypted vault and never persisted as plaintext in the UI.
- ⏳ **Screen-Time & Parent Lock**: Configurable 15–60 minute daily eye-care limits, 4-digit parent PIN lock, and age-tiered safety prompts.

---

## 💻 Supported Platforms & Highlights

- 📱 **Android Tablets** (`.apk`, touch-optimized + one-handed session logging)
- 🍎 **macOS** (Apple Silicon & Intel)
- 🪟 **Windows** (Windows 10 / 11 x64)
- 🐧 **Linux** (Ubuntu / Debian)
- ⚡ Built with **Tauri v2 + Rust + React 19 + SQLite** — lightweight native performance with 100% local-first privacy.

---

## 🔑 Licensing & Commercial Inquiries

Support Buddy is a commercial product. **Authorized licensing is required prior to use.** Available licensing options include:

- 👨‍👩‍👧 **Family / Individual License**: Official builds and authorized home usage
- 🏫 **Clinic / Special-Education Center License**: Multi-therapist & multi-learner tablet deployment, branded delivery cards, and optional private sync server
- 🤝 **Custom & Partnership Licensing**: Tailored curriculum modules, white-label deployment, and enterprise integration

**Contact the Author**:
- 💬 WeChat: **`BI1XMI`** *(please include "Support Buddy License" in your friend request)*
- 🐙 GitHub: [@zishigao-tech](https://github.com/zishigao-tech) (or open an inquiry in [Issues](https://github.com/zishigao-tech/support-buddy-home/issues))

---

## 📄 Copyright & License

Copyright © 2026 **zishigao-tech**. **All Rights Reserved.**  
Unauthorized use, copying, modification, redistribution, or commercial exploitation is strictly prohibited. See [LICENSE](./LICENSE) for full terms.
