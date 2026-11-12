# 15. Creator Profile Structure & Portfolio Design - Catalyst Platform

## 1. Overview

A creator's public profile is their **storefront on Catalyst**. It must answer three questions instantly for any visiting client:
1. *Who are you and what do you do?*
2. *Can you do this work? (portfolio evidence)*
3. *Are you trusted and reliable? (verification, ratings)*

---

## 2. Public Creator Profile Structure

### Section 1: Profile Header (Above the Fold)
- **Profile Photo** — circular avatar (min 300x300px recommended).
- **Full Name**
- **Professional Title** — single-line pitch (e.g. "Full-Stack Laravel Developer | Vue 3 Expert").
- **Verification Badges**:
  - 🟢 `VERIFIED CREATOR` (BVN verified)
  - 👑 `PRO` or `AGENCY` badge (subscription tier)
  - ⭐ `TOP RATED` (Phase 2 — 4.8+ average rating, 5+ contracts)
- **Location**: Nigerian State + Country flag emoji 🇳🇬.
- **Member Since**: Joined date.
- **Online Status**: "Last seen 2 hours ago" or "Online now."
- **Profile Completion %**: Shown only to creator in private view.

### Section 2: About / Bio
- Up to 1,000 characters.
- Markdown formatting supported (bold, lists).
- Encouraged tone: Direct, professional, outcome-focused.

### Section 3: Skills & Expertise
- Primary Category badge (e.g. "Tech & Development").
- Up to 10 skills tags displayed as clickable pills.
- Proficiency level not required (keeps it clean).

### Section 4: Portfolio Samples
- **MVP**: Up to 3 portfolio items.
- **Phase 2**: Up to 20 portfolio items.
- Each portfolio item includes:
  - Thumbnail/cover image.
  - Title (e.g. "Brand Identity for TechStartup Lagos").
  - Short description (up to 200 characters).
  - Project URL or file download (if public).
  - Category tag.
- Grid layout (2 columns on desktop, 1 on mobile).

### Section 5: Statistics (Right Sidebar)
| Stat | Description |
| :--- | :--- |
| **Total Completed Jobs** | Number of contracts fully released. |
| **Lifetime Earnings** | NGN amount (optional — creator can hide this). |
| **Avg. Response Time** | How fast they typically reply in chat (calculated). |
| **Review Score** | ⭐ X.X / 5 (Phase 2, post-contract ratings). |
| **Connects Used** | Internal metric — not shown publicly. |

### Section 6: Client Reviews (Phase 2)
- Star rating + written review from verified clients only.
- Sorted by most recent.
- Creator can respond to reviews publicly.

### Section 7: Active Job Proposal Availability
- Toggle: `Open to Work` / `Not Available` (creator controls this).
- Shown to clients as availability badge on profile header.

---

## 3. Database: Profile Completion Score Logic

The profile completion percentage is computed dynamically:

| Completed Field | Points |
| :--- | :---: |
| Profile photo uploaded | 10 pts |
| Professional title set | 10 pts |
| Bio written (> 100 chars) | 15 pts |
| Skills added (> 3) | 15 pts |
| BVN/NIN Verified | 20 pts |
| At least 1 portfolio item | 15 pts |
| Subscription active | 15 pts |
| **Total** | **100 pts** |

```php
// app/Services/ProfileCompletionService.php
public function calculate(User $user): int
{
    $score = 0;
    $profile = $user->profile;

    if ($profile->avatar_path) $score += 10;
    if ($profile->title) $score += 10;
    if (strlen($profile->bio ?? '') >= 100) $score += 15;
    if (count($profile->skills_json ?? []) >= 3) $score += 15;
    if ($user->kyc_status === 'VERIFIED') $score += 20;
    if ($profile->portfolioItems()->count() >= 1) $score += 15;
    if ($user->activeSubscription) $score += 15;

    return $score;
}
```
