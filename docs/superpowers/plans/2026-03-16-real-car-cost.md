# Real Car Cost Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-page educational web app showing young adults the true cost of buying an expensive car vs. investing the difference.

**Architecture:** Single `index.html` file with embedded CSS (`<style>`) and JS (`<script>`). Scroll-story layout with 7 sections. Chart.js v4.x from CDN for charts. Inter font from Google Fonts. All calculations in pure JS. No build step.

**Tech Stack:** Vanilla HTML/CSS/JS, Chart.js v4.x (CDN), Inter font (Google Fonts CDN)

**Spec:** `docs/superpowers/specs/2026-03-15-real-car-cost-design.md`

---

## Chunk 1: Foundation + Calculation Engine + Input Panel

### Task 1: HTML Skeleton + CSS Foundation

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the base HTML document**

Create `index.html` with:
- DOCTYPE, lang="en", charset UTF-8, viewport meta
- OG meta tags (og:title="Real Car Cost", og:description="See the true cost of buying an expensive car vs. investing the difference")
- Google Fonts link for Inter (weights 400, 600, 700)
- Chart.js v4 CDN script tag (pinned to v4): `https://cdn.jsdelivr.net/npm/chart.js@4`
- Empty `<style>` block
- Empty `<main>` with 7 section placeholders (id="hero", id="inputs", id="comparison", id="depreciation", id="investment", id="big-picture", id="summary")
- Empty `<script>` block
- Footer with disclaimer text

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Real Car Cost</title>
  <meta property="og:title" content="Real Car Cost">
  <meta property="og:description" content="See the true cost of buying an expensive car vs. investing the difference.">
  <meta property="og:type" content="website">
  <meta property="og:image" content=""><!-- TODO: add preview image URL when deployed -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>
  <style>
    /* CSS goes here */
  </style>
</head>
<body>
  <main>
    <section id="hero"></section>
    <section id="inputs"></section>
    <section id="comparison"></section>
    <section id="depreciation"></section>
    <section id="investment"></section>
    <section id="big-picture"></section>
    <section id="summary"></section>
  </main>
  <footer>
    <p>This tool is for educational purposes only and does not constitute financial advice. Past market performance does not guarantee future results. The S&amp;P 500 historical average return of ~10% is nominal (not adjusted for inflation). Actual investment returns will vary.</p>
  </footer>
  <script>
    // JS goes here
  </script>
</body>
</html>
```

- [ ] **Step 2: Add CSS custom properties and base styles**

Inside the `<style>` block, add:

```css
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  --bg: #0f172a;
  --surface: #1e293b;
  --text: #f8fafc;
  --text-muted: #94a3b8;
  --negative: #ef4444;
  --negative-alt: #f97316;
  --positive: #10b981;
  --positive-alt: #14b8a6;
  --info: #3b82f6;
  --font: 'Inter', sans-serif;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: var(--font);
  background: var(--bg);
  color: var(--text);
  font-size: 18px;
  line-height: 1.6;
}

main {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 1rem;
}

section {
  padding: 4rem 0;
}

footer {
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem 1rem;
  color: var(--text-muted);
  font-size: 0.75rem;
  text-align: center;
  border-top: 1px solid var(--surface);
}
```

- [ ] **Step 3: Verify skeleton**

Run: Open `index.html` in a browser.
Expected: Dark navy page with 7 empty sections, footer disclaimer visible at bottom, Inter font loaded.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: HTML skeleton with CSS foundation and dark theme"
```

---

### Task 2: Calculation Engine

**Files:**
- Modify: `index.html` (inside `<script>` block)

All calculation functions go inside the `<script>` tag. These are pure functions with no DOM dependencies, so they can be tested in the browser console.

- [ ] **Step 1: Write monthly payment function**

```javascript
function calcMonthlyPayment(principal, annualRate, months) {
  if (principal <= 0) return 0;
  if (annualRate === 0) return principal / months;
  const r = annualRate / 100 / 12;
  return principal * (r * Math.pow(1 + r, months)) / (Math.pow(1 + r, months) - 1);
}
```

- [ ] **Step 2: Write depreciation function**

```javascript
function calcDepreciation(price, years) {
  const values = [price];
  for (let y = 1; y <= years; y++) {
    if (y === 1) {
      values.push(price * 0.80);
    } else {
      values.push(values[y - 1] * 0.85);
    }
  }
  return values;
}
```

- [ ] **Step 3: Write loan balance over time function**

```javascript
function calcLoanBalance(principal, annualRate, totalMonths, years) {
  const monthly = calcMonthlyPayment(principal, annualRate, totalMonths);
  const r = annualRate / 100 / 12;
  const balances = [principal];
  let balance = principal;
  for (let y = 1; y <= years; y++) {
    for (let m = 0; m < 12; m++) {
      const monthIndex = (y - 1) * 12 + m;
      if (monthIndex >= totalMonths) {
        balance = 0;
        break;
      }
      const interest = annualRate === 0 ? 0 : balance * r;
      balance = balance + interest - monthly;
      if (balance < 0) balance = 0;
    }
    balances.push(balance);
  }
  return balances;
}
```

- [ ] **Step 4: Write investment growth function**

```javascript
function calcInvestmentGrowth(monthlyContribution, annualReturn, months) {
  const r = annualReturn / 100 / 12;
  const data = { balances: [0], contributions: [0] };
  let balance = 0;
  let totalContributed = 0;
  for (let m = 1; m <= months; m++) {
    balance = balance * (1 + r) + monthlyContribution;
    totalContributed += monthlyContribution;
    if (m % 12 === 0) {
      data.balances.push(balance);
      data.contributions.push(totalContributed);
    }
  }
  // If months aren't evenly divisible by 12, push final values
  if (months % 12 !== 0) {
    data.balances.push(balance);
    data.contributions.push(totalContributed);
  }
  return data;
}
```

- [ ] **Step 5: Write lifetime projection function**

```javascript
function calcLifetime(expensivePrice, expensiveDown, altPrice, altDown, annualRate, loanMonths, currentAge, retireAge, annualReturn) {
  // Clamp down payments defensively
  expensiveDown = Math.min(expensiveDown, expensivePrice);
  altDown = Math.min(altDown, altPrice);

  const years = retireAge - currentAge;
  const loanYears = loanMonths / 12;
  const numCars = Math.floor(years / loanYears);

  const expPrincipal = Math.max(0, expensivePrice - expensiveDown);
  const altPrincipal = Math.max(0, altPrice - altDown);

  const expMonthly = calcMonthlyPayment(expPrincipal, annualRate, loanMonths);
  const altMonthly = calcMonthlyPayment(altPrincipal, annualRate, loanMonths);
  const expTotalPerCar = expensiveDown + expMonthly * loanMonths;
  const altTotalPerCar = altDown + altMonthly * loanMonths;

  const expLifetimeSpent = expTotalPerCar * numCars;
  const altLifetimeSpent = altTotalPerCar * numCars;

  // Depreciation loss per car (value lost = price - value at end of loan term)
  const expDepAtEnd = calcDepreciation(expensivePrice, Math.ceil(loanYears));
  const expDepLoss = expensivePrice - expDepAtEnd[expDepAtEnd.length - 1];
  const totalDepreciationLoss = expDepLoss * numCars;

  const monthlyDiff = expMonthly - altMonthly;
  const totalInvestmentMonths = years * 12;
  const investmentData = calcInvestmentGrowth(monthlyDiff, annualReturn, totalInvestmentMonths);

  return {
    numCars,
    expLifetimeSpent,
    altLifetimeSpent,
    totalDepreciationLoss,
    monthlyDiff,
    portfolioValue: investmentData.balances[investmentData.balances.length - 1],
    totalContributed: investmentData.contributions[investmentData.contributions.length - 1],
    investmentData
  };
}
```

- [ ] **Step 6: Verify calculations in browser console**

Open browser console and run:
```javascript
// Monthly payment: $30k at 6.5% for 72 months should be ~$504
console.log(calcMonthlyPayment(30000, 6.5, 72)); // ~504.57

// Depreciation: $35k car after 5 years
console.log(calcDepreciation(35000, 5)); // [35000, 28000, 23800, 20230, 17195.5, 14616.175]

// Investment: $300/mo at 10% for 40 years (480 months)
const inv = calcInvestmentGrowth(300, 10, 480);
console.log(inv.balances[inv.balances.length - 1]); // ~1,897,224 (approximate)
```

Expected: Values should be reasonable. Monthly payment ~$504, depreciation drops steeply, investment grows to ~$1.9M.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: add calculation engine (payments, depreciation, investment, lifetime)"
```

---

### Task 3: Input Panel (Section 2)

**Files:**
- Modify: `index.html` (HTML in `#inputs` section, CSS in `<style>`, JS in `<script>`)

- [ ] **Step 1: Add vehicle label lookup data and function**

In the `<script>` block, add the vehicle reference data and lookup function:

```javascript
const vehicleTiers = [
  { max: 12500, truck: 'Used Toyota Tacoma', car: 'Used Honda Fit' },
  { max: 20000, truck: 'Used Ford F-150', car: 'Used Honda Civic' },
  { max: 30000, truck: 'Used Ram 1500', car: 'New Toyota Corolla' },
  { max: 40000, truck: 'New Chevy Silverado', car: 'New Honda Accord' },
  { max: 50000, truck: 'New Ford F-150 XLT', car: 'New Toyota Camry XSE' },
  { max: 60000, truck: 'New Ram 1500 Laramie', car: 'New Toyota RAV4 Hybrid' },
  { max: Infinity, truck: 'New F-250 Super Duty', car: 'New BMW 3 Series' }
];

function getVehicleLabel(price) {
  if (price < 10000) return "That's a reliable used sedan";
  const tier = vehicleTiers.find(t => price <= t.max);
  return `That's a ${tier.truck} or a ${tier.car}`;
}

function getVehicleNames(price) {
  if (price < 10000) return { truck: 'Used commuter car', car: 'Used commuter car' };
  const tier = vehicleTiers.find(t => price <= t.max);
  return { truck: tier.truck, car: tier.car };
}
```

- [ ] **Step 2: Add input panel HTML**

Replace the empty `#inputs` section with:

```html
<section id="inputs">
  <div class="card">
    <div class="card-header">
      <h2>Your Scenario</h2>
      <button id="reset-btn" type="button">Reset to Defaults</button>
    </div>
    <div class="inputs-grid">
      <div class="input-group">
        <label for="age">Age of first-time buyer</label>
        <div class="slider-row">
          <input type="range" id="age" min="18" max="40" value="25">
          <input type="number" id="age-num" min="18" max="40" value="25">
        </div>
      </div>
      <div class="input-group">
        <label for="car-price">New car price</label>
        <div class="slider-row">
          <input type="range" id="car-price" min="10000" max="80000" step="1000" value="35000">
          <input type="number" id="car-price-num" min="10000" max="80000" step="1000" value="35000">
        </div>
        <span class="vehicle-label" id="car-price-label"></span>
      </div>
      <div class="input-group">
        <label for="down-payment">Down payment</label>
        <div class="slider-row">
          <input type="range" id="down-payment" min="0" max="30000" step="500" value="5000">
          <input type="number" id="down-payment-num" min="0" max="30000" step="500" value="5000">
        </div>
      </div>
      <div class="input-group">
        <label for="loan-term">Loan term (months)</label>
        <div class="slider-row">
          <input type="range" id="loan-term" min="24" max="84" step="12" value="72">
          <input type="number" id="loan-term-num" min="24" max="84" step="12" value="72">
        </div>
      </div>
      <div class="input-group">
        <label for="apr">Loan APR (%)</label>
        <div class="slider-row">
          <input type="range" id="apr" min="0" max="15" step="0.1" value="6.5">
          <input type="number" id="apr-num" min="0" max="15" step="0.1" value="6.5">
        </div>
      </div>
      <div class="input-group">
        <label for="alt-price">Affordable alternative price</label>
        <div class="slider-row">
          <input type="range" id="alt-price" min="5000" max="30000" step="1000" value="15000">
          <input type="number" id="alt-price-num" min="5000" max="30000" step="1000" value="15000">
        </div>
        <span class="vehicle-label" id="alt-price-label"></span>
      </div>
      <div class="input-group">
        <label for="retire-age">Retirement age</label>
        <div class="slider-row">
          <input type="range" id="retire-age" min="50" max="75" value="65">
          <input type="number" id="retire-age-num" min="50" max="75" value="65">
        </div>
      </div>
      <div class="input-group">
        <label>S&amp;P 500 avg annual return</label>
        <div class="slider-row">
          <span class="fixed-value">10%</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Add input panel CSS**

```css
.card {
  background: var(--surface);
  border-radius: 1rem;
  padding: 2rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.card-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
}

#reset-btn {
  background: transparent;
  border: 1px solid var(--text-muted);
  color: var(--text-muted);
  padding: 0.4rem 1rem;
  border-radius: 0.5rem;
  cursor: pointer;
  font-family: var(--font);
  font-size: 0.875rem;
  transition: border-color 0.2s, color 0.2s;
}

#reset-btn:hover {
  border-color: var(--text);
  color: var(--text);
}

.inputs-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.25rem;
}

@media (min-width: 768px) {
  .inputs-grid {
    grid-template-columns: 1fr 1fr;
  }
}

.input-group label {
  display: block;
  font-size: 0.875rem;
  color: var(--text-muted);
  margin-bottom: 0.4rem;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.slider-row input[type="range"] {
  flex: 1;
  accent-color: var(--info);
}

.slider-row input[type="number"] {
  width: 5.5rem;
  background: var(--bg);
  border: 1px solid var(--text-muted);
  color: var(--text);
  padding: 0.3rem 0.5rem;
  border-radius: 0.375rem;
  font-family: var(--font);
  font-size: 0.9rem;
  text-align: right;
}

.slider-row input[type="number"]:focus {
  outline: 2px solid var(--info);
  border-color: transparent;
}

.fixed-value {
  font-size: 1.1rem;
  font-weight: 600;
}

.vehicle-label {
  display: block;
  font-size: 0.8rem;
  color: var(--text-muted);
  font-style: italic;
  margin-top: 0.25rem;
  min-height: 1.2em;
}
```

- [ ] **Step 4: Add input sync JS and state management**

```javascript
const DEFAULTS = {
  age: 25, carPrice: 35000, downPayment: 5000, loanTerm: 72,
  apr: 6.5, altPrice: 15000, retireAge: 65, annualReturn: 10
};

const state = { ...DEFAULTS };

const inputs = {
  age:         { range: 'age',         number: 'age-num' },
  carPrice:    { range: 'car-price',   number: 'car-price-num' },
  downPayment: { range: 'down-payment',number: 'down-payment-num' },
  loanTerm:    { range: 'loan-term',   number: 'loan-term-num' },
  apr:         { range: 'apr',         number: 'apr-num' },
  altPrice:    { range: 'alt-price',   number: 'alt-price-num' },
  retireAge:   { range: 'retire-age',  number: 'retire-age-num' }
};

function syncInputs() {
  for (const [key, ids] of Object.entries(inputs)) {
    document.getElementById(ids.range).value = state[key];
    document.getElementById(ids.number).value = state[key];
  }
  document.getElementById('car-price-label').textContent = getVehicleLabel(state.carPrice);
  document.getElementById('alt-price-label').textContent = getVehicleLabel(state.altPrice);
}

let debounceTimer;
function onInputChange() {
  clearTimeout(debounceTimer);
  debounceTimer = setTimeout(() => {
    updateAll();
  }, 100);
}

function bindInputs() {
  for (const [key, ids] of Object.entries(inputs)) {
    const range = document.getElementById(ids.range);
    const num = document.getElementById(ids.number);
    range.addEventListener('input', () => {
      state[key] = parseFloat(range.value);
      num.value = range.value;
      if (key === 'carPrice') document.getElementById('car-price-label').textContent = getVehicleLabel(state.carPrice);
      if (key === 'altPrice') document.getElementById('alt-price-label').textContent = getVehicleLabel(state.altPrice);
      onInputChange();
    });
    num.addEventListener('input', () => {
      const val = parseFloat(num.value);
      if (!isNaN(val)) {
        state[key] = val;
        range.value = val;
        if (key === 'carPrice') document.getElementById('car-price-label').textContent = getVehicleLabel(state.carPrice);
        if (key === 'altPrice') document.getElementById('alt-price-label').textContent = getVehicleLabel(state.altPrice);
        onInputChange();
      }
    });
  }
  document.getElementById('reset-btn').addEventListener('click', () => {
    Object.assign(state, DEFAULTS);
    syncInputs();
    updateAll();
  });
}

function updateAll() {
  // Will be filled in as we add sections
}

function init() {
  syncInputs();
  bindInputs();
  updateAll();
}

document.addEventListener('DOMContentLoaded', init);
```

- [ ] **Step 5: Verify input panel**

Run: Open `index.html` in browser.
Expected: Input panel card visible with dark theme. Sliders sync with number fields bidirectionally. Vehicle labels update when car price or alternative price sliders move. Reset button restores defaults.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add input panel with sliders, vehicle labels, and state management"
```

---

## Chunk 2: Comparison Cards + Charts

### Task 4: Side-by-Side Comparison Cards (Section 3)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add comparison card HTML**

Replace empty `#comparison` section:

```html
<section id="comparison">
  <div class="comparison-grid">
    <div class="card comparison-card card-negative">
      <h3>Your New Car</h3>
      <p class="vehicle-name" id="comp-exp-name"></p>
      <dl class="stat-list">
        <div><dt>Purchase price</dt><dd id="comp-exp-price"></dd></div>
        <div><dt>Down payment</dt><dd id="comp-exp-down"></dd></div>
        <div><dt>Amount financed</dt><dd id="comp-exp-financed"></dd></div>
        <div><dt>Monthly payment</dt><dd id="comp-exp-monthly"></dd></div>
        <div><dt>Total paid over loan</dt><dd id="comp-exp-total"></dd></div>
        <div><dt>Total interest paid</dt><dd id="comp-exp-interest"></dd></div>
      </dl>
    </div>
    <div class="card comparison-card card-positive">
      <h3>The Smart Alternative</h3>
      <p class="vehicle-name" id="comp-alt-name"></p>
      <dl class="stat-list">
        <div><dt>Purchase price</dt><dd id="comp-alt-price"></dd></div>
        <div><dt>Down payment</dt><dd id="comp-alt-down"></dd></div>
        <div><dt>Amount financed</dt><dd id="comp-alt-financed"></dd></div>
        <div><dt>Monthly payment</dt><dd id="comp-alt-monthly"></dd></div>
        <div><dt>Total paid over loan</dt><dd id="comp-alt-total"></dd></div>
        <div><dt>Total interest paid</dt><dd id="comp-alt-interest"></dd></div>
      </dl>
    </div>
  </div>
  <div class="card difference-callout" id="difference-callout">
    <p id="diff-monthly"></p>
    <p id="diff-total"></p>
  </div>
  <p class="alt-warning" id="alt-warning" hidden>Your alternative costs more than the expensive car — try adjusting the prices.</p>
</section>
```

- [ ] **Step 2: Add comparison CSS**

```css
.comparison-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

@media (min-width: 768px) {
  .comparison-grid {
    grid-template-columns: 1fr 1fr;
  }
}

.comparison-card h3 {
  font-size: 1.25rem;
  margin-bottom: 0.25rem;
}

.vehicle-name {
  font-size: 0.9rem;
  font-style: italic;
  margin-bottom: 1rem;
}

.card-negative {
  border-top: 3px solid var(--negative);
}

.card-negative .vehicle-name { color: var(--negative-alt); }

.card-positive {
  border-top: 3px solid var(--positive);
}

.card-positive .vehicle-name { color: var(--positive-alt); }

.stat-list div {
  display: flex;
  justify-content: space-between;
  padding: 0.4rem 0;
  border-bottom: 1px solid rgba(148,163,184,0.15);
}

.stat-list dt {
  color: var(--text-muted);
  font-size: 0.9rem;
}

.stat-list dd {
  font-weight: 600;
  font-size: 0.95rem;
}

.difference-callout {
  text-align: center;
  background: linear-gradient(135deg, var(--surface), #1a2e45);
  border: 1px solid var(--positive);
}

.difference-callout p {
  font-size: 1.15rem;
  margin: 0.5rem 0;
}

.difference-callout p:first-child {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--positive);
}

.alt-warning {
  text-align: center;
  color: var(--negative-alt);
  font-weight: 600;
  margin-top: 1rem;
}
```

- [ ] **Step 3: Add comparison update logic**

Add a `fmt` currency formatter and `updateComparison()` function, and call it from `updateAll()`:

```javascript
const fmt = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 });
const fmtCents = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 2 });

function updateComparison() {
  const { carPrice, downPayment, loanTerm, apr, altPrice } = state;

  const expDown = Math.min(downPayment, carPrice);
  const expPrincipal = Math.max(0, carPrice - expDown);
  const expMonthly = calcMonthlyPayment(expPrincipal, apr, loanTerm);
  const expTotal = expDown + expMonthly * loanTerm;
  const expInterest = expTotal - carPrice;

  const altDown = Math.min(downPayment, altPrice);
  const altPrincipal = Math.max(0, altPrice - altDown);
  const altMonthly = calcMonthlyPayment(altPrincipal, apr, loanTerm);
  const altTotal = altDown + altMonthly * loanTerm;
  const altInterest = altTotal - altPrice;

  const expNames = getVehicleNames(carPrice);
  const altNames = getVehicleNames(altPrice);

  document.getElementById('comp-exp-name').textContent = expNames.truck;
  document.getElementById('comp-exp-price').textContent = fmt.format(carPrice);
  document.getElementById('comp-exp-down').textContent = fmt.format(expDown);
  document.getElementById('comp-exp-financed').textContent = fmt.format(expPrincipal);
  document.getElementById('comp-exp-monthly').textContent = fmtCents.format(expMonthly);
  document.getElementById('comp-exp-total').textContent = fmt.format(expTotal);
  document.getElementById('comp-exp-interest').textContent = fmt.format(expInterest);

  document.getElementById('comp-alt-name').textContent = altNames.car;
  document.getElementById('comp-alt-price').textContent = fmt.format(altPrice);
  document.getElementById('comp-alt-down').textContent = fmt.format(altDown);
  document.getElementById('comp-alt-financed').textContent = fmt.format(altPrincipal);
  document.getElementById('comp-alt-monthly').textContent = fmtCents.format(altMonthly);
  document.getElementById('comp-alt-total').textContent = fmt.format(altTotal);
  document.getElementById('comp-alt-interest').textContent = fmt.format(altInterest);

  const monthlyDiff = expMonthly - altMonthly;
  const totalDiff = expTotal - altTotal;

  const warning = document.getElementById('alt-warning');
  const callout = document.getElementById('difference-callout');

  if (altPrice > carPrice) {
    warning.hidden = false;
    callout.hidden = true;
  } else {
    warning.hidden = true;
    callout.hidden = false;
    document.getElementById('diff-monthly').textContent = `That's ${fmtCents.format(monthlyDiff)}/month you could be investing`;
    document.getElementById('diff-total').textContent = `Over the loan term, that's ${fmt.format(totalDiff)} in savings`;
  }
}
```

Update the `updateAll()` function:

```javascript
function updateAll() {
  updateComparison();
}
```

- [ ] **Step 4: Verify comparison cards**

Run: Open browser, adjust sliders.
Expected: Two cards show side by side (desktop) or stacked (mobile). Numbers update live. Vehicle names change with price. Warning appears when alt price >= car price.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add side-by-side comparison cards with live calculations"
```

---

### Task 5: Depreciation Chart (Section 4)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add depreciation section HTML**

Replace empty `#depreciation` section:

```html
<section id="depreciation">
  <h2>Where Your Money Goes</h2>
  <div class="card chart-container">
    <canvas id="depreciation-chart"></canvas>
  </div>
  <div class="education-block">
    <h3>What is Depreciation?</h3>
    <p>Your car loses value the second you drive it off the lot. A new car drops about 20% in the first year alone and around 60% by year five. That <span class="dep-car-price">$35,000</span> truck? It could be worth <span class="dep-car-midyr-val">$14,000</span> in <span class="dep-mid-years">5</span> years — but you still owe the bank <span class="dep-loan-midyr">$18,000</span>. That gap is real money you've lost.</p>
  </div>
  <div class="education-block">
    <h3>The Hidden Cost of a Car Loan</h3>
    <p>You're not just paying for the truck — you're paying the bank for the privilege of borrowing their money. On a <span class="dep-financed">$30,000</span> loan at <span class="dep-apr">6.5%</span> for <span class="dep-years">6</span> years, you'll pay over <span class="dep-interest">$X,000</span> in interest alone. That money doesn't buy you anything. It just disappears.</p>
  </div>
</section>
```

- [ ] **Step 2: Add chart and education CSS**

```css
.chart-container {
  position: relative;
  height: 350px;
}

.chart-container canvas {
  width: 100% !important;
  height: 100% !important;
}

.education-block {
  margin-top: 2rem;
  padding: 1.5rem;
  background: var(--surface);
  border-radius: 0.75rem;
  border-left: 4px solid var(--info);
}

.education-block h3 {
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
  color: var(--info);
}

.education-block p {
  color: var(--text-muted);
  font-size: 0.95rem;
  line-height: 1.7;
}
```

- [ ] **Step 3: Add depreciation chart JS**

```javascript
let depreciationChart = null;

function updateDepreciationChart() {
  const { carPrice, downPayment, altPrice, apr, loanTerm } = state;
  const years = 10;
  const labels = Array.from({ length: years + 1 }, (_, i) => `Year ${i}`);

  const expDown = Math.min(downPayment, carPrice);
  const expPrincipal = Math.max(0, carPrice - expDown);
  const altDown = Math.min(downPayment, altPrice);
  const altPrincipal = Math.max(0, altPrice - altDown);

  const expDepreciation = calcDepreciation(carPrice, years);
  const altDepreciation = calcDepreciation(altPrice, years);
  const expLoanBal = calcLoanBalance(expPrincipal, apr, loanTerm, years);
  const altLoanBal = calcLoanBalance(altPrincipal, apr, loanTerm, years);

  // Update education block dynamic values
  // Use loan midpoint year (capped at 5) for the "underwater" narrative
  const midYear = Math.min(Math.ceil(loanTerm / 12 / 2), 5);
  const depValuesMid = calcDepreciation(carPrice, midYear);
  const loanBalMid = calcLoanBalance(expPrincipal, apr, loanTerm, midYear);
  const expMonthly = calcMonthlyPayment(expPrincipal, apr, loanTerm);
  const expInterest = (expMonthly * loanTerm) - expPrincipal;

  document.querySelector('.dep-car-price').textContent = fmt.format(carPrice);
  document.querySelector('.dep-car-midyr-val').textContent = fmt.format(depValuesMid[midYear]);
  document.querySelector('.dep-mid-years').textContent = midYear;
  document.querySelector('.dep-loan-midyr').textContent = fmt.format(loanBalMid[midYear]);
  document.querySelector('.dep-financed').textContent = fmt.format(expPrincipal);
  document.querySelector('.dep-apr').textContent = apr + '%';
  document.querySelector('.dep-years').textContent = Math.round(loanTerm / 12);
  document.querySelector('.dep-interest').textContent = fmt.format(expInterest);

  const ctx = document.getElementById('depreciation-chart').getContext('2d');

  const datasets = [
    {
      label: 'Expensive Car Value',
      data: expDepreciation,
      borderColor: '#ef4444',
      backgroundColor: 'transparent',
      borderWidth: 2.5,
      tension: 0.3,
      pointRadius: 3
    },
    {
      label: 'Expensive Car Loan Balance',
      data: expLoanBal,
      borderColor: '#f97316',
      backgroundColor: 'transparent',
      borderWidth: 2,
      borderDash: [6, 3],
      tension: 0.1,
      pointRadius: 2
    },
    {
      label: 'Alternative Car Value',
      data: altDepreciation,
      borderColor: '#10b981',
      backgroundColor: 'transparent',
      borderWidth: 2.5,
      tension: 0.3,
      pointRadius: 3
    },
    {
      label: 'Alternative Loan Balance',
      data: altLoanBal,
      borderColor: '#14b8a6',
      backgroundColor: 'transparent',
      borderWidth: 2,
      borderDash: [6, 3],
      tension: 0.1,
      pointRadius: 2
    }
  ];

  // Build underwater fill dataset: fill between expensive car value and loan where loan > value
  const underwaterFill = expDepreciation.map((val, i) => {
    return expLoanBal[i] > val ? expLoanBal[i] : val;
  });

  datasets.splice(1, 0, {
    label: 'Underwater Zone',
    data: underwaterFill,
    borderColor: 'transparent',
    backgroundColor: 'rgba(239,68,68,0.15)',
    fill: { target: 0, above: 'rgba(239,68,68,0.15)', below: 'transparent' },
    pointRadius: 0,
    borderWidth: 0
  });

  if (depreciationChart) {
    depreciationChart.data.labels = labels;
    depreciationChart.data.datasets = datasets;
    depreciationChart.update('active');
  } else {
    depreciationChart = new Chart(ctx, {
      type: 'line',
      data: { labels, datasets },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { labels: { color: '#94a3b8', font: { family: 'Inter' } } },
          tooltip: {
            callbacks: {
              label: ctx => ctx.dataset.label === 'Underwater Zone' ? null : `${ctx.dataset.label}: ${fmt.format(ctx.parsed.y)}`
            }
          }
        },
        scales: {
          x: { ticks: { color: '#94a3b8' }, grid: { color: 'rgba(148,163,184,0.1)' } },
          y: {
            ticks: { color: '#94a3b8', callback: v => fmt.format(v) },
            grid: { color: 'rgba(148,163,184,0.1)' }
          }
        }
      }
    });
  }
}
```

Add to `updateAll()`:

```javascript
function updateAll() {
  updateComparison();
  updateDepreciationChart();
}
```

- [ ] **Step 4: Verify depreciation chart**

Run: Open browser.
Expected: Line chart showing 4 lines (2 car values, 2 loan balances) over 10 years. Red shading where expensive car loan exceeds value. Education blocks show dynamic values matching inputs.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add depreciation chart with underwater zone and education blocks"
```

---

### Task 6: Investment Growth Chart (Section 5)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add investment section HTML**

Replace empty `#investment` section:

```html
<section id="investment">
  <h2>What Your Money Could Do Instead</h2>
  <div class="card chart-container">
    <canvas id="investment-chart"></canvas>
  </div>
  <div class="education-block">
    <h3>What is Compound Interest?</h3>
    <p>When your money earns a return, that return earns a return too. And then that earns a return. It snowballs. Put away <span class="inv-monthly">$300</span>/month starting at <span class="inv-start-age">25</span>, and by <span class="inv-retire-age">65</span> you could have over <span class="inv-portfolio">$600,000</span> — but you only put in about <span class="inv-contributed">$144,000</span> of your own money. The rest? That's compound interest doing the heavy lifting.</p>
  </div>
  <div class="education-block">
    <h3>Why Time is Your Superpower</h3>
    <p>At <span class="inv-start-age2">25</span>, you have <span class="inv-years">40</span> years until retirement. That's <span class="inv-years2">40</span> years of compounding. Starting at 25 instead of 30 could mean hundreds of thousands more by retirement — not because you invested more, but because you started earlier. Time is the one thing you can't get back, and right now you have more of it than you ever will again.</p>
  </div>
</section>
```

- [ ] **Step 2: Add investment chart JS**

```javascript
let investmentChart = null;

function updateInvestmentChart() {
  const { carPrice, downPayment, altPrice, apr, loanTerm, age, retireAge, annualReturn } = state;

  const expDown = Math.min(downPayment, carPrice);
  const altDown = Math.min(downPayment, altPrice);
  const expMonthly = calcMonthlyPayment(Math.max(0, carPrice - expDown), apr, loanTerm);
  const altMonthly = calcMonthlyPayment(Math.max(0, altPrice - altDown), apr, loanTerm);
  const monthlyDiff = Math.max(0, expMonthly - altMonthly);

  const totalYears = retireAge - age;
  const totalMonths = totalYears * 12;
  const investData = calcInvestmentGrowth(monthlyDiff, annualReturn, totalMonths);

  const labels = Array.from({ length: investData.balances.length }, (_, i) => age + i);

  // Update education text
  const finalBalance = investData.balances[investData.balances.length - 1];
  const finalContributed = investData.contributions[investData.contributions.length - 1];

  document.querySelector('.inv-monthly').textContent = fmtCents.format(monthlyDiff);
  document.querySelectorAll('.inv-start-age, .inv-start-age2').forEach(el => el.textContent = age);
  document.querySelectorAll('.inv-retire-age').forEach(el => el.textContent = retireAge);
  document.querySelector('.inv-portfolio').textContent = fmt.format(finalBalance);
  document.querySelector('.inv-contributed').textContent = fmt.format(finalContributed);
  document.querySelectorAll('.inv-years, .inv-years2').forEach(el => el.textContent = totalYears);

  const ctx = document.getElementById('investment-chart').getContext('2d');

  // Annotation points for ages 35, 45, and retirement — rendered as highlighted points with labels
  const milestoneAges = [35, 45, retireAge];
  const pointRadii = investData.balances.map((_, i) => {
    const currentAge = age + i;
    return milestoneAges.includes(currentAge) && currentAge > age && currentAge <= retireAge ? 6 : 0;
  });
  const pointColors = investData.balances.map((_, i) => {
    const currentAge = age + i;
    return milestoneAges.includes(currentAge) ? '#10b981' : 'transparent';
  });

  const datasets = [
    {
      label: 'Total Contributions',
      data: investData.contributions,
      borderColor: '#3b82f6',
      backgroundColor: 'transparent',
      borderWidth: 2,
      tension: 0,
      pointRadius: 0
    },
    {
      label: 'Portfolio Value',
      data: investData.balances,
      borderColor: '#10b981',
      backgroundColor: 'rgba(16,185,129,0.1)',
      fill: { target: 0, above: 'rgba(16,185,129,0.15)' },
      borderWidth: 2.5,
      tension: 0.3,
      pointRadius: pointRadii,
      pointBackgroundColor: pointColors,
      pointBorderColor: pointColors
    }
  ];

  if (investmentChart) {
    investmentChart.data.labels = labels;
    investmentChart.data.datasets = datasets;
    investmentChart.update('active');
  } else {
    investmentChart = new Chart(ctx, {
      type: 'line',
      data: { labels, datasets },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { labels: { color: '#94a3b8', font: { family: 'Inter' } } },
          tooltip: {
            callbacks: {
              title: items => `Age ${items[0].label}`,
              label: ctx => `${ctx.dataset.label}: ${fmt.format(ctx.parsed.y)}`
            }
          }
        },
        scales: {
          x: {
            title: { display: true, text: 'Age', color: '#94a3b8' },
            ticks: { color: '#94a3b8' },
            grid: { color: 'rgba(148,163,184,0.1)' }
          },
          y: {
            ticks: { color: '#94a3b8', callback: v => fmt.format(v) },
            grid: { color: 'rgba(148,163,184,0.1)' }
          }
        }
      }
    });
  }
}
```

Add to `updateAll()`:

```javascript
function updateAll() {
  updateComparison();
  updateDepreciationChart();
  updateInvestmentChart();
}
```

- [ ] **Step 3: Handle edge case — hide chart when alt >= expensive**

Inside `updateInvestmentChart()`, at the top, add:

```javascript
const investSection = document.getElementById('investment');
if (altPrice > carPrice) {
  investSection.style.display = 'none';
  return;
} else {
  investSection.style.display = '';
}
```

- [ ] **Step 4: Verify investment chart**

Run: Open browser.
Expected: Line chart with contributions (blue) and portfolio value (green) lines. Green area shaded between them. Education blocks show dynamic values. Chart hides when alt price >= car price.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add investment growth chart with compound interest education"
```

---

## Chunk 3: Big Picture, Hero, Summary, Polish

### Task 7: Big Picture Chart (Section 6)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add big picture section HTML**

Replace empty `#big-picture` section:

```html
<section id="big-picture">
  <h2>The Big Picture</h2>
  <p class="section-subtitle">What if you repeat this choice for your entire working life?</p>
  <div class="card chart-container chart-container-sm">
    <canvas id="big-picture-chart"></canvas>
  </div>
  <div class="card big-picture-callout" id="bp-callout">
    <p class="bp-label">The difference over your lifetime</p>
    <p class="bp-number" id="bp-diff"></p>
    <p class="bp-detail" id="bp-detail"></p>
  </div>
</section>
```

- [ ] **Step 2: Add big picture CSS**

```css
.chart-container-sm {
  height: 300px;
}

.section-subtitle {
  color: var(--text-muted);
  margin-bottom: 2rem;
  font-size: 1rem;
}

.big-picture-callout {
  text-align: center;
  margin-top: 1.5rem;
}

.bp-label {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

.bp-number {
  font-size: 3rem;
  font-weight: 700;
  color: var(--positive);
  line-height: 1.2;
}

.bp-detail {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-top: 0.5rem;
}
```

- [ ] **Step 3: Add big picture chart JS**

```javascript
let bigPictureChart = null;

function updateBigPicture() {
  const { carPrice, downPayment, altPrice, apr, loanTerm, age, retireAge, annualReturn } = state;

  const bpSection = document.getElementById('big-picture');
  if (altPrice > carPrice) {
    bpSection.style.display = 'none';
    return;
  } else {
    bpSection.style.display = '';
  }

  const expDown = Math.min(downPayment, carPrice);
  const altDown = Math.min(downPayment, altPrice);
  const lifetime = calcLifetime(carPrice, expDown, altPrice, altDown, apr, loanTerm, age, retireAge, annualReturn);

  const ctx = document.getElementById('big-picture-chart').getContext('2d');

  const data = {
    labels: ['Total Spent on Cars', 'Depreciation Loss', 'Portfolio at Retirement'],
    datasets: [
      {
        label: 'Expensive Car Path',
        data: [lifetime.expLifetimeSpent, lifetime.totalDepreciationLoss, 0],
        backgroundColor: 'rgba(239,68,68,0.7)',
        borderRadius: 6
      },
      {
        label: 'Smart Path',
        data: [lifetime.altLifetimeSpent, 0, lifetime.portfolioValue],
        backgroundColor: 'rgba(16,185,129,0.7)',
        borderRadius: 6
      }
    ]
  };

  document.getElementById('bp-diff').textContent = fmt.format(lifetime.portfolioValue + (lifetime.expLifetimeSpent - lifetime.altLifetimeSpent));
  document.getElementById('bp-detail').textContent = `${lifetime.numCars} cars over ${retireAge - age} years · Portfolio: ${fmt.format(lifetime.portfolioValue)} · You contributed: ${fmt.format(lifetime.totalContributed)}`;

  if (bigPictureChart) {
    bigPictureChart.data = data;
    bigPictureChart.update('active');
  } else {
    bigPictureChart = new Chart(ctx, {
      type: 'bar',
      data,
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: { labels: { color: '#94a3b8', font: { family: 'Inter' } } },
          tooltip: {
            callbacks: {
              label: ctx => ctx.raw === 0 ? null : `${ctx.dataset.label}: ${fmt.format(ctx.raw)}`
            }
          }
        },
        scales: {
          x: {
            ticks: { color: '#94a3b8' },
            grid: { display: false }
          },
          y: {
            ticks: { color: '#94a3b8', callback: v => fmt.format(v) },
            grid: { color: 'rgba(148,163,184,0.1)' }
          }
        }
      }
    });
  }
}
```

Add to `updateAll()`:

```javascript
function updateAll() {
  updateComparison();
  updateDepreciationChart();
  updateInvestmentChart();
  updateBigPicture();
}
```

- [ ] **Step 4: Verify big picture**

Run: Open browser.
Expected: Stacked bar chart showing two paths. Large green callout number below. Hides when alt >= car price.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add big picture lifetime comparison chart"
```

---

### Task 8: Hero Section (Section 1)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add hero HTML**

Replace empty `#hero` section:

```html
<section id="hero">
  <div class="hero-content">
    <h1>Your truck is costing you<br>a million dollars.</h1>
    <p class="hero-subtitle">See what happens when you do the math.</p>
    <p class="hero-counter" id="hero-counter">$0</p>
    <div class="scroll-cta">
      <span>See for yourself</span>
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add hero CSS**

```css
#hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 2rem 0;
}

.hero-content h1 {
  font-size: clamp(2rem, 6vw, 3.5rem);
  font-weight: 700;
  line-height: 1.15;
  margin-bottom: 1rem;
}

.hero-subtitle {
  color: var(--text-muted);
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.hero-counter {
  font-size: clamp(2.5rem, 8vw, 4.5rem);
  font-weight: 700;
  color: var(--positive);
  margin-bottom: 3rem;
}

.scroll-cta {
  color: var(--text-muted);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(8px); }
}
```

- [ ] **Step 3: Add hero counter animation JS**

```javascript
function animateCounter(element, target, duration) {
  const start = parseFloat(element.dataset.current || '0');
  element.dataset.current = target;
  const startTime = performance.now();

  function tick(now) {
    const elapsed = now - startTime;
    const progress = Math.min(elapsed / duration, 1);
    // Ease out cubic
    const eased = 1 - Math.pow(1 - progress, 3);
    const current = start + (target - start) * eased;
    element.textContent = fmt.format(Math.round(current));
    if (progress < 1) requestAnimationFrame(tick);
  }

  requestAnimationFrame(tick);
}

let heroInitialAnimDone = false;

function updateHero() {
  const { carPrice, downPayment, altPrice, apr, loanTerm, age, retireAge, annualReturn } = state;
  const expDown = Math.min(downPayment, carPrice);
  const altDown = Math.min(downPayment, altPrice);
  const lifetime = calcLifetime(carPrice, expDown, altPrice, altDown, apr, loanTerm, age, retireAge, annualReturn);
  // Long animation on first load, short on subsequent updates
  const duration = heroInitialAnimDone ? 300 : 1500;
  heroInitialAnimDone = true;
  animateCounter(document.getElementById('hero-counter'), lifetime.portfolioValue, duration);
}
```

Add `updateHero()` to the top of `updateAll()`:

```javascript
function updateAll() {
  updateHero();
  updateComparison();
  updateDepreciationChart();
  updateInvestmentChart();
  updateBigPicture();
}
```

- [ ] **Step 4: Verify hero**

Run: Open browser.
Expected: Full-viewport hero. Counter animates up to the portfolio value on page load. Scroll indicator bounces.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add hero section with animated counter"
```

---

### Task 9: Summary Card (Section 7)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add summary HTML**

Replace empty `#summary` section:

```html
<section id="summary">
  <h2>Your Result</h2>
  <div class="card summary-card" id="summary-card">
    <p class="summary-line" id="sum-choice"></p>
    <p class="summary-line" id="sum-invest"></p>
    <p class="summary-big-label">By age <span id="sum-retire-age">65</span>, you'd have:</p>
    <p class="summary-big-number" id="sum-portfolio"></p>
    <div class="summary-details">
      <div>
        <span class="summary-detail-label">You contributed</span>
        <span class="summary-detail-value" id="sum-contributed"></span>
      </div>
      <div>
        <span class="summary-detail-label">Compound interest earned</span>
        <span class="summary-detail-value summary-positive" id="sum-interest-earned"></span>
      </div>
      <div>
        <span class="summary-detail-label">Total spent on expensive cars (lifetime)</span>
        <span class="summary-detail-value summary-negative" id="sum-exp-lifetime"></span>
      </div>
      <div>
        <span class="summary-detail-label">Total spent on smart cars (lifetime)</span>
        <span class="summary-detail-value" id="sum-alt-lifetime"></span>
      </div>
    </div>
    <p class="summary-watermark">realcarcost.com</p>
  </div>
</section>
```

- [ ] **Step 2: Add summary CSS**

```css
.summary-card {
  text-align: center;
  max-width: 500px;
  margin: 0 auto;
  border: 1px solid rgba(16,185,129,0.3);
  box-shadow: 0 0 40px rgba(16,185,129,0.08);
  animation: glow 3s ease-in-out infinite alternate;
}

@keyframes glow {
  from { box-shadow: 0 0 30px rgba(16,185,129,0.06); }
  to { box-shadow: 0 0 50px rgba(16,185,129,0.12); }
}

.summary-line {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin-bottom: 0.25rem;
}

.summary-big-label {
  margin-top: 1.5rem;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.summary-big-number {
  font-size: 3rem;
  font-weight: 700;
  color: var(--positive);
  margin-bottom: 1.5rem;
}

.summary-details {
  text-align: left;
}

.summary-details > div {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 0;
  border-bottom: 1px solid rgba(148,163,184,0.15);
  font-size: 0.85rem;
}

.summary-detail-label {
  color: var(--text-muted);
}

.summary-detail-value {
  font-weight: 600;
}

.summary-positive { color: var(--positive); }
.summary-negative { color: var(--negative); }

.summary-watermark {
  margin-top: 1.5rem;
  color: var(--text-muted);
  font-size: 0.7rem;
  opacity: 0.5;
}
```

- [ ] **Step 3: Add summary update JS**

```javascript
function updateSummary() {
  const { carPrice, downPayment, altPrice, apr, loanTerm, age, retireAge, annualReturn } = state;

  if (altPrice > carPrice) {
    document.getElementById('summary').style.display = 'none';
    return;
  } else {
    document.getElementById('summary').style.display = '';
  }

  const expDown = Math.min(downPayment, carPrice);
  const altDown = Math.min(downPayment, altPrice);
  const expNames = getVehicleNames(carPrice);
  const altNames = getVehicleNames(altPrice);
  const lifetime = calcLifetime(carPrice, expDown, altPrice, altDown, apr, loanTerm, age, retireAge, annualReturn);

  document.getElementById('sum-choice').textContent = `If you drive a ${altNames.car} instead of a ${expNames.truck}...`;
  document.getElementById('sum-invest').textContent = `And invest the ${fmtCents.format(lifetime.monthlyDiff)}/month difference...`;
  document.getElementById('sum-retire-age').textContent = retireAge;
  document.getElementById('sum-portfolio').textContent = fmt.format(lifetime.portfolioValue);
  document.getElementById('sum-contributed').textContent = fmt.format(lifetime.totalContributed);
  document.getElementById('sum-interest-earned').textContent = fmt.format(lifetime.portfolioValue - lifetime.totalContributed);
  document.getElementById('sum-exp-lifetime').textContent = fmt.format(lifetime.expLifetimeSpent);
  document.getElementById('sum-alt-lifetime').textContent = fmt.format(lifetime.altLifetimeSpent);
}
```

Add to `updateAll()`:

```javascript
function updateAll() {
  updateHero();
  updateComparison();
  updateDepreciationChart();
  updateInvestmentChart();
  updateBigPicture();
  updateSummary();
}
```

- [ ] **Step 4: Verify summary card**

Run: Open browser, scroll to bottom.
Expected: Styled dark card with green border glow. All numbers populated. Fits phone screenshot width. Watermark visible.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add summary card with lifetime results"
```

---

### Task 10: Tooltips System

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add tooltip CSS**

```css
.tooltip-term {
  text-decoration: underline;
  text-decoration-style: dotted;
  text-underline-offset: 3px;
  cursor: help;
  position: relative;
  color: var(--text);
}

.tooltip-popup {
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%);
  background: #334155;
  color: var(--text);
  padding: 0.5rem 0.75rem;
  border-radius: 0.5rem;
  font-size: 0.8rem;
  font-style: normal;
  white-space: normal;
  width: max-content;
  max-width: 260px;
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.15s;
  z-index: 100;
  line-height: 1.4;
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

.tooltip-term:hover .tooltip-popup,
.tooltip-term.active .tooltip-popup {
  opacity: 1;
}
```

- [ ] **Step 2: Add tooltip data and initialization JS**

```javascript
const tooltipDefinitions = {
  'APR': 'The annual percentage rate — the yearly cost of borrowing money, including fees.',
  'Principal': 'The original amount you borrowed, before interest.',
  'Interest': 'The fee the bank charges you for borrowing their money.',
  'Depreciation': 'How much value your car loses over time.',
  'Compound Interest': 'When your investment earnings generate their own earnings. Money making money.',
  'S&P 500': 'An index tracking 500 of the largest US companies. A common benchmark for stock market performance.',
  'Index Fund': 'A type of investment that automatically tracks a market index like the S&P 500. Low fees, broad diversification.',
  'Nominal Return': 'The return before accounting for inflation. The actual percentage your investment grew.',
  'Inflation': 'The gradual increase in prices over time. $100 today buys less than $100 did 10 years ago.'
};

function initTooltips() {
  document.querySelectorAll('.tooltip-term').forEach(el => {
    const term = el.dataset.term;
    if (tooltipDefinitions[term]) {
      const popup = document.createElement('span');
      popup.className = 'tooltip-popup';
      popup.textContent = tooltipDefinitions[term];
      el.appendChild(popup);

      // Mobile: tap to toggle
      el.addEventListener('click', (e) => {
        e.preventDefault();
        document.querySelectorAll('.tooltip-term.active').forEach(other => {
          if (other !== el) other.classList.remove('active');
        });
        el.classList.toggle('active');
      });
    }
  });

  // Dismiss tooltips when tapping elsewhere
  document.addEventListener('click', (e) => {
    if (!e.target.closest('.tooltip-term')) {
      document.querySelectorAll('.tooltip-term.active').forEach(el => el.classList.remove('active'));
    }
  });
}
```

Call `initTooltips()` at end of `init()`.

- [ ] **Step 3: Add tooltip markup to all sections**

Apply the following exact replacements throughout `index.html`. Each term must be wrapped exactly once per section where it appears:

**Input panel** — S&P 500 label (in `#inputs`):
```html
<!-- Change the label text from: -->
<label>S&amp;P 500 avg annual return</label>
<!-- To: -->
<label><span class="tooltip-term" data-term="S&P 500">S&amp;P 500</span> avg annual return</label>
```

**Depreciation education** — wrap "Depreciation" heading, "depreciation" in text, "interest", and "APR":
```html
<h3>What is <span class="tooltip-term" data-term="Depreciation">Depreciation</span>?</h3>
```
In the loan education block:
```html
<p>You're not just paying for the truck — you're paying the bank for the privilege of borrowing their money. On a <span class="dep-financed">$30,000</span> loan at <span class="tooltip-term" data-term="APR"><span class="dep-apr">6.5%</span> APR</span> for <span class="dep-years">6</span> years, you'll pay over <span class="dep-interest">$X,000</span> in <span class="tooltip-term" data-term="Interest">interest</span> alone. That money doesn't buy you anything. It just disappears.</p>
```

**Investment education** — wrap "compound interest" and "S&P 500":
```html
<p>When your money earns a return, that return earns a return too. And then that earns a return. It snowballs. Put away <span class="inv-monthly">$300</span>/month starting at <span class="inv-start-age">25</span>, and by <span class="inv-retire-age">65</span> you could have over <span class="inv-portfolio">$600,000</span> — but you only put in about <span class="inv-contributed">$144,000</span> of your own money. The rest? That's <span class="tooltip-term" data-term="Compound Interest">compound interest</span> doing the heavy lifting.</p>
```

In the "Why Time is Your Superpower" block, no tooltip terms needed (no matching terms).

**Footer disclaimer** — wrap S&P 500, nominal, and inflation:
```html
<p>This tool is for educational purposes only and does not constitute financial advice. Past market performance does not guarantee future results. The <span class="tooltip-term" data-term="S&P 500">S&amp;P 500</span> historical average return of ~10% is <span class="tooltip-term" data-term="Nominal Return">nominal</span> (not adjusted for <span class="tooltip-term" data-term="Inflation">inflation</span>). Actual investment returns will vary. Consider investing in an <span class="tooltip-term" data-term="Index Fund">index fund</span> that tracks the market.</p>
```

**Coverage of all 9 tooltip terms:**
| Term | Location |
|------|----------|
| APR | Depreciation education (loan block) |
| Principal | Not used in final text (would be forced; skip) |
| Interest | Depreciation education (loan block) |
| Depreciation | Depreciation education (heading) |
| Compound Interest | Investment education |
| S&P 500 | Input panel label + footer |
| Index Fund | Footer |
| Nominal Return | Footer |
| Inflation | Footer |

Note: "Principal" is not naturally used in any education text. Rather than forcing it, it is available in the tooltip definitions JS for future use if text changes.

- [ ] **Step 4: Verify tooltips**

Run: Open browser.
Expected: Dotted underline on financial terms. Hover shows popover on desktop. Tap shows/hides on mobile. Tapping elsewhere dismisses.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add interactive tooltip system for financial terms"
```

---

### Task 11: Scroll Animations + Polish

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add scroll animation CSS**

```css
.fade-in {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}
```

- [ ] **Step 2: Add Intersection Observer JS**

```javascript
function initScrollAnimations() {
  const sections = document.querySelectorAll('#inputs, #comparison, #depreciation, #investment, #big-picture, #summary');
  sections.forEach(s => s.classList.add('fade-in'));

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1 });

  sections.forEach(s => observer.observe(s));
}
```

Call `initScrollAnimations()` at end of `init()`.

- [ ] **Step 3: Verify scroll animations**

Run: Open browser, scroll through page.
Expected: Each section fades in and slides up as it enters the viewport. Hero is always visible (no fade-in class).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add scroll-triggered fade-in animations"
```

---

### Task 12: Responsive Design + Final Polish

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add responsive refinements**

```css
@media (max-width: 767px) {
  body { font-size: 16px; }
  .card { padding: 1.25rem; }
  .hero-content h1 { font-size: 1.75rem; }
  .summary-big-number { font-size: 2.25rem; }
  .bp-number { font-size: 2.25rem; }
  .chart-container { height: 280px; }
  .chart-container-sm { height: 240px; }
  section { padding: 3rem 0; }
  .slider-row { flex-wrap: wrap; }
  .slider-row input[type="range"] { width: 100%; flex: none; }
  .summary-details > div { flex-wrap: wrap; gap: 0.25rem; }
}
```

- [ ] **Step 2: Add number input spinner hiding (cleaner look)**

```css
input[type="number"]::-webkit-outer-spin-button,
input[type="number"]::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

input[type="number"] {
  -moz-appearance: textfield;
}
```

- [ ] **Step 3: Verify responsive design**

Run: Open browser, resize to mobile width (~375px) and desktop width (~1200px).
Expected: Single column layout on mobile. Two-column inputs and comparison cards on desktop. Charts resize. Summary card fits phone screenshot. All text readable. No horizontal overflow.

- [ ] **Step 4: Final verification — full walkthrough**

Open browser and verify end-to-end:
1. Hero: full viewport, counter animates on load
2. Inputs: all sliders work, vehicle labels update, reset works
3. Comparison: cards show correct numbers, difference callout visible
4. Depreciation: chart renders with 4 lines + underwater zone, education text is dynamic
5. Investment: chart renders with 2 lines + green fill, education text is dynamic
6. Big Picture: bar chart with two paths, callout shows big number
7. Summary: all numbers correct, glow effect visible
8. Tooltips: hover/tap works on dotted-underline terms
9. Scroll: sections fade in on scroll
10. Edge case: set alt price > car price — warning shows, investment/big-picture/summary hidden

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: responsive design polish and final refinements"
```

---

## Execution Notes

- **Total tasks:** 12
- **Single file:** All work is in `index.html`
- **No test framework:** Verification is browser-based (visual + console)
- **Chart.js CDN:** Requires internet connection to load
- **Order matters:** Tasks 1-3 must be sequential (foundation → calculations → inputs). Tasks 4-6 depend on 1-3 but could theoretically be parallelized. Tasks 7-9 depend on calculations. Tasks 10-12 can run after all sections exist.
- **Parallelizable groups (for subagent-driven development):**
  - Group A (sequential): Tasks 1, 2, 3
  - Group B (after Group A, parallelizable): Tasks 4, 5, 6
  - Group C (after Group A, parallelizable): Tasks 7, 8, 9
  - Group D (after all above): Tasks 10, 11, 12
