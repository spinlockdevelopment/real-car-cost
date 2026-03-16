# Real Car Cost — Design Specification

## Overview

A single-page educational web application that shows young adults the true cost of buying an expensive car on payments vs. buying an affordable car and investing the difference in retirement. The app pre-fills with median US data for a first-time car buyer and lets users adjust all inputs to explore their own scenario.

**Target audience:** High school students and young adults (18-25), for both independent browsing and classroom use.

**Emotional arc:** Shock (look how much you're losing) → Empowerment (here's what you could do instead).

**Tech stack:** Vanilla HTML/CSS/JavaScript with Chart.js for graphs. No framework, no build step. Single `index.html` file with embedded styles and scripts. Deploys to any static host.

---

## App Structure — Scroll Story Layout

The app is a linear scroll experience. Each section occupies significant viewport space and reveals with smooth scroll-triggered animations. Sections flow top to bottom:

1. Hero
2. Input Panel
3. Side-by-Side Comparison Cards
4. Depreciation Chart + Education Block
5. Investment Growth Chart + Education Block
6. Big Picture Chart
7. Summary Card

---

## Section 1: Hero

**Purpose:** Hook the user immediately with a provocative headline.

**Content:**
- Large bold headline, e.g.: *"Your truck is costing you a million dollars."*
- Subtitle: *"See what happens when you do the math."*
- An animated counter that counts up to the pre-filled retirement total (e.g., counting from $0 to $1,200,000) to immediately create intrigue
- Scroll indicator (down arrow or "See for yourself" CTA)

**Design:** Full viewport height. Dark background. Large white text. Minimal.

---

## Section 2: Input Panel

**Purpose:** Let users customize the scenario. Pre-filled with median defaults.

### Default Values

| Input | Default Value | Range |
|---|---|---|
| Age of first-time buyer | 25 | 18–40 |
| New car price | $35,000 | $10,000–$80,000 |
| Down payment | $5,000 | $0–$30,000 |
| Loan term | 72 months | 24–84 months |
| Loan APR | 6.5% | 0%–15% |
| Affordable alternative price | $15,000 | $5,000–$30,000 |
| Retirement age | 65 | 50–75 |
| S&P 500 avg annual return | 10% | Fixed, displayed for reference |

### Input Style: Sliders with Contextual Vehicle Labels

Each slider has:
- A labeled slider track
- A number field beside it (editable, syncs with slider)
- A contextual label below that updates as the value changes, showing two real vehicles at that price point — one truck/SUV and one practical car

**Vehicle reference labels by price tier:**

| Price Range | Truck/SUV | Practical Car |
|---|---|---|
| ~$10,000 | Used Toyota Tacoma | Used Honda Fit |
| ~$15,000 | Used Ford F-150 | Used Honda Civic |
| ~$25,000 | Used Ram 1500 | New Toyota Corolla |
| ~$35,000 | New Chevy Silverado | New Honda Accord |
| ~$45,000 | New Ford F-150 XLT | New Toyota Camry XSE |
| ~$55,000 | New Ram 1500 Laramie | New Toyota RAV4 Hybrid |
| ~$65,000+ | New F-250 Super Duty | New BMW 3 Series |

Labels display as: *"That's a new Chevy Silverado or a new Honda Accord"*

The same label system applies to the "affordable alternative" slider. For prices below $10,000 (the alternative slider goes down to $5,000), use a generic label: *"That's a reliable used sedan"* or *"That's a used commuter car."*

### Behavior
- All charts and comparison cards update live as inputs change
- Inputs are grouped in a clean card with a header like "Your Scenario"
- On mobile, inputs stack vertically; on desktop, they can be in a 2-column grid within the card

---

## Section 3: Side-by-Side Comparison Cards

**Purpose:** Show the immediate financial difference between the two choices.

**Layout:** Two cards side by side (stacked on mobile).

### Card 1: "Your New Car"
- Vehicle name (from slider label, e.g., "New Chevy Silverado")
- Purchase price: $35,000
- Down payment: $5,000
- Amount financed: $30,000
- Monthly payment: $XXX
- Total paid over loan: $XX,XXX
- Total interest paid: $X,XXX

### Card 2: "The Smart Alternative"
- Vehicle name (from alternative slider label, e.g., "Used Honda Civic")
- Purchase price: $15,000
- Down payment: capped at the lesser of the user's down payment or the alternative car price (e.g., $5,000 down on a $15,000 car = $10,000 financed; $5,000 down on a $5,000 car = $0 financed, paid in cash)
- Amount financed: alternative price minus (capped) down payment
- Same loan term and APR as the expensive car
- Monthly payment: $XXX
- Total paid over loan: $XX,XXX
- Total interest paid: $X,XXX

### Difference Callout
A highlighted banner between/below the cards:
- *"That's $XXX/month you could be investing"*
- *"Over the loan term, that's $XX,XXX in savings"*

**Color coding:** Card 1 uses red/orange tones (money leaving). Card 2 uses green/teal tones (smart choice).

---

## Section 4: Depreciation Chart + Education

### Chart 1: The Depreciation Curve

**Type:** Line chart (Chart.js)

**X-axis:** Years (0–10)
**Y-axis:** Dollar value

**Lines:**
1. **Car value over time** — starts at purchase price, drops steeply (~20% year 1, then ~15% per year). Standard depreciation curve.
2. **Loan balance over time** — starts at amount financed, decreases linearly (amortized).

**Visual highlight:** The area where the loan balance exceeds the car value is shaded red — this is the "underwater" zone. A label or tooltip explains: *"You owe more than it's worth."*

**Both cars shown:** The affordable alternative's depreciation is also plotted (lighter line) to show it holds value better relative to what's owed.

### Education Block: "What is Depreciation?"

> Your car loses value the second you drive it off the lot. A new car drops about 20% in the first year alone and around 60% by year five. That $35,000 truck? It could be worth $14,000 in five years — but you still owe the bank $18,000. That gap is real money you've lost.

### Education Block: "The Hidden Cost of a Car Loan"

> You're not just paying for the truck — you're paying the bank for the privilege of borrowing their money. On a $30,000 loan at 6.5% for 6 years, you'll pay over $X,000 in interest alone. That money doesn't buy you anything. It just disappears.

---

## Section 5: Investment Growth Chart + Education

### Chart 2: The Investment Growth Curve

**Type:** Line chart (Chart.js)

**X-axis:** Age (from current age to retirement age)
**Y-axis:** Dollar value

**Lines:**
1. **Total contributions** — the monthly difference invested each month, plotted as a steadily rising line. Shows what you put in.
2. **Portfolio value (with compound growth)** — starts tracking contributions closely, then curves upward exponentially as compound interest kicks in. Uses 10% annual return (S&P 500 historical average).

**Visual highlight:** The gap between the two lines is shaded green — this is the "free money" from compound interest. A label: *"This is compound interest working for you."*

**Key data points called out on chart (conditional — only displayed if age falls within the user's range):**
- Age 35 (10 years in): portfolio value vs. contributions
- Age 45 (20 years in): the curve is visibly pulling away
- Retirement age: the final number, prominently displayed

### Education Block: "What is Compound Interest?"

> When your money earns a return, that return earns a return too. And then that earns a return. It snowballs. Put away $300/month starting at 25, and by 65 you could have over $600,000 — but you only put in about $144,000 of your own money. The rest? That's compound interest doing the heavy lifting.

### Education Block: "Why Time is Your Superpower"

> At 25, you have 40 years until retirement. That's 40 years of compounding. Starting at 25 instead of 30 could mean hundreds of thousands more by retirement — not because you invested more, but because you started earlier. Time is the one thing you can't get back, and right now you have more of it than you ever will again.

---

## Section 6: Big Picture Chart

### Chart 3: Lifetime Cost vs. Lifetime Wealth

**Type:** Bar chart (Chart.js)

**Concept:** Assumes the user repeats their car-buying pattern every [loan term] years for their entire working life (current age to retirement age). Compares:

**Bar 1: "The Expensive Car Path"**
- Total spent on car payments over a lifetime (purchase price + interest, repeated)
- Number of cars bought
- Total depreciation loss

**Bar 2: "The Smart Path"**
- Total spent on the affordable alternative (less total, repeated)
- Total invested (the monthly difference, every month, for the full period)
- Portfolio value at retirement

**Callout:** The difference between these two numbers. This is the jaw-dropper — potentially $500K–$1M+.

---

## Section 7: Summary Card

**Purpose:** Screenshot-ready, shareable result.

**Layout:** A styled card with clear visual hierarchy.

**Content:**
```
If you drive a [Used Honda Civic] instead of a [New Chevy Silverado]...
And invest the $XXX/month difference...

By age 65, you'd have:
$XXX,XXX

You contributed: $XXX,XXX
Compound interest earned: $XXX,XXX

Total spent on expensive cars (lifetime): $XXX,XXX
Total spent on smart cars (lifetime): $XXX,XXX

[App name + URL watermark]
```

**Design:**
- Dark card with bold numbers
- Green accent for the wealth number
- Red accent for the money lost number
- Compact enough to fit in a phone screenshot
- App URL watermark at the bottom for discoverability when shared

---

## Tooltips

Interactive tooltips on hover (desktop) and tap (mobile) for key financial terms throughout the app:

| Term | Tooltip |
|---|---|
| APR | The annual percentage rate — the yearly cost of borrowing money, including fees. |
| Principal | The original amount you borrowed, before interest. |
| Interest | The fee the bank charges you for borrowing their money. |
| Depreciation | How much value your car loses over time. |
| Compound Interest | When your investment earnings generate their own earnings. Money making money. |
| S&P 500 | An index tracking 500 of the largest US companies. A common benchmark for stock market performance. |
| Index Fund | A type of investment that automatically tracks a market index like the S&P 500. Low fees, broad diversification. |
| Nominal Return | The return before accounting for inflation. The actual percentage your investment grew. |
| Inflation | The gradual increase in prices over time. $100 today buys less than $100 did 10 years ago. |

Tooltips are styled as small popover cards. One sentence max. Triggered by dotted-underline text styling. On desktop: hover to show, mouseout to hide. On mobile: tap to show, tap anywhere else to dismiss.

---

## Visual Design

### Theme
- **Dark theme** — dark charcoal/navy background (#0f172a or similar)
- **Vibrant accents** — red/orange for money lost, green/teal for money gained
- Charts use these same accent colors on the dark background for maximum pop

### Typography
- Clean sans-serif font (Inter, loaded from Google Fonts)
- Large bold numbers for key figures (48px+)
- Body text at comfortable reading size (18px)
- High contrast white text on dark backgrounds

### Color Palette
- Background: #0f172a (dark navy)
- Surface/cards: #1e293b (slightly lighter)
- Text primary: #f8fafc (near white)
- Text secondary: #94a3b8 (muted gray)
- Accent negative: #ef4444 (red) / #f97316 (orange)
- Accent positive: #10b981 (green) / #14b8a6 (teal)
- Accent info: #3b82f6 (blue)

### Animations
- Numbers count up/down smoothly when inputs change
- Charts animate data transitions
- Sections fade in on scroll (Intersection Observer API)
- Summary card has a subtle glow/pulse to draw attention

### Responsive Design
- Mobile-first approach
- Single column on mobile, side-by-side elements on desktop (768px+ breakpoint)
- Sliders are full-width on mobile
- Charts resize fluidly
- Summary card is optimized for phone screenshot dimensions

---

## Technical Details

### File Structure
```
index.html          — the entire application (HTML + embedded CSS + JS)
```

Single file. CSS in a `<style>` tag, JavaScript in a `<script>` tag. Chart.js loaded from CDN.

### External Dependencies
- **Chart.js** (CDN) — charting library
- **Inter font** (Google Fonts CDN) — typography

### Calculations

**Monthly payment:**
```
When APR > 0%:
  M = P * [r(1+r)^n] / [(1+r)^n - 1]
  where P = principal, r = monthly rate (APR/12), n = number of months

When APR = 0%:
  M = P / n  (simple division, avoids division by zero)
```

**Depreciation:**
```
Year 1: value = price * 0.80 (20% loss)
Year 2+: value = previous * 0.85 (15% loss per year, constant rate)
```

**Investment growth (compound interest):**
```
The user invests the monthly payment difference for their entire working life
(from current age to retirement age), not just during the first loan term.

The assumption: if you chose the cheaper car, you'd keep investing that same
monthly difference every month — even after both loans are paid off — because
you've built the habit and the money is available. This is the "Smart Path"
lifestyle choice, not a one-time loan arbitrage.

For each month from current age to retirement:
  balance = balance * (1 + monthlyRate) + monthlyContribution
where monthlyRate = annualReturn / 12
      monthlyContribution = (expensivePayment - cheapPayment)
```

**Lifetime projections:**
```
Assume car replacement every [loan term] years from current age to retirement age.
Total cars = Math.floor((retirementAge - currentAge) / (loanTerm / 12))
Any remaining years after the last loan ends are investment-only years (no car payment).
Same nominal price used for each replacement (no inflation adjustment).
```

### Input Validation & Edge Cases

- **Down payment exceeds car price:** Clamp down payment to the car's price for both the expensive and alternative car independently (result: $0 financed, car paid in cash). The down payment slider itself does not dynamically change range — clamping happens silently in the calculation.
- **Alternative car price exceeds expensive car price:** Show a friendly message: *"Your alternative costs more than the expensive car — try adjusting the prices."* Set investment contribution to $0 and hide the investment charts.
- **0% APR:** Use simple division for monthly payment (P / n) to avoid division by zero
- **Input performance:** Debounce chart updates by 100ms on slider `input` events and number field `input` events to prevent jank on lower-end devices

### Reset Button

A "Reset to Defaults" button at the top of the input panel restores all sliders to their median pre-filled values.

### Browser Support
Modern browsers (Chrome, Firefox, Safari, Edge). No IE support needed. Uses ES6+, CSS Grid, CSS Custom Properties, Intersection Observer.

### Chart.js Version
Use Chart.js v4.x (latest stable), loaded from CDN with a pinned major version.

### Open Graph Meta Tags
Include og:title, og:description, and og:image meta tags so the page previews well when shared on social media. The og:image can be a static preview graphic or a default summary card image.

---

## What This App Is NOT

- Not a comprehensive financial planning tool
- Not investment advice (should include a small disclaimer)
- Not accounting for insurance, gas, maintenance differences (keeps it simple)
- Not inflation-adjusted (uses nominal returns for bigger, more impactful numbers; educational note explains this)

---

## Disclaimer

Small footer text:
> "This tool is for educational purposes only and does not constitute financial advice. Past market performance does not guarantee future results. The S&P 500 historical average return of ~10% is nominal (not adjusted for inflation). Actual investment returns will vary."
