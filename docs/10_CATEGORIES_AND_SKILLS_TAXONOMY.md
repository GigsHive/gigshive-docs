# 10. Creator Categories & Skills Taxonomy - Catalyst Platform

## 1. Overview

Catalyst supports both **Digital Creators** (developers, designers, writers) and **Skilled Artisans & Non-Technical Service Providers** (fashion designers, carpenters/furniture makers, plumbers, electricians, event planners). 

For physical and trade services, Catalyst supports a **Request for Quote (RFQ) / Itemized Quotation Workflow**, allowing clients to describe their project (with location & specifications) and service providers to submit formal itemized quotes (materials + labor + estimated duration).

---

## 2. Launch Category Structure (12 Core Categories)

### Category 1: Design & Branding
**Description**: Logo design, brand identity, UI/UX, print, and visual communication.
**Subcategories**: Logo & Brand Identity, UI/UX & Product Design, Social Media Graphics, Print & Packaging, Illustration, Motion Design.
**Skills Tags**: Figma, Adobe Illustrator, Photoshop, After Effects, Canva Pro, Brand Guidelines, Typography.

---

### Category 2: Tech & Development
**Description**: Web, mobile, software, and API development services.
**Subcategories**: Web Development, Mobile App Development, E-Commerce & Shopify, WordPress & CMS, API Integration, Database & DevOps.
**Skills Tags**: Laravel, React, Vue.js, Node.js, Flutter, Python, MySQL, AWS, cPanel, Shopify, WordPress.

---

### Category 3: Writing & Content
**Description**: Copywriting, content creation, ghostwriting, SEO content.
**Subcategories**: Copywriting & Ad Copy, Blog Posts & SEO Articles, Technical Writing, Ghostwriting, Proofreading & Editing, Script Writing.
**Skills Tags**: SEO Copywriting, Content Strategy, WordPress Blogging, Technical Writing, Creative Writing.

---

### Category 4: Video & Animation
**Description**: Video production, editing, motion graphics, explainer videos.
**Subcategories**: Video Editing, Motion Graphics, Corporate Video, YouTube & Social Video, Animated Explainers, 3D Rendering.
**Skills Tags**: Premiere Pro, Final Cut Pro, After Effects, DaVinci Resolve, Cinema 4D.

---

### Category 5: Digital Marketing
**Description**: Social media management, ads, email marketing, influencer strategy.
**Subcategories**: Social Media Management, Meta & Google Ads, Email Automation, SEO & SEM, Influencer Strategy, Community Management.
**Skills Tags**: Meta Ads, Google Ads, Mailchimp, HubSpot, SEO Tools, TikTok Strategy.

---

### Category 6: Music & Audio
**Description**: Music production, voiceover, podcast editing, jingles.
**Subcategories**: Music Production & Mixing, Voiceover & Narration, Podcast Production, Jingles & Ads, Sound Design, Transcription.
**Skills Tags**: Afrobeats Production, FL Studio, Logic Pro, Pro Tools, Voiceover.

---

### Category 7: Photography & Videography
**Description**: Product photography, event coverage, photo retouching.
**Subcategories**: Product Photography, Event & Portrait Photography, Real Estate Photography, Retouching, Stock Images, Fashion Editorial.
**Skills Tags**: Lightroom, Photoshop, Product Styling, Portrait Photography, Drone Photography.

---

### Category 8: Fashion & Apparel Design (NON-TECHNICAL / TRADES)
**Description**: Custom tailoring, fashion design, dressmaking, bespoke traditional attire (Aso-Ebi, Agbada, Suits).
**Subcategories**:
- Bespoke Traditional Wear (Agbada, Senator, Aso-Ebi)
- Female Custom Tailoring & Evening Gowns
- Corporate & Suit Tailoring
- Fashion Illustration & Pattern Making
- Ready-to-Wear Production & Alterations

**Skills Tags**: Bespoke Tailoring, Pattern Drafting, Sewing, Fashion Illustration, Aso-Ebi Design, Pattern Cutting.

---

### Category 9: Furniture & Woodwork (NON-TECHNICAL / TRADES)
**Description**: Custom furniture making, carpentry, interior wood fittings, upholstery, kitchen cabinets.
**Subcategories**:
- Custom Living & Bedroom Furniture
- Office Desks & Workstation Fitting
- Kitchen Cabinetry & Wardrobes
- Upholstery & Sofa Re-covering
- Carpentry Repairs & Installation

**Skills Tags**: Custom Furniture, Woodwork, Joinery, Upholstery, Kitchen Cabinets, Wardrobe Fitting, Sanding & Spraying.

---

### Category 10: Plumbing & Building Repairs (NON-TECHNICAL / TRADES)
**Description**: Residential & commercial plumbing, pipe fitting, water heater installation, leak detection.
**Subcategories**:
- Pipe Fitting & Leak Repair
- Bathroom & Sanitary Fitting Installation
- Water Tank & Pump Installation
- Drainage & Borehole Systems
- Emergency Plumbing Repairs

**Skills Tags**: Pipe Fitting, Sanitary Installation, Water Pump Repair, Leak Detection, Drainage, Plumbing Maintenance.

---

### Category 11: Electrical & Solar Services (NON-TECHNICAL / TRADES)
**Description**: Electrical wiring, solar inverter installation, generator maintenance, appliance repair.
**Subcategories**:
- Residential & Commercial Wiring
- Solar & Inverter System Installation
- Electrical Conduit & Panel Fitting
- Generator & Inverter Maintenance
- Appliance Repair

**Skills Tags**: Electrical Wiring, Solar Installation, Inverter Setup, Fault Finding, Circuit Breaker, Generator Repair.

---

### Category 12: Business, Legal & Events
**Description**: Business strategy, event planning, catering, virtual assistance, legal docs.
**Subcategories**: Event Planning & Decor, Catering Services, Business Plan Writing, Legal Drafting, Financial Analysis, Virtual Assistance.
**Skills Tags**: Event Planning, Catering, Business Strategy, Legal Drafting, Market Research, Virtual Assistance.

---

## 3. Database Seed Structure (MySQL)

```sql
CREATE TABLE `categories` (
  `id` INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `name` VARCHAR(100) NOT NULL,
  `slug` VARCHAR(100) NOT NULL UNIQUE,
  `category_type` ENUM('DIGITAL', 'PHYSICAL_TRADE') DEFAULT 'DIGITAL', -- Differentiates Quotation vs Standard bid workflow
  `icon_svg_name` VARCHAR(100) NOT NULL,
  `is_active` BOOLEAN DEFAULT TRUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `categories` (`name`, `slug`, `category_type`, `icon_svg_name`) VALUES
('Design & Branding', 'design-branding', 'DIGITAL', 'icon-design'),
('Tech & Development', 'tech-development', 'DIGITAL', 'icon-code'),
('Writing & Content', 'writing-content', 'DIGITAL', 'icon-write'),
('Video & Animation', 'video-animation', 'DIGITAL', 'icon-video'),
('Digital Marketing', 'digital-marketing', 'DIGITAL', 'icon-marketing'),
('Music & Audio', 'music-audio', 'DIGITAL', 'icon-audio'),
('Photography & Videography', 'photography', 'DIGITAL', 'icon-camera'),
('Fashion & Apparel Design', 'fashion-apparel', 'PHYSICAL_TRADE', 'icon-scissors'),
('Furniture & Woodwork', 'furniture-woodwork', 'PHYSICAL_TRADE', 'icon-hammer'),
('Plumbing & Building Repairs', 'plumbing-repairs', 'PHYSICAL_TRADE', 'icon-wrench'),
('Electrical & Solar Services', 'electrical-solar', 'PHYSICAL_TRADE', 'icon-zap'),
('Business, Legal & Events', 'business-events', 'DIGITAL', 'icon-briefcase');
```
