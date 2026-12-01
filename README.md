# 🌿 FasalVaidya — Offline Edge-AI Crop Disease Doctor

**Built by:** Krishna Singh  
**Track:** Artificial Intelligence & Emerging Technologies  
**Event:** INNOVATE INDIA — Hackathon 2026 (Round 2 Prototype)

## Overview
**FasalVaidya** is an offline-first Progressive Web App (PWA) designed to help Indian smallholder farmers detect crop diseases instantaneously without requiring an active internet connection.

## Key Features
- **100% Offline Edge Inference:** Cached via Service Workers so farmers can diagnose crops even in zero-connectivity rural zones.
- **Sub-50ms Client-Side Processing:** Analyzes leaf lesion patterns and chromatic biomarkers directly on the user's device with zero cloud latency.
- **Bilingual Support (English & हिंदी):** Instant one-tap switching between English and Hindi treatment plans.
- **Voice Audio Readout:** Built-in Web Speech API (`speechSynthesis`) reads out organic and chemical treatments for low-literacy accessibility.
- **Local Offline History:** Stores recent crop scans in `localStorage` for field tracking.

## Tech Stack
- **Frontend & PWA:** HTML5, CSS3, Vanilla JavaScript (ES6+), Service Workers, Web App Manifest
- **Edge Analysis & Voice:** Client-Side Canvas Computer Vision, Web Speech API
- **Hosting:** GitHub Pages / Vercel

## How to Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/fasalvaidya-edge-ai.git