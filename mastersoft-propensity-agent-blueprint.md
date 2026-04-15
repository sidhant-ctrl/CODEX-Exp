# Mastersoft International Buying-Propensity Agent Blueprint

Date: 2026-04-14

## Objective

Build an agent that, given a `country` and a `customer segment`, returns the top 5 institutions most likely to buy a Mastersoft solution in the next 18 months.

Important: the agent should predict **who is most likely to buy Mastersoft**, not just which institutions are large or prestigious.

## First Principle

Do **not** build one model for all education segments.

Build separate agents or separate scoring models for:

- Higher education: universities, colleges, multi-campus tertiary institutions
- K-12 private schools and school groups
- Large education groups with multiple brands/campuses

Why:

- Buying triggers are different
- Procurement motions are different
- Budget owners are different
- Data sources are different
- Mastersoft fit is strongest in some segments and weaker in others

If you want the highest precision, start with:

- `Higher education`
- `Private / autonomous universities and colleges`
- `English-medium or English-operating markets`

That is the cleanest wedge for Mastersoft's current public positioning around SIS, admissions, exams, OBE, finance, HR, and campus operations.

## The Right Prediction Target

The agent should estimate:

`P(Buy Mastersoft in next 18 months)`

That is not one thing. It is the combination of three probabilities:

1. `P(Change or buy new ERP/SIS in next 18 months)`
2. `P(Mastersoft makes the shortlist)`
3. `P(Mastersoft wins if shortlisted)`

This matters because many institutions may be likely buyers of software in general, but poor targets for Mastersoft specifically.

## Recommended Scoring Structure

Use 3 subscores and one final rank score.

### 1. Need / Timing Score

Question: how likely is this institution to actively evaluate or buy a new system within 18 months?

Score this from `0-100`.

Recommended weight inside the final model: `45%`

Signals:

- Public RFP, tender, RFI, pre-market engagement, procurement notice: `+25`
- ERP / SIS / student systems transformation job posting in last 9 months: `+18`
- Strategic plan or annual report mentions digital transformation, student systems, admissions modernization, data unification, or process automation: `+12`
- New campus, merger, transnational expansion, online expansion, or major academic restructuring: `+10`
- Strong accreditation / compliance / OBE / reporting burden: `+10`
- Enrollment volatility, retention pressure, student service complaints, or manual workflow pain: `+10`
- Recent growth in international student recruitment or admissions operations complexity: `+8`
- Board or executive speeches referencing modernization, analytics, or student success platforms: `+7`

Negative signals:

- New ERP / SIS contract awarded in last 24 months: `-30`
- Public implementation already underway with major incumbent vendor: `-20`
- Strong evidence of multi-year lock-in or recently renewed contract: `-15`

### 2. Mastersoft Fit Score

Question: if they buy, how naturally does Mastersoft fit the use case?

Score this from `0-100`.

Recommended weight inside the final model: `35%`

Signals:

- Multi-campus or multi-entity governance model: `+15`
- Needs 3 or more Mastersoft-aligned modules:
  - admissions / lead management
  - SIS
  - exams
  - fees / finance
  - OBE / accreditation
  - HR / payroll
  - hostel / library / campus ops
  `+20`
- Institution size and complexity fit the mid-market to upper-mid-market band: `+15`
- Strong need for admissions growth, student retention, or dropout analytics: `+10`
- Strong academic administration complexity: credits, curriculum mapping, outcome tracking, examination workflows: `+12`
- Cost sensitivity versus large global incumbents: `+10`
- English operating environment or localization feasibility is good: `+8`
- Similarity to Mastersoft's existing customer profile: `+10`

Negative signals:

- Very small institution with low operational complexity: `-15`
- Ultra-premium institution likely to prefer top-tier global incumbent only: `-15`
- Product gaps for local compliance, language, or integrations: `-20`

### 3. Win Feasibility Score

Question: can Mastersoft realistically access, sell, implement, and win the deal?

Score this from `0-100`.

Recommended weight inside the final model: `20%`

Signals:

- Procurement allows foreign SaaS or partner-led bidding: `+15`
- Decision-makers are identifiable and reachable: `+10`
- Local partner / reseller / implementation coverage exists or is easy to build: `+15`
- No deeply entrenched incumbent or dissatisfaction with incumbent is visible: `+15`
- Strong similarity to existing reference customers in geography or segment: `+10`
- Fast governance model: private, independent, founder-led, or autonomous board-led institution: `+12`
- Data privacy, hosting, and compliance barriers are manageable: `+10`
- Institution appears open to modular adoption rather than one huge rip-and-replace: `+8`

Negative signals:

- Public procurement complexity is extreme and partnerless: `-20`
- Local hosting or certification requirement cannot currently be met: `-20`
- Very strong incumbent lock-in with recent positive renewal: `-15`

## Final Ranking Formula

For `v1`, do not pretend you have exact probabilities if you do not have historical win/loss data yet.

Use a rank score first:

`Rank Score = 0.45 * NeedTiming + 0.35 * MastersoftFit + 0.20 * WinFeasibility`

Then map to a probability band:

- `80-100`: Very high
- `65-79`: High
- `50-64`: Medium
- `Below 50`: Low

After you collect at least `50-100` qualified opportunities with outcomes, calibrate the score into a real probability model using logistic regression or gradient boosting.

## Hard Filters Before Scoring

This is critical. The agent should filter before it scores.

Suggested hard filters for the first version:

- Accredited and active institution
- Segment matches the requested segment exactly
- Sufficient size and complexity for ERP adoption
- At least 2 strong module use cases
- No confirmed full replacement completed in last 12-24 months
- Country is commercially serviceable by Mastersoft directly or via partner

For the higher-ed model, a practical initial filter is:

- `3,000 to 30,000 students`
- `Private / autonomous / independent institution first`
- `Multi-campus preferred`
- `English operating environment preferred`

These thresholds should be adjusted once you compare against real Mastersoft wins.

## What Factors Actually Predict Purchase

The best predictors are not generic brand prestige. They are change signals.

The strongest predictors usually are:

1. Procurement activity
2. ERP / student systems hiring
3. Strategic transformation language from leadership
4. Growth or operational complexity
5. Accreditation and reporting pressure
6. Admissions growth pressure
7. Multi-campus or multi-entity operations
8. Financial capacity plus cost sensitivity
9. Dissatisfaction with current stack
10. Procurement and implementation feasibility for Mastersoft

## Data Sourcing Strategy

Use a four-layer sourcing model.

### Layer 1: Official Registry and Institution Universe

Use these to define the target list and basic profile.

Examples:

- United States:
  - College Scorecard API
  - IPEDS Data Center
- Australia:
  - TEQSA National Register
- England:
  - Office for Students Register
- For every new country:
  - Ministry of Education provider list
  - National accreditation body
  - Official higher-ed regulator

What to extract:

- Institution name
- Website
- Ownership type
- Accreditation / registration status
- City / state / country
- Institution type
- Student volume if available
- Campus count if available

### Layer 2: Intent and Procurement Signals

Use these to identify institutions that are actually entering a buying cycle.

Examples:

- National procurement portals
- Institution procurement pages
- Tender APIs where available
- Board papers and procurement committee papers

Useful official examples:

- UK Find a Tender
- UK Find a Tender API / OCDS data
- Local public procurement portals in target countries

What to extract:

- RFP / RFI / tender title
- Notice date
- Deadline
- Contract value if available
- Modules mentioned
- Contract duration
- Whether the procurement is early-stage or final-stage

### Layer 3: Institutional Pain and Strategic Triggers

Use institution-owned sources.

Examples:

- Annual reports
- Strategic plans
- Accreditation self-study reports
- QA / audit reports
- Press releases
- Campus expansion announcements
- International student growth announcements
- Academic restructuring announcements

What to extract:

- Mentions of modernization
- Student experience gaps
- Manual process issues
- Reporting burden
- Enrollment growth or decline
- New campus or new program launches
- Digital transformation priorities
- Finance or margin pressure

### Layer 4: Execution Signals

These help confirm timing and internal readiness.

Examples:

- Official careers pages
- SmartRecruiters / Workday / Greenhouse pages for the institution
- CIO / registrar / transformation office pages
- Leadership team pages

What to extract:

- ERP program roles
- student systems roles
- data migration roles
- business analyst / change manager / enterprise architect roles
- registrar modernization roles
- IT transformation leadership changes

## Trust Hierarchy for Evidence

Not all evidence should be weighted equally.

Use this hierarchy:

- Tier 1: regulator, ministry, procurement portal, official institution filings
- Tier 2: institution website, annual report, strategic plan, official job posting
- Tier 3: reputable third-party databases
- Tier 4: inferred signals from news, website tech stack, or vendor references

The agent should cite the source tier for each signal.

## Country Source Pack

Before analyzing institutions in a new country, the agent should first build a `Country Source Pack`.

That pack should include:

- Official institution registry
- Official procurement source
- Accreditation body
- Public financial filing source if available
- Common official job-posting source
- Data privacy / hosting constraints
- Foreign vendor eligibility constraints
- Language requirements
- Local implementation partner availability

Without this pack, the agent will produce weak rankings.

## Recommended Agent Workflow

### Step 0: Segment Selection

Input:

- Country
- Segment
- Optional size band
- Optional ownership filter

Example:

- `Country = Australia`
- `Segment = private higher education institutions`
- `Student band = 3,000-20,000`

### Step 1: Build the Institution Universe

Pull all accredited institutions in the selected country and segment.

Output:

- Clean master list of candidate institutions

### Step 2: Apply Hard Filters

Remove:

- Tiny institutions
- Inactive institutions
- Institutions with obvious no-fit
- Institutions with recent fresh ERP replacement

### Step 3: Collect Evidence

For each surviving institution, collect:

- procurement signals
- strategy signals
- financial signals
- hiring signals
- expansion signals
- current stack or incumbent clues

### Step 4: Extract Structured Signals

Convert raw evidence into normalized fields such as:

- `has_recent_tender`
- `has_erp_transformation_role`
- `mentions_student_system_modernization`
- `is_multi_campus`
- `international_student_growth_signal`
- `accreditation_complexity_signal`
- `recent_incumbent_lockin`

### Step 5: Score

Compute:

- Need / Timing Score
- Mastersoft Fit Score
- Win Feasibility Score
- Final Rank Score
- Probability Band

### Step 6: Evidence Validation

Before final ranking:

- discard stale sources older than your threshold unless structural
- penalize conflicting evidence
- require at least 3 independent signals for any top-5 recommendation

### Step 7: Output Top 5

Each result should include:

- Institution name
- Rank score
- Probability band
- Why now
- Why Mastersoft fit is strong
- Top evidence with links
- Key decision-maker titles to approach
- Recommended commercial motion

## Output Schema

Use a structured output like this:

```json
{
  "country": "Australia",
  "segment": "private higher education institutions",
  "generated_at": "2026-04-14",
  "top_targets": [
    {
      "institution_name": "Example University",
      "website": "https://example.edu",
      "rank_score": 82,
      "probability_band": "Very high",
      "need_timing_score": 88,
      "mastersoft_fit_score": 76,
      "win_feasibility_score": 78,
      "why_now": [
        "Recent ERP transformation leadership hiring",
        "New campus expansion announced",
        "Admissions modernization mentioned in strategy report"
      ],
      "why_mastersoft": [
        "Strong need for admissions + SIS + finance integration",
        "Mid-market complexity with cost sensitivity",
        "Multi-campus operations"
      ],
      "decision_maker_titles": [
        "Vice Chancellor / President",
        "Registrar",
        "Chief Information Officer",
        "Chief Financial Officer",
        "Director of Admissions"
      ],
      "evidence": [
        {
          "signal_type": "job_posting",
          "source_tier": 2,
          "source_url": "https://...",
          "date": "2026-02-10"
        }
      ],
      "recommended_motion": "Direct outreach plus local implementation partner"
    }
  ]
}
```

## Recommended Weight Calibration Approach

Start with expert weights. Then improve them with data.

### Phase 1: Expert-weighted model

Use the weights in this document.

### Phase 2: CRM-informed tuning

Once you have enough data from real opportunities, use:

- lead created date
- segment
- country
- deal stage progression
- lost reason
- won / lost outcome
- time to close
- competitor involved

Then learn:

- which signals really predict progression
- which segments close faster
- where Mastersoft gets shortlisted but loses
- where procurement barriers kill deals

### Phase 3: Probability calibration

Turn the score into actual purchase probability bands using historical outcomes.

## What Not To Do

- Do not rank by rankings, prestige, or student count alone
- Do not mix schools and universities in one scoring model
- Do not trust one weak news article as a buying signal
- Do not output fake precision like `63.7%` without training data
- Do not ignore procurement feasibility and local implementation constraints
- Do not recommend institutions with recent major ERP replacement unless the opportunity is modular

## Best Initial Markets for the Agent

For the first working version, prefer markets where:

- institution data is public
- procurement data is visible
- English is widely used
- private or autonomous institutions exist
- partner-led implementation is feasible

That usually makes the first version much easier in:

- Australia
- United Kingdom
- parts of Southeast Asia
- parts of Africa
- Middle East private higher-ed pockets

Final market prioritization should depend on Mastersoft's actual implementation readiness, compliance posture, and channel strategy.

## Practical Build Roadmap

### MVP

- One segment only: private higher-ed
- One country only
- 100-300 institutions max
- Manual validation of top 20 outputs
- No exact probabilities yet

### Version 2

- Add procurement API ingestion
- Add job-posting ingestion
- Add country source packs
- Add CRM feedback loop

### Version 3

- Train probability model on real opportunity outcomes
- Add segment-specific models
- Add recommended outreach angle per institution
- Add contact discovery and account-plan generation

## My Strong Recommendation

If the goal is the "perfect" agent, the first design decision should be:

`Predict purchase propensity for one segment at a time, using country-specific source packs and a Mastersoft-specific fit model.`

That is the difference between a useful agent and a generic lead list.

## Current Public Positioning References

Mastersoft public site currently emphasizes:

- Student Information System
- Learning Management System
- Application Lead Management
- Outcome-Based Education
- Finance, HR, payroll, procurement, library, hostel, and campus administration

This implies the best early international targets are institutions with:

- admissions growth pressure
- academic complexity
- accreditation / outcome reporting needs
- multi-campus administration burden
- preference for integrated suites over many fragmented tools

## Official Source References

- Mastersoft official website: https://www.mastersoft.ai/
- U.S. College Scorecard API: https://collegescorecard.ed.gov/data/api/
- IPEDS Data Center: https://nces.ed.gov/ipeds/datacenter/cds.aspx
- Australia TEQSA National Register: https://www.teqsa.gov.au/national-register
- Australia international student monthly summary: https://www.education.gov.au/international-education-data-and-research/resources/international-student-monthly-summary
- England Office for Students registration guidance and register entry point: https://www.officeforstudents.org.uk/for-providers/registering-with-the-ofs/registration-with-the-ofs-a-guide/which-providers-register/
- UK Find a Tender: https://www.find-tender.service.gov.uk/Search
- UK Find a Tender data and API documentation: https://www.find-tender.service.gov.uk/Developer/Documentation
- Example public signal of higher-ed ERP transformation hiring: https://jobs.smartrecruiters.com/GriffithUniversity/744000110048179-director-enterprise-resource-planning-erp-program-


