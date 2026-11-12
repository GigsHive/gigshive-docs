# 17. Job Post Form — Full Field Specification - Catalyst Platform

## 1. Overview

This document specifies the **Create Job Post / Request for Quote (RFQ)** form used by clients. Catalyst supports both **Digital Jobs** (Fixed Price / Milestones) and **Non-Technical & Physical Trades** (Plumbing, Furniture, Fashion, Electrical, Events) using an **Itemized Quotation Workflow**.

---

## 2. Field Specifications

### Section 1: Basic Info

| Field | Type | Required | Min | Max | Validation Rules | UI Notes |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **Job Title** | Text Input | ✅ | 10 chars | 100 chars | No HTML. No contact info (phone/email blocked). | e.g. "Custom Dining Table & 6 Chairs" or "Complete Piping & Plumbing for 3-Bedroom Duplex" |
| **Category** | Dropdown | ✅ | — | — | Must match `categories.id` | Populated from DB. Triggers trade-specific fields if category type is `PHYSICAL_TRADE`. |
| **Subcategory** | Dropdown | ✅ | — | — | Must match `subcategories.id` filtered by category | Appears after category selected |
| **Required Skills / Tools** | Tag Input | ✅ | 1 tag | 10 tags | Each tag ≤ 30 chars. Validated against `skills` table or free-text. | e.g., "Piping", "Bespoke Tailoring", "Solid Teak Wood", "Laravel" |
| **Experience Level** | Radio Button | ✅ | — | — | ENUM: `ENTRY`, `INTERMEDIATE`, `EXPERT` | Default: INTERMEDIATE |

---

### Section 2: Job Description & Location (For Trades & Physical Services)

| Field | Type | Required | Min | Max | Validation | UI Notes |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **Description** | Rich Text / Textarea | ✅ | 100 chars | 5,000 chars | Strip HTML tags. No external contact info. | Markdown-supported. Detail measurements, fabric types, or pipe specs. |
| **Deliverables Expected** | Textarea | ✅ | 50 chars | 1,000 chars | Plain text only. | e.g. "Finished 6-seater mahogany dining set delivered to Lekki Phase 1." |
| **Service Location (State)** | Dropdown | ✅ (If Physical Trade) | — | — | Must be valid Nigerian State | Default: "Lagos". Shown if category is `PHYSICAL_TRADE`. |
| **L.G.A. / District** | Text Input / Dropdown | ✅ (If Physical Trade) | 3 chars | 50 chars | Plain text | e.g., "Ikeja", "Eti-Osa", "Abuja Municipal" |
| **Site Inspection Required?** | Radio / Toggle | ❌ | NO | ENUM: `YES`, `NO` | Indicates whether artisan needs to visit site/take physical measurements before final quote. |
| **Requirement Attachments** | File Upload | ❌ | — | 5 files max | PDF, PNG, JPG, DOCX. Max per file: 10MB. | Upload reference photos, floor plans, or garment sketches. |

---

### Section 3: Job Type, Budget & Quotation Setup

| Field | Type | Required | Default | Validation | UI Notes |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Job Type** | Radio Button | ✅ | FIXED_PRICE | ENUM: `FIXED_PRICE`, `MILESTONE_BASED`, `REQUEST_FOR_QUOTE` | If `PHYSICAL_TRADE` category selected, `REQUEST_FOR_QUOTE` is pre-selected. |
| **Budget / Estimated Range (NGN)** | Number Input | ✅ (If Fixed/RFQ) | — | Min: ₦5,000. Max: ₦50,000,000. Numeric only. | Format with commas. Prefix: ₦. Can be marked "Budget: Negotiable". |
| **Milestone Builder** | Repeater | ✅ (If Milestone) | — | Min 2 milestones. Max 10. Each milestone min ₦1,000. | Dynamic add/remove milestone rows with title + amount |
| **Itemized Quote Requirement** | Checkbox | ❌ | Checked | Boolean | Require artisan/creator to breakdown Materials Cost vs Labor Cost in proposal. |

---

### Section 4: Timeline & Review Settings

| Field | Type | Required | Default | Validation | UI Notes |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Project Deadline** | Date Picker | ❌ | — | Must be at least 3 days from today | Optional. Shown as "Flexible" if blank. |
| **Review Window** | Radio Button | ✅ | 5 DAYS (FREE) | ENUM: `5_DAYS` (free), `14_DAYS` (₦3,000 fee) | 14-day option shows fee tag inline |
| **Max Revision Rounds** | Radio Button | ✅ | 2 (FREE) | ENUM: `2_ROUNDS` (free), `3_ROUNDS` (₦2,500), `5_ROUNDS` (₦5,000) | Fee shown inline for paid options |

---

### Section 5: Visibility & Add-on Summary

Before publishing, client sees a full summary:
- Job Title, Category, Location (if trade), Type (Fixed / Milestone / RFQ), Budget.
- Add-on fees breakdown (if any): Extended Review Window (₦3,000), Extra Revisions (₦2,500), Featured Listing (₦5,000).
- `Save as Draft` / `Publish Job` CTA buttons.

---

## 3. Itemized Quotation Proposal Spec (Artisan / Creator View)

When an artisan or freelancer responds to a `REQUEST_FOR_QUOTE` (RFQ) job post, their proposal includes an **Itemized Quotation Breakdown**:

```json
{
  "cover_letter": "I am a master carpenter based in Ikeja. I can construct the 6-seater dining table using high-grade kiln-dried Mahogany wood with a high-gloss polyurethane finish.",
  "estimated_days": 14,
  "quotation_breakdown": {
    "materials_cost_ngn": 185000.00,  // e.g. Timber, Polys, Nails, Accessories
    "labor_cost_ngn": 90000.00,       // Craftsmanship & Finishing
    "transport_logistics_ngn": 15000.00, // Delivery to Lekki
    "total_quote_ngn": 290000.00
  },
  "itemized_line_items": [
    { "description": "Kiln-dried Mahogany Timber (12 planks)", "amount_ngn": 120000.00 },
    { "description": "High-Gloss Lacquer & Wood Filler", "amount_ngn": 35000.00 },
    { "description": "Upholstery Fabric & High-Density Foam for 6 Chairs", "amount_ngn": 30000.00 },
    { "description": "Labor, Construction & Spraying", "amount_ngn": 90000.00 },
    { "description": "Delivery & On-Site Installation", "amount_ngn": 15000.00 }
  ]
}
```

---

## 4. Backend Validation Rules (Laravel FormRequest)

```php
// app/Http/Requests/StoreJobRequest.php
public function rules(): array
{
    return [
        'title'                => ['required', 'string', 'min:10', 'max:100', 'no_contact_info'],
        'category_id'          => ['required', 'exists:categories,id'],
        'subcategory_id'       => ['required', 'exists:subcategories,id'],
        'skills'               => ['required', 'array', 'min:1', 'max:10'],
        'skills.*'             => ['string', 'max:30'],
        'experience_level'     => ['required', 'in:ENTRY,INTERMEDIATE,EXPERT'],
        'description'          => ['required', 'string', 'min:100', 'max:5000'],
        'deliverables'         => ['required', 'string', 'min:50', 'max:1000'],
        'location_state'       => ['required_if:category_type,PHYSICAL_TRADE', 'nullable', 'string'],
        'location_lga'         => ['required_if:category_type,PHYSICAL_TRADE', 'nullable', 'string', 'max:50'],
        'site_inspection_req'  => ['boolean'],
        'attachments'          => ['nullable', 'array', 'max:5'],
        'attachments.*'        => ['file', 'max:10240', 'mimes:pdf,png,jpg,docx,xlsx'],
        'job_type'             => ['required', 'in:FIXED_PRICE,MILESTONE_BASED,REQUEST_FOR_QUOTE'],
        'budget_ngn'           => ['required_if:job_type,FIXED_PRICE', 'nullable', 'numeric', 'min:5000', 'max:50000000'],
        'milestones'           => ['required_if:job_type,MILESTONE_BASED', 'array', 'min:2', 'max:10'],
        'review_window'        => ['required', 'in:5_DAYS,14_DAYS'],
        'revision_rounds'      => ['required', 'in:2_ROUNDS,3_ROUNDS,5_ROUNDS'],
        'featured'             => ['boolean'],
    ];
}
```
