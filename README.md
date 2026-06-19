# OptiVol AI — NIFTY 50 Options Pricing PWA

> Four-layer ML framework for NIFTY 50 options mispricing detection.  
> MBA SIP 2026 · Vishnuprasad T V (2528360) · Hedge Equities · CHRIST University

---

## 🚀 Deploy to GitHub Pages (5 steps)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up (free).

### Step 2 — Create a new repository
- Click **+** → **New repository**
- Name it: `optivol-ai`
- Set to **Public**
- Click **Create repository**

### Step 3 — Upload the files
- Click **Add file** → **Upload files**
- Drag and drop all four files:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `README.md`
- Click **Commit changes**

### Step 4 — Enable GitHub Pages
- Go to **Settings** → **Pages** (left sidebar)
- Under **Source**, select **Deploy from a branch**
- Branch: `main` | Folder: `/ (root)`
- Click **Save**

### Step 5 — Access your live site
Wait ~60 seconds, then visit:
```
https://YOUR-GITHUB-USERNAME.github.io/optivol-ai
```

---

## 🔐 Login Credentials

| Username | Password   |
|----------|------------|
| optivol  | Hedge@2026 |
| viz      | Hedge@2026 |

To change credentials, open `index.html` and find:
```javascript
const CREDS = { optivol:'Hedge@2026', viz:'Hedge@2026' };
```
Update as needed. Note: this is client-side only — suitable for demos.

---

## 📱 Install as a Mobile App (PWA)

**On iPhone/iPad:**
1. Open the site in Safari
2. Tap the Share button (box with arrow)
3. Tap "Add to Home Screen"
4. Tap "Add"

**On Android:**
1. Open in Chrome
2. Tap the three-dot menu
3. Tap "Add to Home screen"

---

## ⚡ Features

| Feature | Details |
|---------|---------|
| **Login** | Session-protected with animated particle background |
| **Loading Animation** | Neural network canvas animation with 4-stage progress |
| **BSM Pricing** | Constant vol + ML forecast (19.9% default) |
| **Monte Carlo** | 1K–10K paths, Cornish-Fisher skew/kurtosis adjustment |
| **Heston Model** | Lewis (2001) stable characteristic function, calibrated params |
| **Greeks** | Δ, Γ, ν, Θ, ρ via analytical BSM |
| **Strategy Signal** | VRP-based long/short vol recommendation |
| **Charts** | Model price comparison + error reduction (Chart.js) |
| **Offline** | Service worker caches the app after first visit |

---

## 🔬 Model Defaults

```
Spot:           ₹23,123 (NIFTY close Jun 2026)
Strike:         ₹23,000
Maturity:       29 days
Risk-free rate: 6.5%
ML Volatility:  19.9% annualised
Heston κ:       3.207
Heston θ:       0.0661
Heston ξ:       0.590
Heston ρ:      −0.508
Skewness:      −0.26
Kurtosis:       16.74
```

---

## 📊 Results Summary

| Layer | Result |
|-------|--------|
| MLP vs GARCH | **80.8%** MAE improvement |
| BSM with ML vol | **84.2%** pricing error reduction |
| Fat-tail gap | **87.55 pts** (13% premium) |
| Heston closure | **97.3%** of fat-tail gap |
| NSE live validation | **~25%** avg improvement (74 strikes) |

---

## 🛠 Tech Stack

- **Pure HTML/CSS/JS** — no build tools, no npm, no dependencies to install
- **Chart.js 4.4** (via CDN) — bar charts
- **Canvas API** — neural network loading animation + login particles
- **PWA** — manifest + service worker for offline/installable

---

*Built for Hedge Equities SIP 2026 · CHRIST (Deemed to be University) Bangalore*
