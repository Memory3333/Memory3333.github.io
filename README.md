
````markdown
<div align="center">

# 🌱 SokoCarbon

### Micro-carbon credit aggregation for informal clean cooking traders

*Turning every bag of clean fuel sold into climate income, with nothing more than a basic phone.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform: Sub-Saharan Africa](https://img.shields.io/badge/Platform-Sub--Saharan%20Africa-orange.svg)]()
[![Category: ClimaTech](https://img.shields.io/badge/Category-ClimaTech-blue.svg)]()
[![Access: USSD](https://img.shields.io/badge/Access-USSD%20%7C%202G-lightgrey.svg)]()
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933.svg?logo=node.js&logoColor=white)]()
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-336791.svg?logo=postgresql&logoColor=white)]()
[![Status: In Development](https://img.shields.io/badge/Status-In%20Development-yellow.svg)]()

[The Problem](#the-problem) · [The Solution](#the-solution) · [How It Works](#how-it-works) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [How It Works](#how-it-works)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Emissions Engine](#emissions-engine)
- [USSD Flow](#ussd-flow)
- [Impact Targets](#impact-targets)
- [Getting Started](#getting-started)
- [Demo](#demo)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## The Problem

Over **90% of urban households** in Eastern and Southern Africa cook on charcoal or firewood, generating an estimated **1.0–1.5 billion tonnes of CO₂-equivalent annually**.

International voluntary carbon markets pay **$5–50 per avoided tonne**, yet the women who dominate the informal cooking fuel trade are almost entirely excluded:

| Barrier | Reality for informal traders |
|---|---|
| 📦 **Volume** | Credits require 100-tonne minimum bundles |
| 💰 **Cost** | Verification costs $50,000–$200,000 |
| 🏦 **Access** | Systems require formal banking infrastructure |

The people driving the clean cooking transition are locked out of the climate finance system built to reward them.

---

## The Solution

SokoCarbon is a **mobile aggregation platform** that enables informal women cooking fuel traders in Sub-Saharan Africa to:

1. **Collectively generate** micro-carbon credits
2. **Automatically verify** avoided emissions using the Gold Standard TPDDTEC methodology
3. **Monetise** credits through a corporate and NGO buyer marketplace
4. **Receive payment** via Airtel Money and TNM Mpamba

Everything runs on **USSD and mobile money infrastructure traders already use**. No smartphone required.

---

## How It Works

```mermaid
flowchart TD
    A[Trader enrols via USSD *384#] --> B[Weekly fuel sales logged]
    B --> C[Emissions engine calculates avoided CO₂]
    C --> D[Credits pool until bundle threshold is met]
    D --> E[Buyer dashboard lists available credits]
    E --> F[Corporate or NGO purchases bundle]
    F --> G[Revenue disbursed via mobile money]
    G --> H[Trader receives PDF certificate]
```

---

## Key Features

- 📱 **Feature-phone first:** full USSD workflow for 2G handsets, zero data required
- 🤝 **Collective aggregation:** thousands of tiny contributions pooled into marketable bundles
- 🧮 **Automated MRV:** measurement, reporting and verification built on Gold Standard methodology
- 💸 **Direct mobile money payouts:** Airtel Money and TNM Mpamba, no bank account needed
- 🏪 **Buyer marketplace:** a transparent dashboard for corporate and NGO purchasers
- 🧾 **Audit trail:** every credit traceable from the weekly sales log to the final sale
- 📄 **Trader certificates:** a PDF record of each trader's contribution

---

## Architecture

```
sokocarbon/
├── backend/                    # Node.js / Express API
│   ├── emissions-engine/       # TPDDTEC Gold Standard methodology
│   ├── aggregation/            # Credit pooling & bundle formation
│   ├── disbursement/           # Mobile money integration (Airtel, TNM)
│   └── marketplace/            # Buyer dashboard API
│
├── frontend/                   # React Native (trader app)
│   ├── enrolment/              # Trader onboarding flow
│   ├── fuel-log/               # Weekly sales logging
│   └── earnings/               # Credit balance & history
│
├── ussd/                       # USSD gateway integration
│   ├── flows/                  # Menu tree definitions
│   └── handlers/               # Session state management
│
└── docs/                       # Methodology & audit documentation
    ├── tpddtec-implementation.md
    └── audit-trail-spec.md
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API | Node.js, Express |
| Database | PostgreSQL |
| Trader app | React Native |
| USSD gateway | Africa's Talking |
| Payments | Airtel Money, TNM Mpamba |
| Methodology | Gold Standard TPDDTEC |

---

## Emissions Engine

The core calculation implements the **Gold Standard TPDDTEC** methodology (*Technologies and Practices to Displace Decentralized Thermal Energy Consumption*):

```javascript
// Simplified emissions calculation
function calculateAvoidedEmissions(trader) {
  const { fuelType, quantitySold, region, period } = trader.weeklyLog;

  // Baseline emissions from displaced charcoal/firewood
  const baselineEmissions = EMISSION_FACTORS[region][fuelType] * quantitySold;

  // Project emissions from clean fuel
  const projectEmissions = CLEAN_FUEL_FACTORS[fuelType] * quantitySold;

  // Leakage adjustment
  const leakage = calculateLeakage(trader.tradeVolume, region);

  // Net avoided CO₂-equivalent (kg)
  return (baselineEmissions - projectEmissions) * (1 - leakage);
}
```

> **Note:** This snippet is simplified for illustration. See [`docs/tpddtec-implementation.md`](docs/tpddtec-implementation.md) for the full methodology and [`docs/audit-trail-spec.md`](docs/audit-trail-spec.md) for the audit specification.

---

## USSD Flow

```
*384# → SokoCarbon
  [1] Log this week's sales
  [2] Check my credits
  [3] Withdraw earnings
  [4] Help
```

Designed for **2G feature phones**: zero data, zero smartphone, zero bank account required.

---

## Impact Targets

| Metric | Target (Year 3) |
|--------|----------------|
| Active traders | 50,000 |
| Countries | 6 (Malawi, Kenya, Zambia, Tanzania, Uganda, Sudan) |
| CO₂ avoided annually | 500,000 tonnes |
| Trader income supplement | $15–40 / month |
| Deforestation reduced | ~120,000 hectares / year |

---

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Africa's Talking USSD API credentials
- Airtel Money / TNM Mpamba API credentials

### Installation

```bash
git clone https://github.com/sokocarbon/sokocarbon-platform
cd sokocarbon-platform
npm install
cp .env.example .env
# Configure your API credentials in .env
npm run dev
```

### Environment Variables

```env
DATABASE_URL=postgresql://...
AFRICASTALKING_API_KEY=...
AFRICASTALKING_USERNAME=...
AIRTEL_MONEY_CLIENT_ID=...
TNM_MPAMBA_API_KEY=...
GOLD_STANDARD_REGISTRY_KEY=...
```

> 🔒 Never commit your `.env` file. Keep all API keys and secrets out of version control.

---

## Demo

▶️ **[Watch the 90-second demo](https://youtu.be/YOUR_VIDEO_ID)**

Full flow: trader USSD enrolment → fuel log → emissions calculation → bundle formation → buyer purchase → mobile money disbursement → PDF certificate.

---

## Roadmap

- [x] Emissions engine prototype
- [x] USSD menu flow design
- [ ] Mobile money disbursement integration (Airtel Money, TNM Mpamba)
- [ ] Buyer marketplace dashboard
- [ ] Pilot with informal traders in Malawi
- [ ] Third-party verification and registry listing
- [ ] Expansion to Kenya, Zambia, Tanzania, Uganda and Sudan

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

## Contact

**Team SokoCarbon**
📧 your-email@example.com · 🌐 [your-website-or-profile](https://github.com/your-username)

<div align="center">

*Breaking the wall of carbon finance exclusion.*

</div>
````
