# GigShield — Complete Lovable.ai Build Prompt v2
# DEVTrails 2026 Hackathon — AI-Powered Parametric Insurance & Safety Platform

---

## CRITICAL INSTRUCTIONS FOR LOVABLE

Build this ENTIRE application in one pass. Do NOT stop after one page. Every route listed in the sitemap must be fully built with complete UI. Use React Router for all navigation. All data is mock/hardcoded — no backend needed. Read this entire prompt before generating any code.

Total routes to build: 18 routes across 6 modules.

If you run out of space, prioritize in this order:
1. Worker Dashboard + Zone Monitor + Active Delivery Tracker
2. SOS + Legal Aid module (all sub-routes)
3. Claims Center
4. Medical Help
5. Women Safety module
6. Admin Dashboard
7. Landing + Onboarding

---

## APPLICATION IDENTITY

**App name**: GigShield
**Tagline**: "Your income. Your safety. Automatically protected."
**Target user**: Indian gig economy delivery workers — Zomato, Swiggy, Zepto, Blinkit, Amazon, Flipkart partners
**Demo worker**: Arjun Sharma, 28, Zomato food delivery, Andheri West Mumbai, Standard Plan ₹59/week, member since Jan 2026

---

## DESIGN SYSTEM — FOLLOW EXACTLY

### Color Tokens (define as CSS variables in index.css AND tailwind.config.js)

```css
:root {
  --bg-primary: #080D1A;
  --bg-secondary: #0E1525;
  --bg-card: #141E30;
  --bg-card-hover: #1A2540;
  --bg-elevated: #1E2D45;
  --accent-teal: #1AAF80;
  --accent-teal-dim: #0F6E53;
  --accent-teal-glow: rgba(26,175,128,0.15);
  --accent-amber: #F0A500;
  --accent-amber-dim: rgba(240,165,0,0.15);
  --accent-red: #E5484D;
  --accent-red-dim: rgba(229,72,77,0.15);
  --accent-blue: #3B8BF5;
  --accent-pink: #E86BA0;
  --accent-pink-dim: rgba(232,107,160,0.15);
  --text-primary: #F1F5F9;
  --text-secondary: #8B9AB5;
  --text-tertiary: #4A5A72;
  --border: rgba(255,255,255,0.07);
  --border-strong: rgba(255,255,255,0.14);
  --success: #22C55E;
  --warning: #F0A500;
  --danger: #E5484D;
}
```

### Typography
- Import from Google Fonts: `Sora` (weights 400, 500, 600, 700) and `DM Sans` (weights 400, 500)
- Headings: `font-family: 'Sora', sans-serif`
- Body/UI: `font-family: 'DM Sans', sans-serif`
- Monospace data (GPS coords, IDs): `font-family: 'Courier New', monospace`

### Component Patterns

**Cards**: `background: var(--bg-card)`, `border: 1px solid var(--border)`, `border-radius: 16px`, `padding: 20px`

**Status Pills**:
- Active/Safe: teal background at 15% opacity, teal text, teal border
- Warning/Moderate: amber background at 15% opacity, amber text
- Critical/Danger: red background at 15% opacity, red text
- Women Safety: pink background at 15% opacity, pink text

**Buttons**:
- Primary: `background: var(--accent-teal)`, white text, `border-radius: 12px`, `padding: 12px 24px`
- Danger/SOS: `background: var(--accent-red)`, white text, bold, larger padding
- Ghost: transparent, `border: 1px solid var(--border-strong)`, text-primary

**Input fields**: `background: var(--bg-elevated)`, `border: 1px solid var(--border)`, `border-radius: 10px`, `color: var(--text-primary)`, `padding: 12px 16px`

**Mobile touch targets**: minimum 48px height for all interactive elements

### Animations (define in index.css)
```css
@keyframes pulse-dot {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.3); }
}
@keyframes slide-up {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes glow-ring {
  0%, 100% { box-shadow: 0 0 0 0 rgba(229,72,77,0.4); }
  50% { box-shadow: 0 0 0 12px rgba(229,72,77,0); }
}
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
.animate-slide-up { animation: slide-up 0.3s ease forwards; }
.animate-fade-in { animation: fade-in 0.2s ease forwards; }
.pulse-dot { animation: pulse-dot 2s ease-in-out infinite; }
.sos-pulse { animation: glow-ring 1.5s ease-in-out infinite; }
```

---

## COMPLETE SITEMAP — ALL 18 ROUTES

```
/                          → Landing Page
/onboard                   → Onboarding (4-step wizard)
/dashboard                 → Worker Home Dashboard
/zone-monitor              → Live Zone & Trigger Monitor
/delivery/active           → Active Delivery Tracker (with map)
/delivery/history          → Delivery History & Earnings Log
/claims                    → Claims Center
/claims/:id                → Single Claim Detail
/sos                       → Emergency SOS (primary entry)
/legal-aid                 → Legal Aid Hub
/legal-aid/advocate        → Advocate Support
/legal-aid/police          → Police Support Guide
/legal-aid/fir             → FIR Filing Assistant
/legal-aid/rights          → Know Your Rights Chatbot
/medical                   → Medical Help Center
/women-safety              → Women Safety Module
/document-vault            → Document Vault
/profile                   → Profile & Settings
/admin                     → Admin / Insurer Dashboard
```

---

## ROUTE 1: LANDING PAGE (`/`)

### Hero Section
Full-viewport height. Dark background with a subtle animated grid pattern (CSS only — use a repeating linear-gradient to create a grid).

Content (centered, large):
- Small pill badge above headline: "DEVTrails 2026 — Hackathon Project"
- H1 headline: "Your income. Your safety. Automatically protected."
- Subheading: "India's first AI-powered parametric insurance platform for delivery workers. No forms. No waiting. Protection that activates before you even ask."
- Two CTA buttons side by side: [Get Protected →] [Watch Demo]
- Below CTAs: three trust badges in a row: "12M+ Gig Workers in India", "₹0 Claim Forms", "60-Second Payouts"

### How It Works Section
Three steps with numbered icons:
1. You work → GigShield monitors weather, AQI, curfews, and your delivery zone 24/7
2. Disruption detected → Claim auto-triggered by AI before you even notice
3. UPI payout → ₹800 in your account in under 60 seconds

### Protection Coverage Section
Six feature cards in a 3x2 grid:
- Parametric Weather Cover (rain, heat, flood)
- Legal Aid & Advocate Support
- Medical Emergency Help
- Women Safety Shield
- Live Delivery Tracker
- Fraud-Proof AI Engine

### Pricing Section
Three plan cards:

**Basic — ₹29/week**
- Weather + AQI triggers
- ₹500/day coverage
- Know Your Rights chatbot
- Document vault

**Standard — ₹59/week** (RECOMMENDED badge)
- Everything in Basic
- Heatwave + curfew triggers
- Legal Aid chatbot + Police support guide
- FIR filing assistant
- ₹800/day coverage
- Medical emergency guide

**Premium — ₹99/week**
- Everything in Standard
- Lawyer connect (on-call)
- Women safety module
- Live delivery tracker with route analysis
- Bail bond coverage up to ₹5,000
- Recovery day payout
- ₹1,200/day coverage

### Footer
Links: About, How It Works, Pricing, For Platforms, Privacy, Terms. "Made with care for India's gig workers."

---

## ROUTE 2: ONBOARDING (`/onboard`)

Four-step wizard with a progress bar (4 steps shown as dots/segments at top).

**Step 1 — Your Profile**
Fields:
- Full name (text input)
- Phone number (tel input with +91 prefix)
- City (dropdown: Mumbai, Delhi, Bangalore, Hyderabad, Chennai, Pune, Other)
- Gender (3 options as selectable pill buttons: Male / Female / Prefer not to say) — IMPORTANT: if Female is selected, set a state flag `isWoman = true` that enables the Women Safety module throughout the app
- Delivery platform (Zomato / Swiggy / Zepto / Blinkit / Amazon / Flipkart — shown as logo-style cards to click)
- Delivery type (Food / Grocery / E-commerce — selectable pills)

**Step 2 — Work Details**
- Average weekly earnings: range slider ₹2,000–₹15,000, shows value live
- Primary delivery zone / area: text input
- Working hours: checkbox grid (Morning 6am–12pm, Afternoon 12pm–6pm, Evening 6–10pm, Night 10pm–5am)
- Night shift worker toggle (if Night is checked, auto-enable) — shows "1.5x payout multiplier active for night hours"
- Days per week: slider 3–7

**Step 3 — Plan Selection**
Show the three plan cards from landing page. On click, card gets a teal border + checkmark. "Recommended for your earnings" shown on Standard. Also show "Best for women workers" badge on Premium if isWoman = true.

**Step 4 — Confirmation & Activation**
- Summary card: name, platform, zone, plan, weekly premium
- Emergency contact: name + phone number (two fields)
- UPI ID for payouts (text input with @ybl / @oksbi etc. suffix dropdown)
- Large "Activate My Coverage" primary button
- On click: show a full-screen success animation — teal checkmark appears with "Coverage Active" text, then auto-navigate to /dashboard after 2 seconds

---

## ROUTE 3: WORKER DASHBOARD (`/dashboard`)

### Global Layout (applies to all authenticated routes)
- Desktop: Left sidebar (220px) with logo at top, navigation links with icons, user info at bottom
- Mobile: Bottom tab bar with 5 icons (Dashboard, Zone, Delivery, SOS, More)
- Top header bar: GigShield logo, current zone + risk pill, notification bell with badge count, profile avatar
- Demo Mode banner (sticky, slim, amber): "GigShield Demo — DEVTrails 2026 Hackathon"

### Dashboard Content

**Coverage Status Hero Card** (prominent, top of page)
- "COVERAGE ACTIVE" with pulsing green dot (pulse-dot animation)
- Plan: Standard — ₹59/week
- Coverage: ₹800/day | Renews in: 3 days
- Zone risk: "MODERATE — Light rain expected tonight" (amber pill)
- Two action buttons: [Check Zone Status] [Start Delivery]

**Quick Action Grid** (2x2 on mobile, 4 cols on desktop)
Four large buttons with icons:
- SOS Emergency (red, icon: alert-circle) → /sos
- Legal Aid (teal, icon: scale) → /legal-aid
- Medical Help (blue, icon: heart-pulse) → /medical
- Women Safety (pink, icon: shield-heart) → /women-safety (only show if isWoman = true, else show "Document Vault")

**This Week's Stats** (4 metric cards)
- Days Active: 5
- Income Protected: ₹4,000
- Claims Triggered: 1
- Payout Received: ₹800

**Active Alert Banner** (dismissable, animated)
"Heavy rain detected in Andheri West — Coverage active. Payout processing if deliveries halted."

**Active Delivery CTA** (if no delivery active)
Card with: "Start tracking your delivery for real-time route protection and earnings analysis" → [Start Active Delivery] button → /delivery/active

**Recent Claims** (last 3, compact list)
- Mar 18 | Heavy Rain | Paid ₹800 (teal badge)
- Mar 12 | AQI Alert | Paid ₹800 (teal badge)
- Mar 6 | Heatwave | Under Review (amber badge)
[View All Claims →] link

**Weekly Earnings Chart** (Recharts BarChart)
X-axis: Mon–Sun. Two bars per day: "Earned" (teal) and "Protected" (amber for disruption days). Mock data: Mon 850, Tue 920, Wed 0(disrupted)+800payout, Thu 780, Fri 900, Sat 1100, Sun 600.

---

## ROUTE 4: ZONE MONITOR (`/zone-monitor`)

### Header
"Live Zone Monitor" title + "Last updated 2 min ago" + a refresh icon button

### Current Zone Card
- Zone: Andheri West, Mumbai
- Coordinates: 19.1136° N, 72.8697° E (monospace font)
- Overall Risk Level: MODERATE (amber pill, large)

### Four Trigger Status Cards (grid 2x2)

**Weather Trigger**
- Current rainfall: 18mm/hr
- Threshold: 15mm/hr
- Status: TRIGGER ACTIVE (red pill)
- Progress bar: filled past threshold line
- "Payout processing..." with a small spinner

**Air Quality (AQI)**
- PM2.5: 187 AQI
- Threshold: 300 AQI
- Status: SAFE (teal pill)
- Progress bar: ~62% of threshold

**Heat Index**
- Temperature: 32°C
- Threshold: 45°C
- Status: SAFE (teal pill)
- Progress bar: ~71% of threshold

**Zone Activity (Order Volume)**
- Order volume: 78% of normal
- Threshold: drops below 40% of normal
- Status: SAFE (teal pill)
- Progress bar

**Social/Civil Disruptions**
- Area flag: None active
- Status: SAFE (teal pill)
- "No curfews or strikes reported in your zone"

### Trigger History Timeline (last 7 days)
Vertical timeline component. Each entry: date + trigger icon + description + outcome (paid/monitoring):
- Mar 18 — Heavy Rain (18mm) → ₹800 paid
- Mar 15 — AQI Spike (312) → ₹800 paid
- Mar 12 — All clear
- Mar 10 — Heatwave warning (43°C) → Monitoring
- Mar 8 — All clear

### Nearby Zone Risk Table
Small table showing 4 nearby zones with their risk level — Bandra (LOW), Kurla (HIGH), Powai (LOW), Malad (MODERATE)

---

## ROUTE 5: ACTIVE DELIVERY TRACKER (`/delivery/active`)

This is the most technically impressive screen. It simulates a live delivery in progress.

### Map Component
IMPORTANT: Since no real map API key is available, build a beautiful MOCK MAP using pure CSS + SVG:
- Dark-themed map background (dark slate color: #0E1A2B)
- Draw SVG roads as white/gray lines of varying widths on the dark background
- Add small colored rectangles as city blocks
- Show a blue animated dot (the rider's current position) that moves along a pre-defined SVG path when delivery is "active"
- Animate the dot movement with CSS animation over a 30-second loop
- Overlay: current speed badge top-left, zone risk badge top-right
- Show a green pin for pickup point (A), red pin for delivery point (B)
- Show the planned route as a teal dashed SVG line between A and B
- Show the actual traveled path as a solid blue line behind the moving dot
- Show small warning overlay badges at specific points on the route (e.g., "High AQI zone", "Heavy rain area", "Safe zone")

The map should occupy the top 55% of the screen on mobile, full left panel on desktop.

### Delivery Info Panel (below map on mobile, right panel on desktop)

**Active Order Card**
- Order ID: #ZOM-2847391
- Pickup: McDonald's, Versova (Point A — green)
- Delivery: Flat 402, Infinity Towers, Andheri West (Point B — red)
- Estimated distance: 4.2 km
- Estimated time: 18 min remaining
- Status: IN TRANSIT (pulsing teal dot)

**Route Analysis (live updating)**
Four small stat cards updating as delivery progresses:
- Distance Covered: 1.8 km
- Current Speed: 23 km/h
- Zones Passed: 3
- Zone Risk Encountered: 1 (amber)

**Zone Insights Panel**
As the rider moves through zones, show a scrolling log of zone passages:
```
✓ Zone: Versova — LOW risk — 0.6 km
⚠ Zone: DN Nagar — MODERATE risk (AQI 210) — 0.7 km — +₹12 risk bonus
✓ Zone: Andheri W — LOW risk — 0.5 km
```

**Earnings This Delivery**
- Base pay: ₹65
- Surge (rain): +₹20
- Risk zone bonus: +₹12
- Total so far: ₹97
- Protected amount: ₹800 (coverage active)

**Route Deviation Alert**
If rider goes off-route (simulate with a toggle button "Simulate Route Deviation"):
Show a red banner: "Route deviation detected — you are 400m off your planned route. Are you safe?" with two buttons: [I'm Fine] [Send SOS]

**Complete Delivery Button**
Large teal button at bottom: "Mark Delivery Complete" → navigates to delivery summary screen (inline, not a new route) showing: total earnings, zones traveled, risk bonuses earned, coverage status.

---

## ROUTE 6: DELIVERY HISTORY (`/delivery/history`)

### Header with filters
Date range selector (This Week / This Month / All) + platform filter

### Summary Stats (top row, 4 cards)
- Total Deliveries: 47
- Total Earned: ₹38,400
- Risk Bonuses Earned: ₹1,240
- Payouts Received: ₹2,400

### Delivery List
Show 6 mock deliveries as expandable cards:

Each collapsed card shows:
- Date + time
- From → To (abbreviated)
- Distance
- Earnings
- Zone risk badge (LOW/MODERATE/HIGH)

On expand, show:
- Full route breakdown (list of zones passed, each with risk level and distance)
- Zone-by-zone earnings contribution
- Any environmental conditions encountered (rain, AQI, heat)
- If a claim was triggered during this delivery, show it linked
- Mini route visualization (simplified SVG line with zone markers)

Mock deliveries:
1. Mar 19, 6:30pm | Versova → Andheri W | 4.2km | ₹97 | MODERATE (rain bonus ₹20)
2. Mar 19, 4:15pm | Bandra → Kurla | 8.1km | ₹145 | HIGH (AQI bonus ₹35)
3. Mar 18, 8:00pm | Andheri → Goregaon | 6.3km | ₹110 | LOW
4. Mar 17, 7:30pm | Malad → Andheri | 5.8km | ₹89 | MODERATE (claim triggered - ₹800 payout)
5. Mar 16, 5:00pm | Powai → Kurla | 9.2km | ₹162 | LOW
6. Mar 15, 11:00am | Andheri → Bandra | 7.4km | ₹128 | HIGH (heatwave)

### Zone Performance Chart (Recharts)
BarChart showing average earnings per zone for the past month. X-axis: zone names, Y-axis: average ₹ per delivery. Helps rider see which zones pay better.

---

## ROUTE 7: CLAIMS CENTER (`/claims`)

### Header with filter tabs
All | Paid | Under Review | Appealed | Rejected

### Claims Stats Row (3 cards)
- Total Claims: 8
- Total Paid Out: ₹6,400
- Under Review: 1

### Claims List
Show 5 mock claims as cards:

Each card (collapsed):
- Claim ID (e.g., CLM-2024-0318)
- Trigger type badge (color-coded: blue=weather, amber=heat, red=AQI, purple=curfew)
- Date
- Amount
- Status badge

On expand (click to reveal):
- Trigger data: "Rainfall: 22mm/hr exceeded threshold of 15mm/hr"
- Location verification: "GPS confirmed in Andheri West ✓"
- Fraud score: "AI Risk Score: 18/100 — Auto-approved ✓"
- Timeline: Trigger detected → Claim created → Fraud check → Payout sent (with timestamps)
- Payout details: UPI reference number, bank transfer time

For the "Under Review" claim:
- Show "Appeal This Claim" button → opens an inline appeal form with: explanation textarea, photo upload input, submit button → shows "Appeal Submitted" success state

Mock claims:
1. CLM-0318 | Heavy Rain 22mm | Mar 18 | ₹800 | PAID
2. CLM-0312 | AQI Spike 312 | Mar 12 | ₹800 | PAID
3. CLM-0306 | Heatwave 44°C | Mar 6 | ₹800 | UNDER REVIEW
4. CLM-0228 | Curfew — DN Nagar | Feb 28 | ₹800 | PAID
5. CLM-0220 | Heavy Rain 19mm | Feb 20 | ₹800 | PAID

---

## ROUTE 8: CLAIM DETAIL (`/claims/:id`)

Full detail page for a single claim. Use CLM-0318 as the example.

Sections:
- Claim header: ID, status badge, amount
- Trigger evidence card: "Rainfall measured at 22mm/hr at 8:43pm on Mar 18. GigShield threshold: 15mm/hr. This qualifies for full-day coverage."
- Location verification: GPS coordinates + "Confirmed in coverage zone" + distance from zone boundary
- AI verification log: step-by-step log of the fraud check: GPS check ✓, Cell tower cross-check ✓, Platform activity check ✓, Cluster detection: No cluster found ✓, Final score: 18/100
- Payout timeline: Trigger at 8:43pm → Claim auto-created 8:43pm → Fraud check complete 8:44pm → Payout initiated 8:44pm → UPI credited 8:46pm
- Download claim report button (just UI, no actual download needed)

---

## ROUTE 9: SOS EMERGENCY (`/sos`)

This screen must feel URGENT and TRUSTWORTHY. Large elements, high contrast.

### Pre-SOS State (default)

Top section — reassurance text:
"GigShield has your back. In any emergency, we're one tap away."

**THE SOS BUTTON** — the most important UI element in the entire app:
- Large circle button, diameter ~160px on mobile
- Color: `var(--accent-red)`, bold white text "SOS"
- Subtitle below: "Hold 2 seconds to activate"
- The sos-pulse animation (red glow ring) always active
- On press (simulate with click → hold state for 2 seconds using a progress ring that fills around the circle): activate SOS

Below the SOS button, four smaller action buttons in a 2x2 grid:
- [Report Incident] → inline form
- [Connect Lawyer] → /legal-aid/advocate
- [Medical Emergency] → /medical
- [Share Location] → opens location sharing panel

**"What happens when you press SOS" info card**:
Checklist with icons:
- Your GPS location is recorded instantly
- A 60-second audio clip is auto-saved
- Your emergency contact (Priya Sharma) is texted
- Legal team is notified
- Incident report is auto-created

### Post-SOS State (after activation)

Replace the entire screen content with:

**"SOS SENT" heading** (large, red)

**Auto-actions checklist** — items appear one by one with 800ms delay between each (use setTimeout in React state):
1. ✓ Location recorded — 19.1136° N, 72.8697° E (appears immediately)
2. ✓ Emergency contact alerted — Priya Sharma notified (appears after 1s)
3. ✓ Audio recording started — 60s clip saved (appears after 2s)
4. ✓ Incident report created — #INC-20260319-001 (appears after 3s)
5. ✓ Legal team notified (appears after 4s)

**Advisor Connecting Card** (appears after 4s):
- "Legal advisor connecting"
- Countdown timer: starts at 8:00 and counts down (use setInterval)
- Advisor name: Advocate Meera Joshi
- "Available 24/7 for GigShield Premium members"

**Live Location Sharing Panel** (appears after all checks):
- "Your location is being shared with your emergency contact and legal team"
- Sharing duration: 30 minutes
- [Stop Sharing] button
- Shows a mini version of the mock map with a pulsing blue dot

**Cancel / I'm Safe button** (always visible in post-SOS state):
Large ghost button: "I'm Safe — Cancel SOS" → resets to pre-SOS state with a confirmation prompt

---

## ROUTE 10: LEGAL AID HUB (`/legal-aid`)

### Hub Layout
Header: "Legal Aid" with a "Coverage Active" badge

**Four large navigation cards** (2x2 grid, each takes the user to a sub-route):

1. **Advocate Support** → /legal-aid/advocate
   - "Connect with a verified lawyer"
   - "Response time: ~8 minutes"
   - Premium badge

2. **Police Support** → /legal-aid/police
   - "Know your rights during a police interaction"
   - "Step-by-step guidance"

3. **FIR Filing Assistant** → /legal-aid/fir
   - "File a complaint with guided help"
   - "AI-assisted form completion"

4. **Know Your Rights** → /legal-aid/rights
   - "Ask any legal question"
   - "Available 24/7"

**Quick Help Section** — three expandable accordion items:
- "What to do if police stops you" — shows a 4-step guide on expand
- "What to do if a customer assaults you" — 4-step guide
- "What to do if your vehicle is seized" — 4-step guide

**Legal Coverage Summary Card**
- Bail bond coverage: up to ₹5,000
- Legal expense reimbursement: up to ₹2,000
- Lawyer consultations: 2 free per month (Premium)

---

## ROUTE 11: ADVOCATE SUPPORT (`/legal-aid/advocate`)

### Available Advocates List
Show 3 mock advocate cards:

Each card:
- Avatar with initials
- Name + specialization
- Languages: Hindi, English, Marathi
- Rating: 4.8/5.0 (show stars)
- Response time: ~8 min
- Status: AVAILABLE (green dot) or IN SESSION (amber dot)
- [Connect Now] button (primary) + [Schedule Call] button (ghost)

Mock advocates:
1. Adv. Meera Joshi — Labor & Criminal Law — Available — Rating 4.9
2. Adv. Rajan Tiwari — Police Harassment Cases — Available — Rating 4.7
3. Adv. Sunita Rao — Women's Rights & Labor Law — In Session — Rating 4.8 (show "Next available in 20 min")

### Connect Flow (inline, no new route)
On clicking "Connect Now" for Adv. Meera Joshi:
- Show a connecting screen with animated dots
- After 2 seconds (simulated), show "Connected" state:
  - Advocate profile card
  - Chat interface (simple mock chat with 2 pre-loaded messages):
    - Bot: "Hello Arjun, this is Adv. Meera Joshi. How can I help you today?"
    - User: (empty, with input ready)
  - Duration timer (counting up from 0:00)
  - [End Session] button

### Previous Consultations
Compact list of 2 past sessions:
- Mar 10 | Adv. Rajan Tiwari | 12 min | Police stop incident | Resolved
- Feb 22 | Adv. Meera Joshi | 8 min | False complaint | Resolved

---

## ROUTE 12: POLICE SUPPORT GUIDE (`/legal-aid/police`)

### Layout: Tabbed guide with 3 tabs

**Tab 1 — During a Police Stop**
Numbered step cards:
1. Stay calm. Pull over safely and turn off your engine.
2. You have the right to ask "Why am I being stopped?" — do so politely.
3. Show your Aadhaar + driving licence + platform delivery ID. Nothing else is required.
4. You cannot be detained without a specific complaint or arrest warrant.
5. If detained, immediately say "I want to call my lawyer" and use GigShield SOS.
6. Do NOT sign any document without reading it or without a lawyer present.

**Tab 2 — Your Rights (Quick Reference)**
Accordion items (expandable, one at a time):
- Can police search my vehicle? — Expansion: "Police need reasonable suspicion to search. You can politely ask what section of law authorizes the search."
- Can they take my phone? — "No, unless under a court order. You can refuse."
- What if I'm arrested? — "You have the right to know the charges, the right to inform a family member, and the right to a lawyer. Do not sign anything."
- What is Section 41A? — "A notice to appear, not an arrest. You can comply without being taken to custody."
- Difference between detention and arrest — explanation

**Tab 3 — Emergency Numbers**
Card list:
- Police: 100
- Women helpline: 1091
- Legal aid: 15100
- GigShield Legal Hotline: 1800-GIG-HELP (mock)
- Emergency contact: Priya Sharma — +91 98765 43210

Each number has a [Call] button (tel: link, just show it even if not functional in demo)

### Incident Quick-Report Banner (sticky bottom)
"Were you stopped by police just now?" [Report This Incident →] — links to FIR assistant

---

## ROUTE 13: FIR FILING ASSISTANT (`/legal-aid/fir`)

### Multi-step FIR form (5 steps with progress bar)

**Step 1 — Incident Type**
Six selectable incident type cards (tap to select one):
- Police Harassment
- Customer Assault
- Theft / Robbery
- Vehicle Seizure
- Wrongful Detention
- Other

**Step 2 — When & Where**
- Date of incident: date picker (default today)
- Time of incident: time picker
- Location: text input (pre-fill with "Andheri West, Mumbai" from worker profile)
- Were you on duty at the time? Yes/No toggle
- If yes, show: Order ID field (optional)

**Step 3 — What Happened**
- Detailed description: textarea (min 100 characters, show live character count)
- AI Assist button: "Let AI help structure my complaint" — on click, shows a structured template pre-filled into the textarea based on the incident type selected in Step 1. For Police Harassment template:
```
On [date] at approximately [time], while I was on duty as a delivery partner for Zomato in [location], I was stopped by [police/person]. [Space for specific details]. I believe this constitutes [harassment/unlawful detention/etc.] under [Section]. I am requesting formal action.
```
- Were there witnesses? Yes/No toggle → if yes, show witness name + contact field
- Photo/video evidence: file upload input (show accepted formats, no actual upload needed)

**Step 4 — Your Details**
Pre-filled from profile (read-only for most):
- Full name: Arjun Sharma
- Address: (editable)
- Phone: pre-filled
- Aadhaar number: (editable, masked)
- Platform ID: ZOM-AR-28473 (from profile)

**Step 5 — Review & Submit**
- Full complaint preview in a styled card (looks like a formal document)
- Show: "This complaint will be submitted to: Mumbai Police Online Portal"
- Two buttons: [Download as PDF] (ghost) and [Submit Complaint] (primary)
- On submit: show success state with:
  - FIR reference number (mock: MH-FIR-2026-039847)
  - "Your complaint has been recorded"
  - "GigShield legal team has been notified and will follow up within 2 hours"
  - [Share with Advocate] button
  - [Back to Legal Aid] button

---

## ROUTE 14: KNOW YOUR RIGHTS CHATBOT (`/legal-aid/rights`)

### Chat Interface

Header: "Shield AI" with a small teal robot/shield icon, subtitle "Your 24/7 legal guide"

**Pre-loaded conversation** (shown when page loads, appearing sequentially with 200ms delay between each bubble):

Shield AI: "Namaste Arjun! I'm Shield AI, your GigShield legal guide. I can help you understand your rights as a delivery worker in India. What would you like to know?"

User: "Can police stop me without reason while I'm on a delivery?"
Shield AI: "Yes, they can ask you to stop, but they cannot detain you without a reason. You have the right to ask 'Why am I being stopped?' Under Section 41 CrPC, police need a specific complaint or warrant to arrest you. Always show your Aadhaar + platform ID and nothing else. Tap the button below for the full Police Support Guide."
[View Police Support Guide] (teal button appears inside the chat bubble)

User: "A customer gave me a 1-star rating and filed a false complaint. What should I do?"
Shield AI: "Don't panic — this is more common than you think. Here's what to do: 1) Screenshot ALL order details, delivery photos, and the rating immediately. 2) Contact your platform's grievance cell within 24 hours (Zomato: 022-6130-7777). 3) You can file a counter-complaint. GigShield can connect you with an advocate who handles these cases regularly. Would you like me to connect you with one?"
[Connect with Advocate] button inside bubble

User: "Is it legal for a customer to record me without permission?"
Shield AI: "In public spaces in India, recording is generally permitted. However, if a customer uses such recording to threaten, defame, or harass you, that becomes illegal under IT Act Section 67 and IPC 503 (criminal intimidation). Document the incident immediately. If threatened with a recording, say calmly: 'I'm going to report this to my platform and the police if necessary.' GigShield's legal team can advise further."

**Input area** (sticky bottom):
- Text input: "Ask anything about your legal rights..."
- Language toggle: EN / हिं (Hindi) (UI only — just show the toggle, responses stay in English for demo)
- Send button (teal arrow)

**Mock response logic** (on any new message typed and sent):
Randomly pick one of three pre-written responses:
Response A: "Great question. Under Indian labor law, gig workers are entitled to [explanation]. If you're facing this situation, I recommend [action]. Would you like to connect with an advocate?"
Response B: "This falls under Section [X] of the IPC/CrPC. In short: [simple explanation]. Your rights here are: 1) [right], 2) [right]. GigShield covers legal expenses up to ₹2,000 for this type of case."
Response C: "Many delivery partners face this. Here's what you should know: [explanation]. The most important immediate step is to [action]. Tap below to report this to GigShield's legal team."
[Report to GigShield] button inside response bubble

**Suggested questions** (chips, shown below the pre-loaded conversation):
- "Can police seize my delivery bag?"
- "What if my platform deactivates my account?"
- "My customer threatened me — what do I do?"
- "What is the Gig Workers Welfare Fund?"

---

## ROUTE 15: MEDICAL HELP (`/medical`)

### Layout: Information + Emergency hub

**Emergency Action Banner** (top, always visible)
If genuine emergency: "Call 108 (Ambulance) immediately. Then use GigShield coverage below."
[Call 108] button (large, red, tel:108 link)

**Coverage Summary Card**
- Medical emergency guide: Included in all plans
- First aid expense coverage: ₹500 (Standard), ₹1,500 (Premium)
- Hospital liaison: Premium only
- Note: "GigShield does NOT cover health insurance, surgery, or ongoing medical treatment. We cover incident-related first aid and emergency guidance only."

**Emergency Situations Grid** (4 cards, each expandable)

1. **Accident While On Duty**
On expand:
- Step 1: Ensure your safety — move to the side of the road
- Step 2: Call 108 for ambulance if injured
- Step 3: Call GigShield SOS — we will notify your emergency contact
- Step 4: Take photos of the scene if safe to do so
- Step 5: Do NOT move an injured person unless trained
- Step 6: File incident report in GigShield — first aid expenses covered up to ₹500
[Report Accident Incident] button

2. **Heat Exhaustion / Heat Stroke**
On expand:
- Symptoms: dizziness, nausea, stopping sweating, confusion
- Immediate: Move to shade. Cool water on neck and wrists. Lie down.
- Call 108 if: worker loses consciousness or cannot stand
- GigShield: heatwave trigger may be active — check zone status
[Check Heatwave Coverage]

3. **Respiratory Distress (High Pollution)**
On expand:
- If AQI is above 300: stop working and seek shelter
- Cover nose and mouth with wet cloth if no mask
- If breathing difficulty: call 108 immediately
- GigShield: AQI trigger may be active
[Check AQI Coverage]

4. **Dog Bite / Animal Attack**
On expand:
- Wash wound with soap and water for 15 minutes
- Go to nearest government hospital for anti-rabies injection (free)
- Document with a photo
- Report to your platform as a work incident
- GigShield covers first aid expenses: ₹500
[File Incident Report]

**Nearby Hospitals Quick Link**
Three mock hospital cards:
- Kokilaben Hospital — 2.3 km — 24/7 Emergency: 022-4269-6969
- Andheri Government Hospital — 0.8 km — Free OPD
- Seven Hills Hospital — 3.1 km — 24/7: 022-6767-6767
Each with a [Get Directions] button (not functional, just UI)

**First Aid Expense Claim**
Card: "Did you incur first aid expenses during a work incident?"
[File Medical Expense Claim] button → opens a simple 3-field inline form: Date, Amount, Description + [Submit] button → success state

---

## ROUTE 16: WOMEN SAFETY MODULE (`/women-safety`)

This module should feel warm, empowering, and trustworthy — not alarming. Use the pink accent color as the primary accent for this entire screen.

Show a note at the top for non-women users who navigate here: "This module is optimized for women delivery workers. All features are available to everyone."

### Hero Card
"GigShield Women Safety Shield" — pink bordered card
"You are not alone. GigShield provides 24/7 safety support specifically designed for women delivery workers."

### Quick Emergency Actions (most important, at top)

**Women's SOS** (large pink button, not red — distinct from general SOS)
"Tap for women's emergency support"
On tap: shows SOS flow but with additional step: "Connecting to women's support cell + Mahila helpline notified"

**Mahila Helpline** — [Call 1091] button (tel:1091, large, prominent)

**GigShield Women's Cell** — "Connect with a woman advocate or counselor" → links to /legal-aid/advocate (Adv. Sunita Rao specifically)

### Safety Feature Cards (expandable)

1. **Unsafe Customer Alert**
"Report a customer who made you feel unsafe"
On expand:
- Order ID field
- What happened: selectable options (Verbal harassment / Inappropriate comments / Threatening behavior / Physical contact / Forced entry to vehicle)
- Description textarea
- Would you like us to flag this customer? toggle
- [Submit Report] → success: "Reported. Your platform's safety team will be notified. This customer is flagged in GigShield."

2. **Safe Route Preference**
"Tell us your safety preferences for route recommendations"
On expand:
- Avoid isolated roads after dark: toggle (default ON)
- Prefer well-lit main roads: toggle (default ON)
- Alert me if delivery destination is in a flagged zone: toggle (default ON)
- Maximum walking distance from parking to door: slider 0–500m
[Save Preferences] button

3. **Journey Check-in**
"Let someone know you arrived safely"
On expand:
- Select contacts to notify: checkboxes for pre-saved contacts (Priya Sharma)
- Auto-notify when delivery is marked complete: toggle
- If I don't check in within [15 min] of expected delivery time, notify: toggle + time picker
[Activate Journey Check-in] button

4. **Emergency Contact Management**
Shows current emergency contacts:
- Priya Sharma (Sister) — +91 98765 43210 — Primary
[Add Emergency Contact] button → inline form

5. **Know Your Rights as a Woman Worker**
Expandable content:
- "Platforms are required to have a complaints committee for sexual harassment (POSH Act 2013)"
- "You have the right to refuse any delivery you feel unsafe completing — contact GigShield for income protection if you do"
- "If assaulted: call 1091, preserve evidence, call GigShield SOS, we will connect a woman advocate within 10 minutes"
[View Full Women's Legal Guide] → links to /legal-aid/rights with a pre-loaded women-specific query

6. **Night Shift Safety**
Card only visible if worker has night hours selected:
- "Night shift workers get 1.5x payout multiplier"
- "Extra check-in alerts every 30 minutes during night shifts"
- "SOS response time priority: under 3 minutes"

### Safety Resources
Compact list of resources:
- National Women Helpline: 181
- Mahila Police: 1091
- Domestic Violence: 181
- POSH Helpline: 1800-419-9099
- GigShield Women's Cell: 24/7

---

## ROUTE 17: DOCUMENT VAULT (`/document-vault`)

### Header
"Document Vault — Your documents, secured and always ready"

### Vault Status Bar
"3 of 5 documents uploaded" — progress bar, amber color

### Document Cards (list)

5 document slots shown as cards:

1. **Aadhaar Card** — Verified ✓ (green badge) — Uploaded Mar 1, 2026 — [View] [Share] buttons
2. **Driving Licence** — Verified ✓ (green badge) — Uploaded Mar 1, 2026 — [View] [Share]
3. **Platform ID (Zomato)** — Verified ✓ (green badge) — ZOM-AR-28473 — [View] [Share]
4. **Vehicle Registration** — NOT UPLOADED (amber badge) — [Upload Now] button
5. **Insurance Certificate** — NOT UPLOADED (amber badge) — [Upload Now] button

Each uploaded document card on expand shows:
- Document type
- Upload date
- Verification status
- Mock preview (a simple rectangle representing the document with some text)
- [Share with Legal Advisor] button
- [Download] button
- [Delete] button (requires confirmation)

### Emergency Share
Prominent card at bottom:
"In an emergency, share all verified documents instantly"
[Share All with Legal Team] button (teal) — on click: shows "Shared — Legal team has received your documents" toast notification

### Upload Flow (inline, triggered by [Upload Now])
Show an upload area with dashed border: "Tap to upload or take a photo"
File input (image/pdf)
After selecting: show a processing animation → "Document uploaded. Verification in progress (usually within 1 hour)."

---

## ROUTE 18: PROFILE & SETTINGS (`/profile`)

### Profile Card (top)
- Avatar circle with initials "AS" (teal background)
- Name: Arjun Sharma
- Plan: Standard — ₹59/week — ACTIVE (teal badge)
- Member since: January 2026
- Worker ID: GS-MH-28473
- Platform: Zomato — Food Delivery
- Zone: Andheri West, Mumbai

### Editable Profile Section
Fields with inline edit (click pencil icon to edit, confirm with checkmark):
- Phone: +91 98765 XXXXX (masked)
- UPI ID: arjun.sharma@ybl
- Emergency contact: Priya Sharma — +91 98765 43210
- Delivery zone: Andheri West

### Plan & Coverage
- Current plan card with features listed
- [Upgrade to Premium — ₹99/week] CTA (if on Standard)
- Coverage renewal date
- Auto-renewal toggle (default ON)

### Notifications
Toggle list:
- Trigger alerts (rain, heat, AQI) — ON
- Payout notifications — ON
- Weekly earnings summary — ON
- Zone risk warnings — ON
- Legal aid updates — ON
- Women safety alerts — ON (show only if isWoman)
- Night shift check-ins — ON (show only if night hours enabled)

### App Preferences
- Language: English / हिंदी (toggle, UI only)
- Notification sound: ON/OFF
- Biometric login: ON/OFF

### Account Actions
- [Download My Data] (ghost button)
- [Contact Support] (ghost button)
- [View Terms & Privacy] (text link)
- [Log Out] (red text link, bottom)

---

## ROUTE 19: ADMIN DASHBOARD (`/admin`)

Visual style: LIGHTER than worker screens. Use `var(--bg-secondary)` as background. More data-dense. Professional analytics feel.

### Role Switcher
Show in top nav: a pill toggle [Worker View] / [Admin View] — switches between /dashboard and /admin

### Top KPI Row (4 cards)
- Active Policies: 12,847 (teal)
- Claims This Week: 284 (amber)
- Fraud Flagged: 3 (0.4%) (red)
- Loss Ratio: 68% (blue)

### Live Zone Risk Grid
An 8-cell grid showing Mumbai zones, each with a colored background based on risk:
- Andheri West: HIGH (red bg at 20% opacity, "18mm rain active")
- Kurla: CRITICAL (deeper red, "Cluster alert")
- Bandra: MODERATE (amber)
- Powai: LOW (teal)
- Malad: MODERATE (amber)
- Thane: LOW (teal)
- Borivali: LOW (teal)
- Dadar: MODERATE (amber)

### Claims Approval Queue
Table with columns: Claim ID | Worker | Trigger | Fraud Score | Status | Actions

5 rows:
- CLM-0321 | GS-MH-28473 | Heavy Rain | 18/100 (green) | Pending | [Approve] [Hold]
- CLM-0320 | GS-MH-19284 | AQI Spike | 67/100 (amber) | Pending | [Approve] [Hold] [Reject]
- CLM-0319 | GS-MH-30492 | Heatwave | 85/100 (red) | Flagged — Hold | [Review Details] [Reject]
- CLM-0318 | GS-MH-22847 | Heavy Rain | 12/100 (green) | Approved | [View]
- CLM-0317 | GS-MH-18293 | Curfew | 34/100 (amber) | Pending | [Approve] [Hold]

### Fraud Detection Panel
Two sub-sections side by side on desktop:

Left — Risk Score Distribution (Recharts BarChart):
X-axis: score bands (0–30, 30–50, 50–70, 70–100)
Y-axis: claim count
Data: 241 auto-approved, 38 soft review, 5 flagged

Right — Syndicate Alert Card (red bordered):
"Cluster Detected"
"18 claims submitted from Kurla West zone between 11:30pm–11:50pm on Mar 19"
"Geographical radius: 400m — Possible coordinated fraud"
[Investigate] [Dismiss] buttons

### Weekly Analytics Chart (Recharts LineChart)
Three lines over 4 weeks: Premium Collected (green), Claims Paid (amber), Fraud Prevented (red dashed)
Show data: Week 1: 580k/310k/45k, Week 2: 620k/290k/52k, Week 3: 590k/350k/38k, Week 4: 640k/280k/61k

### Trigger Log Feed (live log style)
A scrolling list of recent trigger events (newest first):
```
[11:43pm] RAIN TRIGGER — Andheri West — 18mm/hr — 47 claims auto-created
[11:38pm] AQI ALERT — Kurla — PM2.5 312 — 23 claims auto-created
[10:15pm] HEAT ALERT — Dadar — 44.2°C — Monitoring (threshold 45°C)
[9:30pm] ALL CLEAR — Powai — Previous rain trigger resolved
```

---

## FINAL IMPLEMENTATION CHECKLIST FOR LOVABLE

Before finishing, verify every item:

[ ] All 18 routes are built and navigable via React Router
[ ] Desktop sidebar navigation links to all routes
[ ] Mobile bottom tab bar (5 tabs: Dashboard, Zone, Delivery, SOS, More — "More" opens a modal with links to all other routes)
[ ] Landing page has working [Get Protected] → /onboard navigation
[ ] Onboarding Step 4 "Activate Coverage" navigates to /dashboard
[ ] SOS button has the hold-to-activate interaction (progress ring filling over 2 seconds)
[ ] All Recharts charts render with correct mock data
[ ] Active Delivery mock map is built with SVG (no external map API)
[ ] FIR form has AI Assist button that pre-fills the textarea
[ ] Know Your Rights chatbot has working send-message interaction
[ ] Women Safety module uses pink accent, not teal
[ ] Document Vault shows upload flow when clicking "Upload Now"
[ ] Admin dashboard is visually distinct from worker screens
[ ] Color tokens are applied consistently (not hardcoded hex values in components)
[ ] Mobile: all touch targets minimum 48px height
[ ] "Demo Mode" amber banner appears on all authenticated screens
[ ] isWoman state: if Female selected in onboarding, show Women Safety in Quick Actions and show women-specific badges on Premium plan
[ ] All claim status badges are color-coded: teal=paid, amber=review, red=rejected
[ ] SOS post-activation: auto-actions appear sequentially with delays
[ ] Delivery history expandable cards show zone-by-zone breakdown

---

## DO NOT DO THESE THINGS

- Do NOT use Inter or Roboto font
- Do NOT use purple gradients or generic SaaS aesthetics
- Do NOT use Google Maps or Mapbox (use SVG mock map)
- Do NOT make the admin dashboard the same dark theme as worker screens
- Do NOT use placeholder Lorem ipsum text anywhere — use the mock data provided
- Do NOT skip any route — all 18 must be built
- Do NOT make the SOS button smaller than 140px diameter on mobile
- Do NOT forget the mobile bottom tab bar
- Do NOT use blue as a primary accent — teal (#1AAF80) is the primary, blue is only for informational elements