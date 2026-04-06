# VBE Marketing Email & Funnel Brand Kit

**The Complete Setup Guide for Veiled Bead Extensions Launch Marketing**

**Prepared for:** Will Wyatt
**Version:** 1.0 — April 2026

---

## 1. Brand Identity Overview

Veiled Bead Extensions (VBE) is positioned as **"The Evolution of Hidden Bead Extensions"** — a proprietary hair extension method built on three pillars: **Comfort, Concealment, and Customization**. The brand targets licensed hair stylists (B2B) through a VBE Masterclass/Certification program sold via a structured Product Launch Formula (PLF) funnel.

The brand voice is premium, authoritative, and educational. VBE does not compete on price — it competes on method superiority and the business transformation it delivers to stylists. The founder, Will Wyatt, is the official hair extensions stylist for Miss Florida 2024 and 2025 (Miss USA on TV), which serves as a cornerstone credibility marker across all marketing materials.

### Brand Pillars

| Pillar | Definition | Marketing Application |
|--------|------------|----------------------|
| **Comfort** | Zero tension on the natural hair — no headaches, no damage | Lead with pain-point messaging: "If it hurts, you're doing it wrong." |
| **Concealment** | Zero visible beads — the install is completely invisible | Differentiation messaging: "The only truly invisible bead method" |
| **Customization** | Every install is tailored to the individual client's hair | Premium positioning: "Why my clients happily pay $1,200+" |

### Key Brand Phrases

These phrases should appear consistently across emails, landing pages, ads, and social content:

- "The Evolution of Hidden Bead Extensions"
- "Comfort · Concealment · Customization"
- "If it hurts, you're doing it wrong."
- "Zero visible beads. Zero tension. Zero compromise."
- "Official hair extensions stylist for Miss Florida USA 2024 & 2025"

---

## 2. Color System

The VBE brand uses a **dark luxury palette** — near-black backgrounds with gold accents. This applies to all marketing touchpoints: emails, landing pages, social media graphics, sales pages, and ads.

### Primary Palette

| Color Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| **VBE Black** | `#1A1A1A` | (26, 26, 26) | Primary background for emails, landing pages, and graphics |
| **Charcoal** | `#2C2C2C` | (44, 44, 44) | Secondary surfaces — email content blocks, input fields, card backgrounds |
| **VBE Gold** | `#C4A265` | (196, 162, 101) | Primary accent — labels, CTAs, buttons, accent lines, emphasis text |
| **Gold Light** | `#D4B87A` | (212, 184, 122) | Italic emphasis text, hover states, secondary gold accents |
| **White** | `#FFFFFF` | (255, 255, 255) | Headings, primary text on dark backgrounds |
| **Light Gray** | `#A8A8A8` | (168, 168, 168) | Body text, descriptions, secondary copy |
| **Medium Gray** | `#6B6B6B` | (107, 107, 107) | Handles, placeholders, subtle text, footer copy |

### Extended Palette (Phase Badges & Status Colors)

| Color Name | Hex Code | Usage |
|------------|----------|-------|
| **Emerald** | `#10B981` | Phase 1 badges and indicators |
| **Blue** | `#3B82F6` | Phase 2 badges and indicators |
| **Amber** | `#F59E0B` | Phase 3 badges and indicators |
| **Red** | `#EF4444` | Phase 4 badges, urgency elements, cart close countdowns |
| **Purple** | `#8B5CF6` | Phase 5 badges and indicators |

### Color Application Rules

The background is **always VBE Black (#1A1A1A)** — never white, beige, or light. Email templates, landing pages, and all marketing graphics follow the dark luxury aesthetic. Gold is used sparingly for maximum impact — it should draw the eye to CTAs, key phrases, and accent elements without overwhelming the composition. White is reserved for headings and primary text. Body copy uses Light Gray for comfortable reading against the dark background.

---

## 3. Typography System

The VBE brand uses two font families that create a deliberate contrast between editorial elegance (Cormorant Garamond) and modern clarity (Montserrat).

### Font Families

| Font | Role | Where to Source |
|------|------|-----------------|
| **Cormorant Garamond** | Display headings, italic emphasis, quotes, emotional copy | [Google Fonts](https://fonts.google.com/specimen/Cormorant+Garamond) |
| **Montserrat** | Labels, body text, CTAs, navigation, functional copy | [Google Fonts](https://fonts.google.com/specimen/Montserrat) |

### Typography Hierarchy

| Element | Font | Weight | Size (Email) | Size (Web) | Color | Style Notes |
|---------|------|--------|-------------|------------|-------|-------------|
| **Email Subject Line** | — | — | — | — | — | Plain text, no formatting (rendered by email client) |
| **Section Labels** | Montserrat | SemiBold (600) | 12-14px | 14-16px | VBE Gold `#C4A265` | ALL CAPS, letter-spacing: 3-4px |
| **Primary Headings** | Cormorant Garamond | SemiBold (600) | 28-36px | 42-60px | White `#FFFFFF` | Sentence case or Title Case |
| **Subheadings** | Cormorant Garamond | SemiBold (600) | 22-26px | 28-36px | White `#FFFFFF` | Used for section breaks within emails |
| **Italic Emphasis** | Cormorant Garamond | Medium Italic | 18-22px | 24-32px | Gold Light `#D4B87A` | For key quotes, taglines, emotional hooks |
| **Body Copy** | Montserrat | Regular (400) | 15-16px | 16-18px | Light Gray `#A8A8A8` | Line-height: 1.7-1.8 for readability |
| **CTAs / Buttons** | Montserrat | SemiBold (600) | 14-16px | 16-18px | VBE Black on Gold bg | ALL CAPS, letter-spacing: 2-3px |
| **Footer / Fine Print** | Montserrat | Regular (400) | 11-12px | 12-14px | Medium Gray `#6B6B6B` | Unsubscribe links, legal text |

### Typography Rules

Cormorant Garamond is the "voice" font — it carries the emotional weight. Use it for headlines, quotes, and any line that should feel personal, aspirational, or authoritative. Montserrat is the "utility" font — it carries the functional weight. Use it for labels, body text, buttons, and anything that needs to be immediately scannable. Never use Montserrat for emotional headlines. Never use Cormorant Garamond for button text or navigation.

### Email-Safe Fallback Stack

```
Headings: 'Cormorant Garamond', Georgia, 'Times New Roman', serif
Body: 'Montserrat', 'Helvetica Neue', Arial, sans-serif
```

For email clients that do not support web fonts, Georgia provides a reasonable serif fallback for Cormorant Garamond, and Helvetica Neue provides a clean sans-serif fallback for Montserrat. Import web fonts in the email `<head>` using Google Fonts for clients that support them (Apple Mail, iOS Mail, Android default, Outlook for Mac).

---

## 4. Email Design Specifications

### Email Template Structure

Every VBE email follows this structural pattern, rendered on a VBE Black background:

```
┌─────────────────────────────────────────────┐
│  [VBE Logo / Wordmark — centered, gold]     │  ← Header (optional, minimal)
│                                             │
│  ─── Gold accent line (100px, centered) ─── │
│                                             │
│  SECTION LABEL                              │  ← Montserrat SemiBold, Gold, ALL CAPS
│                                             │
│  Main Headline                              │  ← Cormorant Garamond SemiBold, White
│  Italic emphasis line                       │  ← Cormorant Garamond Italic, Gold Light
│                                             │
│  Body copy paragraph. The main message      │  ← Montserrat Regular, Light Gray
│  goes here. Keep paragraphs short — 2-3     │
│  sentences maximum.                         │
│                                             │
│  ┌─────────────────────────────────┐        │
│  │       CTA BUTTON TEXT           │        │  ← Gold bg, Black text, rounded corners
│  └─────────────────────────────────┘        │
│                                             │
│  P.S. line (optional — personal touch)      │  ← Montserrat Regular, Light Gray
│                                             │
│  ─── Gold accent line ───                   │
│                                             │
│  Footer: Unsubscribe | VBE | Address        │  ← Montserrat Regular, Medium Gray
└─────────────────────────────────────────────┘
```

### Email Design Rules

| Rule | Specification |
|------|---------------|
| **Max width** | 600px (standard email width) |
| **Background** | VBE Black `#1A1A1A` — full bleed behind the content block |
| **Content block background** | Charcoal `#2C2C2C` or transparent (depending on template) |
| **Padding** | 40px left/right, 30px top/bottom per section |
| **Line height** | 1.7 for body copy, 1.3 for headings |
| **Paragraph spacing** | 20px between paragraphs |
| **CTA button** | Background: VBE Gold `#C4A265`, Text: VBE Black `#1A1A1A`, Padding: 16px 40px, Border-radius: 4px |
| **CTA button hover** | Background: Gold Light `#D4B87A` |
| **Links** | VBE Gold `#C4A265`, underlined on hover only |
| **Images** | Max width 100%, always include alt text, use CDN-hosted URLs |
| **Dividers** | 1-2px gold line, 100px width, centered — used between sections |
| **Gold diamond separator** | 8px rotated square in VBE Gold — used as decorative break |

### Email Platform: Klaviyo

All emails are built and sent through **Klaviyo**. The system uses two types of email delivery:

| Type | Trigger | Examples |
|------|---------|---------|
| **Automated (Flows)** | Triggered by user action | Welcome sequence (lead magnet download), buyer onboarding, non-buyer follow-up |
| **Manual (Campaigns)** | Sent on a schedule by the team | Weekly nurture emails, PLC announcements, cart open/close sequence |

---

## 5. The Complete Email System — Every Email by Phase

The VBE launch contains approximately **25-30 emails** across all phases. Below is every email, organized by phase, with subject lines, timing, purpose, and copy direction.

### Phase 1: Welcome Sequence (Automated Flow — Triggered by Lead Magnet Download)

This 4-email sequence runs on autopilot through Klaviyo. It is triggered when a stylist downloads the Premium Pricing Calculator.

| # | Subject Line | Sends | Purpose | Copy Direction |
|---|-------------|-------|---------|----------------|
| 1 | "Here is your Premium Pricing Calculator" | Immediately | Deliver the free calculator | Thank them. Tell them to go to page 3 and run their numbers. Plant the seed: "You're leaving money on the table." Include download button (Gold CTA). |
| 2 | "The $500 mistake you're making at the chair" | Day 1 | Teach that raising prices without changing positioning fails | Open with a provocative stat. Explain that price increases without method changes lead to client pushback. Introduce the concept of a "premium experience." No pitch. |
| 3 | "Why my clients happily pay $1,200+" | Day 3 | Introduce VBE method, add to VIP waitlist | First mention of VBE by name. Explain the two non-negotiables: zero visible beads, zero tension. CTA: "Join the VIP Waitlist" (Gold button). |
| 4 | "Your free guide: How to attract $1,500+ extension clients" | Day 5 | Deliver the Client Acquisition Guide | Second free resource. Covers premium client profiling, consultation frameworks, referral systems, and social media strategy. CTA: Download button. |

**Design note for Welcome Sequence:** These emails should feel generous and educational. No sales language. The tone is "I'm giving you tools to improve your business right now." Each email includes a P.S. line that teases the next email.

### Phase 2: Weekly Nurture Emails (Manual Campaigns — Weeks 3-6)

One email per week. Pure value. No selling. The goal is to stay top of mind and build trust.

| Week | Subject Line | Topic | Copy Direction |
|------|-------------|-------|----------------|
| 3 | "How to handle a client who says your prices are too high" | Pricing objections | Teach a 3-step framework for handling price resistance. End with: "Premium methods justify premium prices." |
| 4 | "The consultation question that doubles your close rate" | Consultation strategy | Share one specific question that reframes the conversation from cost to value. |
| 5 | "Why I stopped offering discounts (and what I do instead)" | Business mindset | Personal story from Will about the day he stopped discounting. What replaced it. |
| 6 | "The 3 things every premium extension client wants to hear" | Client psychology | Teach what high-end clients actually care about (hint: it's not price). |

**Design note for Nurture Emails:** These are shorter — 200-300 words. Conversational tone, written from Will's perspective. No images needed beyond the header. Simple layout: headline, 3-4 short paragraphs, sign-off. No CTA button (just a soft mention of the VBE waitlist in the P.S.).

### Phase 3: Pre-Launch Content Emails (Manual Campaigns — Weeks 7-8)

#### Shot Across the Bow (Sent at Start of Phase 3)

| Subject Line | Purpose | Copy Direction |
|-------------|---------|----------------|
| "I need your help with something (quick favor)" | Build anticipation, collect market research, re-engage cold subscribers | "I'm close to finishing the VBE Masterclass. Before I release it, I need your help. Can you answer two quick questions?" Links to a short survey. Tone: humble, personal, collaborative. |

#### PLC Video Announcement Emails

| # | Subject Line | Purpose | Copy Direction |
|---|-------------|---------|----------------|
| PLC 1 Release | "[FREE training] The #1 opportunity in extensions right now" | Announce Video 1 — The Opportunity | "I just released a free training video that reveals..." List 3 key insights they'll learn. CTA: "Watch Video 1 Now" (Gold button). |
| PLC 1 Follow-Up | "Did you see this?" | Remind non-openers | Short. "Over [X] stylists have already watched this. Don't miss it." Same CTA. Send only to non-openers of PLC 1 Release. |
| PLC 2 Release | "Video 2 is live — the science behind the invisible method" | Announce Video 2 — The Transformation | "In this video, I break down the actual science..." Tease the 3 pillars. CTA: "Watch Video 2 Now." |
| PLC 3 Release | "Big announcement inside (please read)" | Announce Video 3 — The Ownership Experience | "This is the final video in the series. And at the end, I have a big announcement." CTA: "Watch Video 3 Now." Reveal that cart opens tomorrow. |

**Design note for PLC Emails:** These are the most visually rich emails. Include a thumbnail image of the video (linked to the video page). Use a Charcoal content block with the video thumbnail centered. Below the thumbnail: 3 bullet points of what they'll learn. Gold CTA button. Add a countdown element for PLC 3.

### Phase 4: Cart Open Sequence (Manual Campaigns — Weeks 9-10)

This is the most intensive email sequence — 10 emails over 5-7 days. Each email has a specific psychological job.

| Day | Email | Subject Line | Job | Copy Direction |
|-----|-------|-------------|-----|----------------|
| Day 1 AM | Cart Open | "It's HERE: VBE Masterclass is now open" | Announce the offer | Full offer breakdown. Link to sales page. Highlight fast-action bonus (expires in 48 hours). Gold CTA: "ENROLL NOW." |
| Day 1 PM | FAQ | "Your questions answered about VBE Masterclass" | Handle top 3 objections | Q&A format. Address: "Is this for beginners?", "How long do I have access?", "What if it doesn't work for me?" Include the 30-day guarantee. |
| Day 2 | Social Proof | "How [Name] achieved [Result]" | Share testimonial/case study | One stylist's story — before VBE vs. after. Include a quote block (Cormorant Garamond italic, gold border). CTA: "Join them." |
| Day 3 | Objection Crusher | "Is [objection] holding you back?" | Address the #1 reason people don't buy | Identify the biggest objection from survey data. Dismantle it with logic and empathy. End with: "The only risk is staying where you are." |
| Day 4 | Value Stack | "Don't forget what's included..." | List every module and bonus with dollar values | Full offer stack table. Show total perceived value ($6,279) vs. actual price ($1,497). Use the table format from the sales page. Gold CTA. |
| Day 5 | 48-Hour Warning | "48 hours left — VBE Masterclass closing soon" | Create urgency | Personal story from Will. "I remember the moment I decided to invest in myself..." Countdown timer graphic. Red urgency accent. |
| Day 6 AM | Cart Close Morning | "We close tonight at [TIME]" | Straightforward reminder | Short and direct. "This is your last day. The doors close at [TIME] tonight." List what they'll miss. Gold CTA. |
| Day 6 PM | Cart Close Afternoon | "A personal message for you" | Emotional, personal appeal | Written entirely from Will's heart. No bullet points, no tables. Just a letter. "I know what it's like to feel stuck..." |
| Day 6 Eve | Cart Close Evening | "Just a few hours left..." | Final push | Very short. "3 hours left. If you've been thinking about it, this is the moment." Single Gold CTA button. |
| Day 6 90min | Final Notice | "FINAL NOTICE" | Last chance — highest-converting email | Subject line in caps. Body is 3-4 lines max. "Doors close in 90 minutes. This is the last email you'll receive about this. [ENROLL NOW]" |

**Design note for Cart Open Sequence:** Days 1-4 are information-rich with structured layouts. Days 5-6 shift to urgency — shorter copy, bolder typography, countdown timers, and the Red accent color (`#EF4444`) appears alongside Gold for the first time. The Final Notice email is stripped to bare essentials: subject, 3 lines, one button.

### Phase 5: Post-Launch Emails (Automated Flows)

#### Buyer Onboarding Sequence

| # | Subject Line | Sends | Purpose | Copy Direction |
|---|-------------|-------|---------|----------------|
| 1 | "Welcome to VBE Masterclass — Start Here" | Immediately after purchase | Deliver login info and quick-start guide | Celebratory tone. "You made an incredible decision." Login credentials, "Start Here" button, link to private community. |
| 2 | "How's it going? (Quick check-in)" | Day 3 | Check progress on Module 1 | "Have you completed Module 1 yet? Here's a tip to get the most out of it..." Encourage engagement. |
| 3 | "You should be on Module 2 by now" | Day 7 | Keep momentum | Share a specific insight from Module 2 to create curiosity. "This is where it starts to click." |
| 4 | "Have you done your first install yet?" | Day 14 | Encourage real-world application | "Share your results in the community! We'd love to see your first VBE install." CTA: Link to community. |

#### Non-Buyer Follow-Up

| # | Subject Line | Sends | Purpose | Copy Direction |
|---|-------------|-------|---------|----------------|
| 1 | "Quick question (no pitch, I promise)" | 2 days after cart close | Collect feedback from non-buyers | "What held you back? I genuinely want to know." Link to a 1-question survey. Responses inform next launch improvements. |

---

## 6. The Complete Funnel Architecture

The VBE funnel moves stylists through a deliberate journey from stranger to certified student. Every touchpoint is designed to build trust before asking for the sale.

### Funnel Map

```
TRAFFIC SOURCES                    CAPTURE              NURTURE                 CONVERT
─────────────────                  ───────              ───────                 ───────

Instagram Organic ──┐
  @hairbywillwyatt   │
  @veiledbeadexts    │
                     ├──→ Landing Page ──→ Email Welcome ──→ Weekly Nurture ──→ PLC Videos ──→ Cart Open ──→ Sales Page ──→ Purchase
Meta Paid Ads ───────┤    (Lead Magnet)    Sequence (4)      Emails (4)         Series (3)     Emails (10)                  │
                     │                         │                                                                             │
Direct / Referral ───┘                         ▼                                                                             ▼
                                          Klaviyo List                                                              Buyer Onboarding
                                          (Target: 500+)                                                            Sequence (4)
```

### Funnel Pages Required

| Page | URL Path | Purpose | Key Elements |
|------|----------|---------|-------------|
| **Lead Magnet Landing Page** | `/pricing-calculator` | Capture email in exchange for free calculator | Headline, 3 bullet points of value, email input field, Gold CTA button, trust badges |
| **Thank You / Download Page** | `/thank-you` | Deliver the calculator, set expectations | Download button, "Check your inbox" message, social proof counter |
| **PLC Video Pages** (x3) | `/training/video-1`, `/video-2`, `/video-3` | Host each PLC video with engagement elements | Embedded video, comment section or engagement prompt, "Share with a stylist friend" CTA |
| **Sales Page** | `/masterclass` | Convert viewers to buyers | Full sales page structure (16 sections — see Section 12 of the manual) |
| **Checkout Page** | `/enroll` | Process payment | Clean, distraction-free, payment options (full $1,497 or 3x $549), guarantee badge |
| **Buyer Welcome Page** | `/welcome` | Post-purchase onboarding | Login info, quick-start guide, community link |

### Landing Page Design Specifications

The lead magnet landing page is the highest-traffic page in the funnel. It must convert at 30%+ to hit email list targets.

| Element | Specification |
|---------|---------------|
| **Background** | VBE Black `#1A1A1A` |
| **Headline** | Cormorant Garamond SemiBold, 42-48px, White — "Are You Leaving Money on the Table?" |
| **Subheadline** | Montserrat Regular, 18px, Light Gray — "Download the free Premium Pricing Calculator and find out exactly what you should be charging." |
| **Bullet points** | 3 value bullets with gold diamond markers |
| **Email input** | Charcoal `#2C2C2C` background, Light Gray placeholder text, gold border on focus |
| **CTA Button** | VBE Gold background, VBE Black text, Montserrat SemiBold, ALL CAPS — "GET MY FREE CALCULATOR" |
| **Trust element** | "Join 500+ stylists who've already downloaded this" (update number as list grows) |
| **Below fold** | Brief "What's Inside" section with 3-4 preview points |

---

## 7. Sales Page Structure & Offer Stack

The sales page follows a proven 16-section structure designed to move the reader from curiosity to conviction to action.

### Sales Page Sections

| # | Section | Design Notes |
|---|---------|-------------|
| 1 | **Headline** | Cormorant Garamond, 48-60px, White — "Master the Industry's Only Truly Invisible Extension Method" |
| 2 | **Subheadline** | Montserrat, 18-20px, Light Gray — Who it's for and what they'll achieve |
| 3 | **Video Sales Letter** | Embedded 10-15 min video, Charcoal player background, Gold play button |
| 4 | **Problem Agitation** | What happens if they DON'T act — staying stuck at $150 installs |
| 5 | **Solution Reveal** | The VBE Masterclass as the answer — transition from problem to solution |
| 6 | **What's Included** | Module-by-module breakdown in Charcoal cards with gold numbering |
| 7 | **Bonuses** | Each bonus in its own card with perceived dollar value in Gold |
| 8 | **Testimonials Block 1** | Quote cards — Cormorant Garamond italic, gold left border |
| 9 | **Guarantee** | 30-Day "First Install" Money-Back Guarantee — gold shield icon |
| 10 | **Price Reveal** | After value is established — show total value vs. actual price |
| 11 | **Payment Options** | Pay-in-full ($1,497) or 3 payments of $549 — side-by-side cards |
| 12 | **CTA Button** | "ENROLL NOW" — large Gold button, full width |
| 13 | **Testimonials Block 2** | Additional social proof |
| 14 | **FAQ Section** | Accordion-style, Charcoal background, gold expand icons |
| 15 | **Countdown Timer** | Synced to cart close deadline — Red accent for final 24 hours |
| 16 | **Final CTA** | Strong closing call to action with urgency language |

### The Offer Stack

| Component | Perceived Value |
|-----------|----------------|
| Module 1: The VBE Foundation | $997 |
| Module 2: The Invisible Stitch Mastery | $997 |
| Module 3: The Seamless Blend | $997 |
| Module 4: The Six-Figure Business Blueprint | $1,497 |
| Bonus 1: Premium Pricing Calculator (Pro Version) | $297 |
| Bonus 2: Social Media Client Attraction System | $497 |
| Bonus 3: 3 Months Private Community Access | $997 |
| **Total Perceived Value** | **$6,279** |
| **Your Price** | **$1,497 (or 3x $549)** |

---

## 8. Paid Advertising Specifications

### Phase 2: Lead Generation Ads

| Element | Specification |
|---------|---------------|
| **Platform** | Meta (Facebook + Instagram) |
| **Objective** | Lead Generation (Conversions) |
| **Target Audience** | Hair Stylists, Cosmetologists, Salon Owners — United States |
| **Offer** | Free Premium Pricing Calculator |
| **Budget** | $500-$1,000/month |
| **Landing Page** | Lead magnet page on veiledbeadextensions.com |

#### Three Ad Variations (Run Simultaneously)

| Ad Name | Angle | Visual Style | Copy Direction |
|---------|-------|-------------|----------------|
| **"The Reality Check"** | Direct, punchy | Bold gold text on black background | "Are you charging $300 for a 3-hour install? You're making less than $50/hour." |
| **"The Burnout"** | Emotional, story-driven | Will talking to camera (vertical video) | Personal story about the day Will realized he was burnt out. Authentic, raw. |
| **"The Math"** | Logical, benefit-driven | Carousel showing the math | Average stylist $4,200/mo vs. Premium stylist $10,200/mo. Numbers in Gold. |

#### Ad Creative Design Rules

All static ad creatives follow the VBE brand system: VBE Black background, Cormorant Garamond headings in White, Montserrat body in Light Gray, VBE Gold accents. Video ads should open with a hook in the first 3 seconds and include captions (80% of viewers watch without sound).

### Phase 3-4: Retargeting Ads

Retargeting ads show only to people who have already visited the website, downloaded the calculator, or engaged with Instagram content. These ads are significantly cheaper than cold ads and serve as reminders during the PLC and cart open phases.

| Phase | Ad Type | Message |
|-------|---------|---------|
| Phase 3 | PLC Reminder | "Have you watched the free training yet? [X] stylists already have." |
| Phase 4 | Cart Open | "VBE Masterclass is open — but only until [DATE]." |
| Phase 4 | Cart Close | "Last chance — doors close tonight at [TIME]." |

---

## 9. Instagram Content Design System

### Content Pillars by Account

#### @hairbywillwyatt (The Megaphone)

| Pillar | % of Content | Visual Style |
|--------|-------------|-------------|
| Stylist pain points & relatable life | 25% | Text-on-black graphics, relatable memes |
| Quick tips & education | 15% | Carousel slides with numbered tips |
| Will's journey & personal story | 20% | Photo/video of Will, behind-the-scenes |
| Behind the scenes | 15% | Raw, unpolished content — studio, process |
| Transformations & results | 15% | Before/after splits, reveal reels |
| Waitlist & CTA | 10% | Clean CTA graphics with gold buttons |

#### @veiledbeadextensions (The Destination)

| Pillar | % of Content | Visual Style |
|--------|-------------|-------------|
| The VBE Method (deep dives) | 25% | Educational carousels, method breakdowns |
| Industry authority (bold statements) | 20% | Bold text-on-black statements |
| Social proof & testimonials | 20% | Quote cards, before/after |
| Education & tips | 15% | Numbered tip carousels |
| The Certification (what's inside) | 15% | Module previews, curriculum breakdowns |
| Urgency CTA | 5% | Countdown graphics, "doors closing" posts |

### Posting Frequency by Phase

| Phase | @hairbywillwyatt | @veiledbeadextensions |
|-------|-----------------|----------------------|
| Phase 1 (Weeks 1-2) | 6x/week | 4x/week |
| Phase 2 (Weeks 3-6) | 4-5x/week | 3-4x/week |
| Phase 3 (Weeks 7-8) | 5x/week + daily stories | 4x/week + daily stories |
| Phase 4 (Weeks 9-10) | Daily + 8-10 stories/day | Daily + 5-7 stories/day |
| Phase 5 (Weeks 11-12) | Return to Phase 2 cadence | Return to Phase 2 cadence |

### Cross-Promotion Schedule

| Day | @hairbywillwyatt | @veiledbeadextensions |
|-----|-----------------|----------------------|
| Monday | — | Reposts or mentions Will |
| Tuesday | Tags or mentions @VBE | — |
| Wednesday | — | — |
| Thursday | — | Reposts or mentions Will |
| Friday | Tags or mentions @VBE | — |
| Saturday | — | — |
| Sunday | Rest | Rest |

### Social Media Graphic Dimensions

| Format | Size | Ratio |
|--------|------|-------|
| Feed post | 1080 x 1350 px | 4:5 |
| Carousel slide | 1080 x 1350 px | 4:5 |
| Story | 1080 x 1920 px | 9:16 |
| Reel cover | 1080 x 1920 px | 9:16 |

### Safe Zones (Critical for Mobile Readability)

| Format | Top | Bottom | Left | Right |
|--------|-----|--------|------|-------|
| Feed / Carousel | 100px | 100px | 80px | 80px |
| Story / Reel | 200px | 200px | 80px | 80px |

---

## 10. The 9 Psychological Triggers Used Across All Marketing

These triggers are deliberately activated throughout the funnel — in emails, on social media, in ads, and on the sales page. Understanding them ensures every piece of content serves a strategic purpose.

| # | Trigger | Where It Appears | How It's Activated |
|---|---------|-----------------|-------------------|
| 1 | **Authority** | PLC videos, Instagram education posts, "Miss Florida" credibility marker | Will teaches — teaching equals expertise, expertise equals trust |
| 2 | **Reciprocity** | Lead magnets, free guides, PLC videos, nurture emails | Massive free value creates a natural desire to give back |
| 3 | **Trust** | Consistent posting over weeks, delivering on every promise | Showing up reliably and being transparent about what the course is and is not |
| 4 | **Anticipation** | "Something big is coming" posts, PLC teasers, cart open countdown | Teasing upcoming content and announcing dates in advance |
| 5 | **Likeability** | Will's personal stories, comment replies, DM engagement | People buy from people they like — personality and relatability |
| 6 | **Events/Rituals** | The launch framed as a special event, "Join us for this free training series" | Creating a sense that something is happening right now |
| 7 | **Community** | Comment engagement on PLC videos, enrollment counters | "Over 500 stylists are watching this series!" |
| 8 | **Scarcity** | Cart close deadline, expiring bonuses, limited enrollment window | Forcing a decision by creating a real deadline |
| 9 | **Social Proof** | Testimonials, comment counts, enrollment numbers, DM screenshots | If others are buying, it must be good |

---

## 11. Complete Timeline Summary

| Week | Phase | Key Marketing Actions |
|------|-------|----------------------|
| 1-2 | Phase 1: Build the Machine | Set up Klaviyo flows, build lead magnet page, start posting on both accounts, welcome sequence goes live |
| 3-6 | Phase 2: Get Seen & Collect Emails | Meta ads begin, weekly nurture emails, Pain Box story stickers, grow list to 500+ |
| 7 | Phase 3: Warm Them Up | Send Shot Across the Bow email, release PLC Video 1 + announcement email |
| 8 | Phase 3 (continued) | Release PLC Videos 2 and 3, announcement emails for each, cart open teaser |
| 9-10 | Phase 4: Open Cart | 10 cart emails over 5-7 days, daily Instagram posts + stories, retargeting ads |
| 11-12 | Phase 5: Deliver & Debrief | Buyer onboarding emails, non-buyer survey, data analysis, plan next launch |

---

## 12. Email Platform Setup Checklist (Klaviyo)

| Task | Details |
|------|---------|
| **Create account** | Sign up at klaviyo.com, connect to website domain |
| **Set up sending domain** | Authenticate veiledbeadextensions.com for email delivery |
| **Import brand template** | Build master email template with VBE Black bg, gold accents, font imports |
| **Create segments** | "All Subscribers," "VIP Waitlist," "PLC Viewers," "Cart Abandoners," "Buyers," "Non-Buyers" |
| **Build Welcome Flow** | 4-email automated sequence triggered by lead magnet form submission |
| **Build Buyer Onboarding Flow** | 4-email automated sequence triggered by purchase |
| **Build Non-Buyer Flow** | 1-email automated sequence triggered by cart close + no purchase |
| **Set up signup form** | Embedded form on lead magnet page, styled to match VBE brand |
| **Configure UTM tracking** | Add UTM parameters to all email links for analytics |
| **Test deliverability** | Send test emails, check spam score, verify rendering across clients |

---

## 13. File & Asset Inventory

The following assets need to be created or are already available for the launch:

| Asset | Status | Format | Notes |
|-------|--------|--------|-------|
| Premium Pricing Calculator | To create | PDF | Lead magnet — designed in VBE brand colors |
| Client Acquisition Guide | To create | PDF | Second free resource — delivered in Email 4 |
| Email templates (Klaviyo) | To build | HTML | Master template + variants for each email type |
| Lead magnet landing page | To build | Web page | On veiledbeadextensions.com |
| Sales page | To build | Web page | 16-section structure on veiledbeadextensions.com |
| PLC Video 1: The Opportunity | Will records audio | Video (5-7 min) | Slide deck + Will's voiceover + B-roll |
| PLC Video 2: The Transformation | Will records audio | Video (7-10 min) | Teaching video with diagrams |
| PLC Video 3: The Ownership Experience | Will records audio | Video (5-8 min) | Future-pacing + offer reveal |
| Video Sales Letter (VSL) | Will records audio | Video (10-15 min) | For the sales page |
| Instagram content graphics | Ongoing | PNG (1080x1350, 1080x1920) | Generated using VBE Content Generator skill |
| Meta ad creatives | To create | PNG/MP4 | 3 variations for Phase 2, retargeting for Phase 3-4 |
| VBE logo / wordmark | Existing | SVG/PNG | Used in email headers and landing pages |

---

*This brand kit is a living document. It should be referenced for every email, landing page, ad creative, and social media graphic produced during the VBE launch to ensure absolute brand consistency across all touchpoints.*
