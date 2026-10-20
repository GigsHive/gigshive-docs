# 19. Search & Discovery Algorithm Design - Catalyst Platform

## 1. Overview

Search and discovery powers two key experiences on Catalyst:
1. **Creators browsing jobs** — ranked, filtered job feed.
2. **Clients browsing creators** — ranked creator directory.

Both use a **scored ranking model** combining relevance signals, activity signals, and trust signals.

---

## 2. Job Search & Discovery (Creator Browsing Jobs)

### A. Search Query Mechanism
- Full-text search on `jobs.title` + `jobs.description` using MySQL `FULLTEXT` index.
- Skill tag matching: jobs whose `skills_json` array overlaps with creator's profile `skills_json`.

### B. Job Feed Filter Options (UI Filters)

| Filter | Type | Options |
| :--- | :--- | :--- |
| **Category** | Multiselect | All 8 categories |
| **Budget Range** | Range Slider | ₦5,000 – ₦10M+ |
| **Experience Level** | Checkbox | Entry / Intermediate / Expert |
| **Job Type** | Toggle | Fixed Price / Milestone |
| **Client Verification** | Toggle | Verified Clients Only |
| **Posted Date** | Dropdown | Last 24hrs / 3 days / 7 days / All |
| **Featured Jobs** | Toggle | Show featured only |

### C. Job Feed Sorting Options
| Sort Option | Logic |
| :--- | :--- |
| **Best Match** (Default) | Relevance score: skill overlap + budget + experience match |
| **Newest** | `jobs.created_at DESC` |
| **Highest Budget** | `jobs.budget_ngn DESC` |
| **Fewest Proposals** | `proposal_count ASC` (best chance of winning) |

### D. Job Ranking Score Algorithm
```
Job Score = 
  (Skill Match Score * 0.40)        -- % overlap of job skills vs creator profile skills
+ (Budget Fit Score * 0.20)         -- Budget within ±30% of creator's average bid amount
+ (Client Trust Score * 0.20)       -- Verified client = 1.0, Unverified = 0.5
+ (Freshness Score * 0.10)          -- <24hrs=1.0, <3days=0.7, <7days=0.4, older=0.1
+ (Featured Boost * 0.10)           -- Featured job = 1.0, Standard = 0.0
```

---

## 3. Creator Search & Discovery (Client Browsing Creators)

### A. Creator Directory Filter Options

| Filter | Type | Options |
| :--- | :--- | :--- |
| **Category** | Dropdown | All 8 categories |
| **Skills** | Tag Search | Free-text skill tag autocomplete |
| **Subscription Tier** | Checkbox | Pro / Agency (Premium Creators) |
| **Availability** | Toggle | Open to Work only |
| **Location** | Dropdown | All Nigerian States |
| **Verified Only** | Toggle | BVN verified creators |

### B. Creator Directory Sorting
| Sort Option | Logic |
| :--- | :--- |
| **Recommended** (Default) | Creator relevance score |
| **Newest Members** | `users.created_at DESC` |
| **Most Active** | Sorted by last proposal submitted or contract completed |
| **Top Rated** | Phase 2 — `avg_review_score DESC` |

### C. Creator Ranking Score Algorithm
```
Creator Score = 
  (Subscription Tier * 0.30)        -- Agency=1.0, Pro=0.7, Starter=0.4
+ (Profile Completeness * 0.20)     -- Profile score % / 100
+ (Verification Status * 0.20)      -- Verified = 1.0, Unverified = 0.0
+ (Activity Score * 0.15)           -- Proposals in last 30 days / 10 (capped at 1.0)
+ (Portfolio Score * 0.15)          -- Portfolio items count / 3 (capped at 1.0)
```

---

## 4. MySQL FULLTEXT Index Setup

```sql
-- Add FULLTEXT index on jobs table
ALTER TABLE `jobs` ADD FULLTEXT INDEX `ft_jobs_search` (`title`, `description`);

-- Example full-text search query
SELECT 
  jobs.*, 
  MATCH(title, description) AGAINST(? IN BOOLEAN MODE) AS relevance_score
FROM jobs
WHERE 
  jobs.status = 'OPEN'
  AND MATCH(title, description) AGAINST(? IN BOOLEAN MODE)
ORDER BY relevance_score DESC, jobs.created_at DESC
LIMIT 20 OFFSET ?;
```

---

## 5. Laravel Eloquent Search Implementation

```php
// app/Http/Controllers/JobController.php (index method)
public function index(Request $request)
{
    $query = Job::where('status', 'OPEN')
        ->with(['client.profile', 'proposals']);

    // Full-text search
    if ($search = $request->get('q')) {
        $query->whereFullText(['title', 'description'], $search);
    }

    // Category filter
    if ($categoryId = $request->get('category')) {
        $query->where('category_id', $categoryId);
    }

    // Budget range filter
    if ($minBudget = $request->get('budget_min')) {
        $query->where('budget_ngn', '>=', $minBudget);
    }
    if ($maxBudget = $request->get('budget_max')) {
        $query->where('budget_ngn', '<=', $maxBudget);
    }

    // Experience level filter
    if ($level = $request->get('experience_level')) {
        $query->where('experience_level', $level);
    }

    // Verified clients only
    if ($request->boolean('verified_only')) {
        $query->whereHas('client', fn($q) => 
            $q->where('kyc_status', 'VERIFIED')
        );
    }

    // Sorting
    match ($request->get('sort', 'best_match')) {
        'newest'          => $query->orderByDesc('created_at'),
        'highest_budget'  => $query->orderByDesc('budget_ngn'),
        'fewest_proposals'=> $query->withCount('proposals')->orderBy('proposals_count'),
        default           => $query->orderByDesc('is_featured')->orderByDesc('created_at'),
    };

    return $query->paginate(20);
}
```
