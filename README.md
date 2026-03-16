## Real Car Cost

Real Car Cost is a **single-page educational web app** that shows young adults the true long‑term cost of buying an expensive car on payments versus choosing an affordable car and investing the monthly savings for retirement. The experience is designed as a scroll‑story with interactive charts and explanations that move users from **“shock”** at the money lost to **“empowerment”** about what smart choices and compound interest can do.

## Origin

This project was bootstrapped using the **Superpowers plugin for Claude**, which generated:

- **A detailed product and UX design spec** in `docs/superpowers/specs/2026-03-15-real-car-cost-design.md`
- **An end‑to‑end implementation plan** in `docs/superpowers/plans/2026-03-16-real-car-cost.md`

The app itself is intentionally simple to run: a single `index.html` file with embedded CSS and JavaScript, using Chart.js and the Inter font from public CDNs. There is no build step, framework, or backend.

## What the App Does

- **Pre-fills a realistic first‑car scenario** (age, car prices, loan term, APR, retirement age).
- **Lets you adjust inputs** with sliders and number fields to match your own situation.
- **Compares two paths side by side:**
  - An expensive truck/SUV or similar “dream” car.
  - A cheaper, practical car plus investing the payment difference.
- **Visualizes key concepts** with animated charts:
  - Car depreciation versus loan balance (including “underwater” periods).
  - Investment growth from investing the monthly savings over your working life.
  - Lifetime car spending and lifetime wealth on the expensive vs. smart path.
- **Explains the finance terms** (APR, depreciation, compound interest, S&P 500, etc.) with short, tooltip-style definitions.

## How to Run It

- **Open locally**
  - Ensure you have a modern browser (Chrome, Edge, Firefox, Safari).
  - Open `index.html` directly in the browser (no server required).

- **Deploy as a static site**
  - Host `index.html` on any static host (GitHub Pages, Netlify, Vercel, S3, etc.).
  - Make sure the page can load external resources:
    - Chart.js v4 from `https://cdn.jsdelivr.net/npm/chart.js@4`
    - Inter font from Google Fonts

## How to Use the App

- Scroll from top to bottom and:
  - **Read the hero section** to see the headline number counting up (your potential portfolio value).
  - **Tune the inputs** (car prices, down payment, term, APR, ages) to reflect your reality.
  - **Study the comparison cards** to see payment and interest differences.
  - **Explore the charts** to understand depreciation, being underwater, and compound growth.
  - **Review the big picture and summary card** to see how repeating the same choice over decades affects lifetime wealth.

The app is intended for classroom demonstrations, personal exploration, and as a conversation starter about the long‑term tradeoffs between lifestyle purchases and investing.

