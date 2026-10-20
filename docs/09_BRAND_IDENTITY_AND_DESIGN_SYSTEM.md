# 09. Brand Identity & Design System - Catalyst Platform

## 1. Minimalist Monogram Brand Concept: The 'C' Pulse

The **Catalyst** brand mark is an ultra-clean, geometric monogram built around the letter **"C"** (standing for **Catalyst & Creators**).

### Aesthetic Principles:
1. **Simplicity & Precision**: No cluttered shapes inside the mark. A single, sweeping geometric 'C' curve with a terminal **Catalyst Pulse** accent node.
2. **Strict Color Discipline**: No chaotic gradient mixing. The entire design system relies on **2 Core Palette Colors**:
   - **Primary Brand**: `Royal Indigo` (`#4F46E5` for Light Mode / `#6366F1` for Dark Mode).
   - **Accent Trust**: `Emerald Green` (`#10B981` for Light Mode / `#34D399` for Dark Mode).

---

## 2. Vector SVG Brand & Feature Asset Suite (`public/branding/`)

### A. Core Monogram Logos & Marks
* ☀️ **[Catalyst Mark (Light Mode)](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/catalyst-mark-light.svg)** (`public/branding/catalyst-mark-light.svg`)
* 🌙 **[Catalyst Mark (Dark Mode)](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/catalyst-mark-dark.svg)** (`public/branding/catalyst-mark-dark.svg`)
* ☀️ **[Catalyst Full Logo (Light Mode)](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/catalyst-logo-light.svg)** (`public/branding/catalyst-logo-light.svg`)
* 🌙 **[Catalyst Full Logo (Dark Mode)](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/catalyst-logo-dark.svg)** (`public/branding/catalyst-logo-dark.svg`)

### B. Complete Feature UI Icon Inventory (`public/branding/icons/`)
1. 🛡️ **[escrow-shield.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/escrow-shield.svg)** - Escrow Vault & Deposit Security.
2. ✅ **[verified-badge.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/verified-badge.svg)** - BVN/NIN Verification Checkmark.
3. 👑 **[subscription-crown.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/subscription-crown.svg)** - Pro & Agency Monthly Subscriptions.
4. ⚡ **[proposal-connects.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/proposal-connects.svg)** - Proposal Connects / Zap.
5. ⏱️ **[review-timer.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/review-timer.svg)** - 5-Day Review Countdown Clock.
6. 💳 **[wallet-ngn.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/wallet-ngn.svg)** - NGN Wallet & Instant Bank Payouts.
7. 💬 **[chat-message.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/chat-message.svg)** - Built-in In-App Chat.
8. 📄 **[job-brief.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/job-brief.svg)** - Job Post Brief & Requirement Document.
9. 🚩 **[milestone-flag.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/milestone-flag.svg)** - Contract Milestones.
10. ⚖️ **[dispute-scale.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/dispute-scale.svg)** - Dispute Arbitration Scale.
11. ⭐ **[star-rating.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/star-rating.svg)** - Star Rating & Reviews.
12. 🔍 **[search-filter.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/search-filter.svg)** - Job Search Filter.
13. 📤 **[file-upload.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/file-upload.svg)** - Work Deliverable Uploads.
14. 📊 **[analytics-chart.svg](file:///c:/Users/USER-PC/Documents/catalyst/public/branding/icons/analytics-chart.svg)** - Earnings & Performance Analytics.

---

## 3. Strict Unified Color System (Light vs Dark)

```css
/* Light Mode Color Rules */
:root[data-theme="light"] {
  --color-bg-app: #FFFFFF;
  --color-bg-card: #F8FAFC;
  --color-text-main: #0F172A;     /* Dark Slate */
  --color-text-muted: #475569;
  --color-brand-primary: #4F46E5; /* Royal Indigo */
  --color-brand-accent: #10B981;  /* Emerald Trust */
}

/* Dark Mode Color Rules */
:root[data-theme="dark"] {
  --color-bg-app: #0F172A;
  --color-bg-card: #1E293B;
  --color-text-main: #F8FAFC;     /* Pure Soft White */
  --color-text-muted: #94A3B8;
  --color-brand-primary: #6366F1; /* Electric Indigo */
  --color-brand-accent: #34D399;  /* Mint Emerald */
}
```
