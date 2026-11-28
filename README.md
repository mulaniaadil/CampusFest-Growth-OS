# CampusFest Growth OS

**Risa Labs Growth APM assignment · Challenge A: Attendee Growth**

CampusFest Growth OS is a working analytics dashboard, campaign management tool and embedded growth analyst (chatbot) for a college festival's attendee-acquisition team. Every number in the product and in the 3-slide strategy deck is computed live from the supplied workbook, `Attendee Dataset.xlsx`. Nothing is typed in by hand.

- **Live product:** `https://campus-fest-growth-os.vercel.app/`

---

## Contents
1. [Problem and approach](#1-problem-and-approach)
2. [Research: what the data says](#2-research-what-the-data-says)
3. [Data sources](#3-data-sources)
4. [Data cleaning and metric definitions](#4-data-cleaning-and-metric-definitions)
5. [Detailed calculations](#5-detailed-calculations)
6. [Assumptions](#6-assumptions)
7. [Prioritization framework](#7-prioritization-framework)
8. [The product](#8-the-product)
9. [Growth Analyst (chatbot)](#9-growth-analyst-chatbot)
10. [Setup instructions](#10-setup-instructions)
11. [Tools used](#11-tools-used)
12. [Testing and verification](#12-testing-and-verification)
13. [Known limitations](#13-known-limitations)

---

## 1. Problem and approach

**Challenge A:** maximise the number of people who **actually attend** the festival, within a limited budget.

CampusFest 2025 is fictional. It ran on **12–13 April 2025**, with data covering **15 Jan – 20 Apr 2025** (Asia/Kolkata). Seven campaigns ran against a revised plan:

| Revised target (from 15 Mar 2025) | Target | Actual | Attainment |
|---|---|---|---|
| Identified external people | 3,600 | 3,625 | 100.7% |
| Unique registrations | 3,200 | 2,800 | 87.5% |
| Verified unique external visitors | 2,200 | **2,050** | **93.2%** |
| Marketing budget | ₹3,00,000 | ₹2,74,000 spent | 91.3% |

**Approach:**
1. Rebuild every metric from raw records, using stable IDs and de-duplicated rows.
2. Find where people are lost between awareness and verified attendance.
3. Judge campaigns on **cost per verified attendee**, not clicks or registrations.
4. Size five interventions with explicit, testable assumptions.
5. Put it all into a product the team can run every day.

**Host city (assumption, not from the dataset): Bengaluru.** It has a large concentration of colleges and student clubs, an active campus-ambassador and referral culture, and metro access. Those conditions match the channels that performed best in the data (college partnerships, referrals, ambassadors). No external market statistics are used anywhere in this project.

---

## 2. Research: what the data says

### Finding 1: the biggest leak is after registration, not before
| Stage (campaign-identified people) | People | Step conversion | Lost |
|---|---|---|---|
| Identified via a campaign | 3,500 | — | — |
| Engaged (≥1 identified interaction) | 3,500 | 100.0% | 0 |
| Started the registration form | 3,075 | 87.9% | 425 |
| Registered | 2,800 | 91.1% | 275 |
| Confirmed (latest status) | 2,500 | 89.3% | 300 |
| **Verified attendee** | **1,925** | **77.0%** | **575** |

Plus 125 walk-ins who were verified at the gate without a campaign or registration, giving 2,050 visitors in total.

- **875 registered people (31.3%) never became verified attendees.** They break down as:
  - 575 confirmed but did not attend
  - 183 cancelled
  - 88 waitlisted and never released
  - 29 stuck at "interested"
- Only **700** campaign-identified people never registered.
- The single largest step loss is confirmed → attended.

### Finding 2: two campaigns took most of the budget but delivered fewer attendees
| Campaign | Channel | Spend | Registrations | Verified attendees | Registered → attended | Cost / verified attendee | Quadrant |
|---|---|---|---|---|---|---|---|
| Student Referrals | referrals | ₹19,000 | 350 | 275 | 78.6% | **₹69** | Grow |
| Organic Search | organic | ₹14,000 | 250 | 195 | 78.0% | **₹72** | Grow |
| College Partnerships | college_partners | ₹31,000 | 450 | 385 | 85.6% | **₹81** | Scale |
| Community Groups | community | ₹16,000 | 200 | 165 | 82.5% | ₹97 | Grow |
| Campus Ambassadors | ambassadors | ₹42,000 | 520 | 390 | 75.0% | ₹108 | Scale |
| Paid Social | paid_social | ₹93,000 | 680 | 340 | 50.0% | **₹274** | Fix |
| Creator Partners | creators | ₹59,000 | 350 | 175 | 50.0% | **₹337** | Pause / redesign |

Paid Social and Creator Partners took **55% of spend** and delivered **27% of attributed attendees**. Half of their registrants did not attend: 240 and 115 of the confirmed no-shows came from these two campaigns.

### Finding 3: the identified-people target was met only because of walk-ins
On 11 April, the day before the event, identified external people stood at **3,500 (97.2%)**. The 125 walk-ins identified at the gate pushed the total to 3,625.

### Finding 4: behaviours associated with attendance (associations, not causal effects)
| Signal | Registered → attended (did it) | (didn't) | Difference |
|---|---|---|---|
| Downloaded the brochure | 74.7% | 61.9% | +12.8 pp |
| Asked an event question | 79.4% | 68.0% | +11.4 pp |
| Received nurture email | 69.0% | 68.7% | +0.3 pp |

Nurture emails went almost only to people who had **not** registered: recipients registered at 50%, against 100% of non-recipients. That gap is a targeting effect, not an email effect, and the data has no holdout group to measure email lift.

**Registration timing:** people who registered **31–60 days** before the event attended least (63.1%), against 73.7% for those who registered 8–14 days before.

### Finding 5: people who can be recovered without new acquisition spend
| Pool | People |
|---|---|
| Confirmed registrants who did not attend | 575 |
| Form starters who never registered | 275, of which 115 have not opted out |
| Waitlisted, never released | 88 |
| Registrations stuck at "interested" | 29 |
| Confirmed registrants denied or pending at the gate, never admitted | 60 (20 others recovered on a later attempt) |

---

## 3. Data sources

**The only data source is `Attendee Dataset.xlsx`,** supplied with the assignment and bundled at `app/public/data/Attendee Dataset.xlsx`. The data is synthetic, and the original file is never modified.

| Sheet | Rows read → used | Key | Contents |
|---|---|---|---|
| Read me, Field guide | 8, 86 | — | Rules for using the data (read in full) |
| Event | 1 | — | Dates, timezone (Asia/Kolkata), currency (INR) |
| Targets | 2 | `effective_at` | Launch plan (15 Jan) and revised plan (15 Mar 2025, 09:00 IST) |
| Campaigns | 7 | `campaign_id` | Campaign, channel, owner, planned dates, plan audience/objective |
| Daily Marketing | 483 → 481 | `activity_id` | Daily spend, impressions, clicks, reach, sessions, form starts |
| People | 3,685 | `person_id` | 3,625 external + 40 internal + 10 staff + 10 test |
| Interest and Engagement | 11,650 | `interaction_id` | Identified actions (page visit, brochure, email, opt-out…) |
| Registrations | 2,840 | `registration_id` | 2,800 external + 40 internal |
| Registration History | 5,911 → 5,907 | `history_id` | Full-state status versions |
| Check-ins | 3,390 → 3,370 | `event_id` | Admission attempts: result, verification, source |

No external market data, benchmarks or invented demographics are used. Where the data cannot answer a question (age, college, city, revenue, venue capacity, no-show reasons), the product says so.

---

## 4. Data cleaning and metric definitions

### Cleaning rules (`app/src/data/loadWorkbook.ts`, `app/src/analytics/model.ts`)
1. **De-duplicate on stable IDs.** Exact repeats from import retries count once: 2 daily rows, 4 history versions and 20 check-ins were removed. A repeated ID with *different* content would be flagged; there are none.
2. **Join only on IDs** (`person_id`, `registration_id`, `campaign_id`). Names are display labels, and 3 names are shared by different people.
3. **External people only.** Internal, staff and test records are excluded from acquisition metrics and reported separately.
4. **Time zone.** Every timestamp is treated as IST. A selected date means the end of that day in IST, so results don't depend on the viewer's browser time zone.
5. **Registration status at a date** is the latest history version effective at or before that day. A re-confirmation updates the same registration; it is not a new person (36 registrations were cancelled and later re-confirmed).
6. **Verified attendance** requires a check-in with `result = admitted` and `verification = verified`. The 3,290 verified admission events belong to 2,090 distinct people (2,050 external), so re-entry and second-day admissions are not double-counted.
7. **Spend** is net (debits less credits) on its posting date. Four negative credit rows are kept. ₹2,500 of credits posted after the event, which is why spend reads ₹2,76,500 on 11 Apr and ₹2,74,000 at the end.
8. **Anonymous activity** (impressions, clicks, reach, sessions, form starts) is counted only as events. It is never added to person counts, and reach is never summed into unique people.
9. **Rows missing an ID or timestamp** are excluded and counted, never filled in. There are none in this workbook.

### Metric definitions (used identically in the app, chatbot and deck)
| Metric | Formula |
|---|---|
| Identified external people | Distinct external `person_id` with `first_seen_at` ≤ end of day |
| Unique registrations | Distinct external `person_id` with a registration created ≤ end of day |
| Confirmed / cancelled / waitlisted / interested | Latest status version at the date |
| Verified unique visitors | Distinct external `person_id` with ≥1 admitted + verified check-in |
| Registration conversion | Registrations ÷ identified external people |
| Registration → attendance | Registered verified attendees ÷ registrations |
| Confirmed → attended | (Latest status confirmed **and** verified) ÷ confirmed |
| Cancellation rate | Latest status cancelled ÷ registrations |
| Cost per identified / registration / verified attendee | Cumulative net spend ÷ the matching distinct-person count |
| Target in force | Target row with the latest `effective_at` ≤ end of day |
| Attribution | First touch: `People.first_campaign_id`. This is identical to `Registrations.campaign_id` for every registration (checked) |
| Cohort views | People first identified in the selected range, with outcomes measured at the range end |

---

## 5. Detailed calculations

All figures below come from the full period (15 Jan – 20 Apr 2025) unless stated.

### 5.1 Headline KPIs
| KPI | Calculation | Result |
|---|---|---|
| Registration conversion | 2,800 ÷ 3,625 | **77.2%** |
| Registration → attendance | 1,925 ÷ 2,800 | **68.75%** |
| Confirmed → attended | 1,925 ÷ 2,500 | **77.0%** |
| Cancellation rate | 183 ÷ 2,800 | **6.5%** |
| Cost per identified person | ₹2,74,000 ÷ 3,625 | **₹76** |
| Cost per registration | ₹2,74,000 ÷ 2,800 | **₹98** |
| Cost per verified attendee (all visitors) | ₹2,74,000 ÷ 2,050 | **₹134** |
| Cost per verified attendee (campaign-attributed) | ₹2,74,000 ÷ 1,925 | **₹142** |
| Budget remaining | ₹3,00,000 − ₹2,74,000 | **₹26,000** |
| Registration gap to target | 3,200 − 2,800 | **400** |
| Visitor gap to target | 2,200 − 2,050 | **150** |

### 5.2 Campaign classification (the quadrant matrix)
- **Volume** = the campaign's registrations, compared with the portfolio average (2,800 ÷ 7 = **400**).
- **Quality** = the campaign's registered → attended rate, compared with the portfolio rate (**68.75%**).

| | Quality ≥ 68.75% | Quality < 68.75% |
|---|---|---|
| **Registrations ≥ 400** | **Scale:** Campus Ambassadors, College Partnerships | **Fix:** Paid Social |
| **Registrations < 400** | **Grow:** Student Referrals, Organic Search, Community Groups | **Pause / redesign:** Creator Partners |

### 5.3 Pre-event projection (example: as of 20 March 2025)
- Registrations to date: **1,778**. Registrations in the last 14 days ÷ 14 = **35.9 per day**.
- Projected by the day before the event = 1,778 + 35.9 × days left ≈ **2,568**, about **632 short** of 3,200.
- This is a linear run-rate forecast, labelled as modeled in the product.

### 5.4 Opportunity sizing (modeled incremental verified attendees)

**O1: attendance activation for confirmed registrants**
- Lagging campaigns' confirmed → attended rates: Paid Social 58.6% (580 confirmed), Creator Partners 60.3% (290 confirmed).
- Other campaigns: 1,410 ÷ 1,630 = **86.5%**.
- Full gap = 580 × (86.5% − 58.6%) + 290 × (86.5% − 60.3%) ≈ **238 people**.
- Closing 25% / 50% / 75% of the gap gives **+59 / +119 / +178**.

**O2: shift budget to attendance-efficient campaigns**
- Freed: Creator Partners −50% (₹29,500) and Paid Social −20% (₹18,600), totalling **₹48,100**.
- Lost at the donors' average cost: 29,500 ÷ 337.1 + 18,600 ÷ 273.5 ≈ **156 attendees**.
- Recipients (Grow/Scale campaigns below the portfolio cost per attendee): blended cost ₹1,22,000 ÷ 1,410 = **₹86.5**.
- Added money = ₹48,100 freed + ₹7,000 of unspent budget = **₹55,100**.
- Diminishing-returns assumption: the marginal cost of new attendees is 2× the average (base case), 3× (low) or 1.5× (high).
- Base case gained: 55,100 ÷ (86.5 × 2) ≈ 318.
- Net: 318 − 156 = **+163** (low **+44**, high **+363**).

**O3: recover abandoned and stalled registrations**
- Contactable pool: 115 form abandoners + 29 stuck "interested" = 144.
- Recovery rate of 10% / 20% / 30%, then attendance at 68.75%, gives **+10 / +20 / +30**.

**O4: release the waitlist**
- 88 waitlisted, released at 50% / 75% / 100%, then attendance at 77.0%, gives **+34 / +51 / +68**. This is capped by real venue capacity.

**O5: remove gate friction**
- 60 people lost at the gate, recovered at 25% / 50% / 75%, gives **+15 / +30 / +45**.

**Scenario totals (verified visitors):**
- **Low:** 2,050 + 59 + 44 + 34 + 10 + 15 = **2,212**
- **Base:** 2,050 + 119 + 163 + 51 + 20 + 30 = **2,433** (+18.7%, clears the 2,200 target)
- **Stretch:** 2,050 + 178 + 363 + 68 + 30 + 45 = **2,734**

### 5.5 Proposed budget allocation (base case, ₹3,00,000)
The freed ₹48,100 and ₹7,000 of unspent budget go to the three cheapest-attendee campaigns, split by their verified attendees (rounded to ₹500).

| Line | Actual 2025 | Proposed | Change |
|---|---|---|---|
| College Partnerships | ₹31,000 | ₹56,000 | +₹25,000 |
| Student Referrals | ₹19,000 | ₹36,500 | +₹17,500 |
| Organic Search | ₹14,000 | ₹26,500 | +₹12,500 |
| Campus Ambassadors | ₹42,000 | ₹42,000 | — |
| Community Groups | ₹16,000 | ₹16,000 | — |
| Paid Social | ₹93,000 | ₹74,500 | −₹18,500 |
| Creator Partners | ₹59,000 | ₹29,500 | −₹29,500 |
| O1 reminders (₹4 × 2,500 confirmed) | — | ₹10,000 | new |
| O4 waitlist release | — | ₹2,000 | new |
| O3 registration recovery | — | ₹2,000 | new |
| O5 gate help desk | — | ₹5,000 | new |
| **Total** | **₹2,74,000** | **₹3,00,000** | = approved budget |

---

## 6. Assumptions

| # | Assumption | Where used | Why it is reasonable / how to validate |
|---|---|---|---|
| A1 | First-touch campaign = acquisition source | All campaign metrics | The workbook records one source per person, identical in People and Registrations. Describes a relationship, not cause and effect |
| A2 | Walk-ins have unknown (not zero) acquisition cost | Cost per visitor | No campaign is recorded for them |
| A3 | Lagging campaigns can close 25–75% of the gap to other campaigns' show rate | O1 | Validate with an 80/20 reminder holdout |
| A4 | Marginal cost of extra spend is 1.5–3× the observed average | O2 | The data has one spend level per campaign, so there's no response curve. Validate with a staged 25% shift |
| A5 | 10–30% of contactable form abandoners complete registration | O3 | Not observed. Validate with an A/B test of the recovery message |
| A6 | Venue capacity allows releasing the waitlist | O4 | Capacity is not in the workbook. Release in waves and stop at capacity |
| A7 | 25–75% of gate losses are recoverable | O5 | Denial reasons are not recorded; some denials may be legitimate |
| A8 | Messaging costs about ₹4 per confirmed registrant (3 messages), help desk ₹5,000, recovery or waitlist ₹2,000 each | Budget plan | Planning estimates, labelled in the product |
| A9 | Before the event, show-up is assumed at 70% | Pre-event opportunity sizing only | No attendance exists before 12 April |
| A10 | The five levers add up with limited overlap | Scenario totals | They act on different people. O1 and O4 both depend on show-up, so they may partly overlap |
| A11 | Host city = Bengaluru | Deck framing only | Not in the dataset. No figures depend on it |

---

## 7. Prioritization framework

```
Priority score = Base incremental verified attendees
               × Confidence weight   (High 1.0 · Medium 0.7 · Low 0.4)
               ÷ Effort weight       (Low 1.0 · Medium 1.5 · High 2.5)
               ÷ (1 + days to first signal ÷ 30)
```

| Rank | Opportunity | Base impact | Confidence | Effort | Days to signal | Score |
|---|---|---|---|---|---|---|
| 1 | O1 Attendance activation for confirmed registrants | +119 | Medium | Low | 7 | **67.5** |
| 2 | O2 Shift budget to attendance-efficient campaigns | +163 | Low | Medium | 14 | **29.6** |
| 3 | O4 Release the waitlist against forecast no-shows | +51 | Medium | Low | 7 | **28.9** |
| 4 | O3 Recover abandoned and stalled registrations | +20 | Medium | Low | 3 | **12.7** |
| 5 | O5 Remove gate friction | +30 | Low | Medium | 1 | **7.7** |

*Example: O1 = 119 × 0.7 ÷ 1.0 ÷ (1 + 7/30) = 67.5.*

### Decision rules (scale / change / stop)
| Bet | Scale | Change | Stop |
|---|---|---|---|
| O1 | Reconfirmation ≥ 85% and treatment − holdout attendance ≥ +5 pp | +1 to +5 pp: change timing, add a QR pass | ≤ +1 pp after 7 days |
| O2 | Recipient marginal cost per confirmed registrant ≤ 2× its average | 2–3×: cap spend, test new creative | > 3×, or recipient show rate drops below portfolio |
| O3 | Completion ≥ 20% within 72 h | 8–20%: change timing or copy | < 8%, or opt-outs > 5% |
| O4 | Acceptance ≥ 60% with no capacity breach | 30–60%: release earlier | Capacity alert |
| O5 | Lost-at-gate < 1% on day 1 | 1–3%: add staff to the worst gate | — (operational) |

### Deliberately not funded
- **Scaling Paid Social reach:** 34% of spend for 18% of attendees, with a 50% show rate.
- **Re-funding Creator Partners as it is:** ₹337 per attendee, the highest of all campaigns.
- **Blanket nurture email to every lead:** no measurable lift and a selection bias. Send only to form starters, with a holdout.

---

## 8. The product

| Page | Purpose | Main contents |
|---|---|---|
| **Growth Overview** | Are we on track, and what next? | 4 primary KPIs plus 6 secondary KPIs vs the dated target; acquisition pace (event days marked); funnel; target attainment; **primary friction point**; campaign ledger; channel contribution; recommended next action |
| **Acquisition Analytics** | Why, and where? | Tabs: **Funnel & Status** (stage inspector with numerator, denominator, conversion and loss), **Campaigns & Spend** (matrix, conversion rates, spend efficiency, channels), **Cohorts & Quality** (behaviour signals, timing, attendance quality, recovery pools), **Prioritized Strategy** (ranked opportunities, budget plan, deprioritized ideas) |
| **Campaign Manager** | Execute and track | Searchable list of 7 workbook campaigns plus local **simulated** campaigns; detail pane with plan status, proposed budget vs actual spend, target, experiment plan (hypothesis, leading indicator, scale and stop rules); experiments; tasks (owner, due date, overdue); activity log. Pause, archive and launch actions are confirmed |
| **Growth Analyst** | Ask and act | Chatbot over the same data (see section 9) |
| **Data audit** | Trust | Rows read and used, data-quality findings and how each was handled, definitions, targets, workbook import, workspace reset |

**Shared controls:**
- Phase selector (full period, each target plan, pre-event, event days, post-event), date range, campaign and channel filters, active-filter chips.
- **Import workbook** recomputes everything from a new file.
- **Export** downloads a campaign CSV for the current filters, or a workspace JSON backup.

**Persistence:** campaigns, plan changes, experiments and tasks are saved in the browser, and in **Supabase** when configured, so they survive reloads.

**Design:** a two-colour system, cobalt `#2457D6` (primary) and coral `#F28C6B` (attention only), with white and blue-grey neutrals. It was checked for colour-blind safety, and every chart value carries a text label.

---

## 9. Growth Analyst (chatbot)

**How it works:**
1. The question is parsed for **metrics** (16 supported), **campaigns** (names and aliases), **dates** ("as of 31 March", "in February", "before the event") and **intent** (around 30 analysis types).
2. The matching function runs over the **same calculation code as the dashboard**. Every number is computed; none is generated by a language model.
3. Each answer is laid out as:
   - **conclusion**
   - **supporting metrics** (table)
   - **interpretation** in three boxes: *Observed in the workbook* / *Forecast or hypothesis* / *Limits of the data*
   - **recommended next step**
   - **source metrics** and the **date range** used
4. **Optional Gemini** (`gemini-3.8-flash`, free tier) only rewrites the answer as a short narrative. The API key stays on the server (Vercel function), and the app checks that every number Gemini writes exists in the computed data; any that doesn't is flagged.

**Coverage of the brief:**

| Requirement | How it is met | Example |
|---|---|---|
| Understand the data | Reads live metrics, targets, budgets, tasks and campaign status | "How much budget is left?" gives ₹26,000 of ₹3,00,000 |
| Analyse and diagnose | Comparisons, rankings, funnel bottleneck, trends, owners, audiences | "Where are we losing people in the acquisition funnel?" |
| Recommend actions | Budget, pause/redesign, next 7 days, what-if budget shifts | "Which campaign should receive more budget?" gives Student Referrals at ₹69 per attendee |
| Connect to execution | Action buttons (create task, draft campaign, change plan status) open a **confirmation** first; results appear in Campaign Manager | Pause/redesign answer, then Create task, then Confirm |
| Handle uncertainty | Says what is missing instead of guessing | "Which age group attends most?" and "What is the ROI of paid social?" (revenue not in the data, gives the closest metric) |
| Follow-ups | Remembers the campaigns in focus | "why?", then "and paid social?", then "how confident is this?" |
| Changed data | Recomputes from an imported workbook | With Creator Partners spend set to ₹0, cost per attendee goes from ₹134 to ₹105 |

---

## 10. Setup instructions

### Run locally
**Requirements:** Node.js 20+ (tested on 24) and npm.

Install dependencies and start the dev server:
```powershell
cd app
```
```powershell
npm install
```
```powershell
npm run dev
```
Then open:
- the app: http://localhost:5173
- the deck: http://localhost:5173/deck.html (add `?name=Your%20Name` to set the author line)

The product works fully **without any keys**.

### Optional: Gemini and Supabase (free tiers)
Create `app/.env.local` (template in `app/.env.example`):
```
GEMINI_API_KEY=your-key            # Google AI Studio; server-side only, never prefix with VITE_
GEMINI_MODEL=gemini-3.8-flash
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key   # never the service_role key
VITE_WORKSPACE_ID=campusfest-2025
```

For Supabase, first run [`supabase/schema.sql`](supabase/schema.sql) in the project's SQL editor. It creates the table, the row-level-security policies and the table grants.

### Deploy (Vercel Hobby, free)
1. Push the repository to GitHub.
2. In Vercel, choose **Add New → Project**, import the repository and set **Root Directory = `app`**.
3. Add the five environment variables above, then **Deploy**.
4. `app/api/analyst.ts` becomes a serverless function automatically; `/deck` serves the deck.

### Useful commands (inside `app/`)
| Command | What it does |
|---|---|
| `npm run build` | Type-check and production build |
| `npm run verify` | Print all KPIs computed by the app's own modules (optional workbook path) |
| `npm run test:analyst` | Run the chatbot question battery |
| `npx tsx scripts/brief-check.ts` | Check the chatbot against the brief's requirements |
| `npm run deck:pdf` | Export the 3-slide deck to PDF (dev server must be running) |

---

## 11. Tools used

| Area | Tool | Plan |
|---|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4 | Open source |
| Charts and icons | Recharts 3, lucide-react | Open source |
| Excel parsing | SheetJS `xlsx` 0.18.5 | Open source (npm) |
| Database (optional) | Supabase, `@supabase/supabase-js` | Free tier |
| AI narration (optional) | Google Gemini API (`gemini-3.8-flash`) via Google AI Studio | Free tier |
| Hosting and serverless function | Vercel | Hobby (free) |
| Verification | Python 3 with pandas and openpyxl (independent KPI check); `tsx` scripts | Open source |
| Deck export and review | Headless Chrome (print to PDF), PyMuPDF | Free |
| Development assistant | Claude Code (Anthropic) | — |

**What was reused, modified and verified:**
- **Reused:** no templates. Open-source libraries only.
- **Modified:** the code started from the Vite React-TS starter; all application code was written for this project.
- **Verified:**
  - All headline KPIs and per-campaign figures were checked against an independent pandas script and match exactly.
  - Every screen was tested in the browser at 1440 px and 900 px.

---

## 12. Testing and verification

- **KPI accuracy:** the app's TypeScript calculations and an independent pandas script give identical results: 3,625 / 2,800 / 2,050 / ₹2,74,000 / 68.75% / 77.0%, and every campaign's spend, registrations, attendees and cost.
- **Chatbot:** 26 reference questions (including follow-ups and unanswerable ones) all go to the correct analysis.
- **Changed data:**
  - A modified workbook recomputes every view and answer.
  - A file missing a sheet is rejected with a specific message, and the previous data stays loaded.
- **Workflows tested in the browser:**
  - Filters, phases and chips.
  - Analytics tabs and the stage inspector.
  - Campaign search; pause, archive and restore with confirmations; plan editing; simulated results.
  - Chatbot task creation (cancel adds nothing, confirm adds one); campaign drafts.
  - Persistence across reloads; import and export.
- **Layout:** checked for clipping and overflow at 1440 px and 900 px.

---

## 13. Known limitations

1. **One synthetic edition.** There's no history from other years, so every uplift is modeled and must be validated with the listed experiments.
2. **Missing data.** The workbook has no demographics, college names, city, revenue or ticket price, venue capacity, no-show reasons or creative-level data. The product refuses to invent these.
3. **Attribution is first-touch only.** Campaign comparisons describe what happened; they are not causal proof.
4. **No spend-response curve** (one spend level per campaign), so marginal cost is assumed at 1.5–3× the average.
5. **The chatbot is rule-based over computed functions.** It covers around 30 analysis types and 16 metrics; unusual phrasings get an honest "could not map this question" rather than a guess. Gemini improves wording, not data coverage, and the free tier is sometimes overloaded, in which case the full local answer still shows.
6. **Simulated campaigns** are local plans. Launching does not send real emails, posts or ads, and their results are entered by the team.
7. **Persistence:** localStorage is per browser. Supabase sync stores one JSON document per workspace (last write wins) with a demo access policy, which is not production-grade without Supabase Auth.
8. **Deck format:** the deck is HTML exported to a vector PDF, not an editable `.pptx`. The author name and host city are set by URL parameters, and the city is an assumption.
9. **Security note:** SheetJS 0.18.5 from npm has a published advisory for malicious files. That is acceptable here, since only the bundled or user-chosen workbook is parsed, but a production version should use the SheetJS CDN build.
