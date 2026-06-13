**📊 AstroSage Call Center — Performance Analysis & ₹1 Crore Investment Strategy**
A data-driven business case study analyzing 28,000+ call center records to optimize operations, reduce inefficiencies, and allocate a ₹1 Crore investment with measurable ROI targets.

Prepared by: Subhrajyoti Guha
Dataset Period: December 2023 – January 2024
Tools Used: Microsoft Excel (Advanced), Pivot Tables, Charts, Dashboard

**🧭 Business Problem I Was Solving**
AstroSage, an astrology-based consultation platform, received a ₹1 Crore investment and needed a clear answer to a complex question:

Where exactly should this money go — and why?

The challenge wasn't just number-crunching. It was translating raw operational data into a boardroom-ready investment thesis — one that justifies every rupee with evidence, not assumptions.

My job was to think like a business owner, not just an analyst.

**💡 My Business Thinking on Data**
Before touching a single formula, I asked myself the questions a CFO or COO would ask:

What is actually bleeding revenue right now?
Which investment will compound returns — not just fix symptoms?
Where is the workforce risk hiding?
What does the customer's behavior tell us that the metrics don't?
This framing shaped every analytical decision I made.

**🔍 Analytical Approach & Problem-Solving Style**
**Step 1 — Data Audit Before Data Analysis**
I didn't trust the raw data immediately. My first move was a structured data cleaning process:

Copied raw data to a dedicated CLEANED DATA sheet to preserve the original
Split createdAT into separate Date, Month, Year, Time, and Hour columns — enabling time-series analysis that the raw format couldn't support
Applied IF(ISBLANK()) logic to handle missing values across call and chat fields — no deletion, no distortion
Engineered three new behavioral columns: repeated_User, repeated_Calls, repeated_Chats using COUNTIF and COUNTIFS — these became the foundation of customer loyalty analysis
Standardized guru names with PROPER(TRIM()) to eliminate duplicates from inconsistent formatting
Removed true duplicates and applied table formatting for reliable pivot performance
Why this matters: Dirty data produces confident-sounding wrong answers. I treated cleaning as a strategic investment, not a chore.

**Step 2 — Decomposing the Business into Measurable Units**
I identified 11 analytical objectives across the dataset, organized into business domains:

   Domain	                                  What I Measured
Demand Forecasting         	Daily call volume trends, peak/low days, monthly seasonality
Workforce Efficiency	      Agent utilization, calls per agent per day, burnout risk
Revenue Attribution	        Revenue by consultation type (Call vs Chat vs Public Live)
Customer Behavior	          Repeat user rate, channel preference, engagement drop-off
Service Quality	            Rating distribution, satisfaction drivers, refund triggers
Operational Health	        Call completion rate, drop rate, call status breakdown
Platform Strategy	          Gurucool vs App vs Dashboard traffic and revenue split

**Step 3 — Finding the Insights That Changed the Strategy**
Rather than reporting everything, I filtered for the insights that changed the decision:

🔴 The Real Problem Isn't Agents — It's Routing

The 59.6% call drop rate initially looks like a staffing problem. But when I cross-referenced call status breakdown with hourly traffic data, the pattern was clear: peak demand hits at 8 AM (~660 calls) while agent scheduling was not calibrated to this window. The problem is structural, not headcount-based. This shifted my investment recommendation away from bulk hiring and toward smart routing infrastructure.

🔴 High Effort ≠ High Output (Burnout Risk Hidden in the Data)

Astro Salini handled 2,736+ minutes of call time — the highest in the dataset — yet held only a 3.4 rating. This is a classic overutilization signal. I flagged this as both a quality risk (fatigued astrologers underperform) and a business continuity risk (single-point dependency). Recommendation: load-based routing with utilization caps.

🟡 Duration Has Zero Correlation with Satisfaction

I ran a CORREL() analysis between userOnCallDuration and rating. Result: -0.0002 — functionally zero. This is a counterintuitive but critical finding: customers don't care how long the call is. They care whether the call connected and whether the astrologer was skilled. This insight redirected training budget toward quality and intake experience, not call length optimization.

🟢 Repeat Users Are the Silent Revenue Engine

51% of users are repeat users. This is a retention moat that was being underutilized — no loyalty campaign, no personalized re-engagement. A repeat user costs near-zero to acquire. Activating this segment is the highest-ROI marketing move available.

🟢 App Generates More Revenue Despite Less Traffic

Gurucool holds 72.16% of platform traffic, but the App generates the highest sales (₹1.25L+). This is a monetization efficiency gap. The App user converts better. The strategic move: improve App features and marketing, while fixing Gurucool's UX (current chat rating: 2.72/5).

**📐 The ₹1 Crore Allocation — My Business Decisions**
Every rupee allocation is backed by a specific data finding:
  **  Investment                                      Bucket	Amount	                            Business Rationale**
🖥️ Technology Upgrade (Routing, CRM, Dashboard)   	₹35L	     Directly attacks the 59.6% drop rate — the #1 revenue leak
🎓 Training & Quality Improvement	                  ₹20L	     72.5% of gurus rated below 4 stars; training has the highest direct impact on rating uplift
🤖 AI & Automation (Chatbot, LLM)	                  ₹15L	    19,514 chat users vs 8,508 call users — chat is the growth channel; automation scales it without proportional cost
👥 Peak Workforce Optimization	                    ₹10L	    Targeted freelance hiring for the 8 AM–4 PM peak window only, not full-time headcount
📣 Marketing & Growth	                              ₹20L	    Retargeting repeat users + influencer campaigns in astrology niche for lowest CAC

Investment philosophy: Fix the operational floor first (routing + training), then scale on a stable base (AI + marketing). Don't market a broken product.

**📈 Expected Business Outcomes**
     Metric	                      Current State	             Target State
Call Drop Rate	                       59.6%	                 Below 45%
Call Completion Rate	                 40.4%	                 Above 60%
Average Rating	                       ~3.5	                   4.0+
Repeat User Engagement	               Passive (51%)	         Active (loyalty campaigns)
Revenue Trend	                         Declining Dec→Jan	     Sustainable growth

**🛠️ Technical Implementation**
Data Engineering (Excel)
Raw Data (28,030 rows × 35 columns)
    ↓
CLEANED DATA sheet
    → IF(ISBLANK()) for null handling
    → PROPER(TRIM()) for text normalization
    → TEXT() functions for date decomposition
    → COUNTIF / COUNTIFS for behavioral columns
    → CORREL() for satisfaction driver analysis
    ↓
PIVOT TABLE sheet
    → 11 structured analytical objectives
    → DAY-over-DAY delta formulas
    → Revenue aggregation by consultation type
    → Agent utilization calculations
    ↓
PIVOT CHART + DASHBOARD
    → Line charts (call volume trends, hourly distribution)
    → Bar charts (monthly rating comparison)
    → Pie charts (platform usage, call status, rating distribution)
    → Interactive slicers for dynamic filtering

**Key Formulas Used**
     Formula	                                                                        Purpose
IF(ISBLANK(data!C2),                                          "USED CALL OPTION", data!C2)	Null handling with business-meaningful default labels
COUNTIF($G$2:$G$28030, G2)	                                   Repeat user identification per user_id
COUNTIFS($H$2:$H$28030,"Call",$G$2:$G$28030,G2)	               Repeat call behavior per user
CORREL(data!AH2:AH28028, data!AI2:AI28028)	                   Call duration vs rating correlation
TEXT(data!P2, "MMMM")	                                         Month extraction for seasonality analysis
HOUR(P4)	                                                     Hour extraction for peak time analysis

**📁 Project Structure**

AstroSage_Analysis/
├── Astrosage_Analysis.xlsx
│   ├── data                  # Raw dataset (28,030 records, 35 attributes)
│   ├── Cleaned_Data          # Engineered dataset with computed columns
│   ├── Pivot_Table           # 11 analytical objectives with supporting pivots
│   ├── Pivot_Chart           # Visual representations of key findings
│   └── DASHBOARD             # Executive summary view with interactive filters
│
└── Astrosage_Analysis.pptx   # Business presentation — strategy & recommendations

**🎯 Key Takeaways — What This Project Demonstrates**
I don't just analyze data — I diagnose business problems. Every finding was framed as a decision, not a description.

I challenge obvious conclusions. The drop rate looked like a hiring problem. The data said it was a routing problem. I followed the data.

I think in ROI, not just metrics. The investment allocation isn't a wish list — it's a prioritized plan where each bucket targets a quantifiable inefficiency.

I protect data integrity before drawing conclusions. The cleaning process wasn't cosmetic — it was the foundation that made every downstream analysis trustworthy.

I find the hidden story. The correlation result of -0.0002 is the kind of insight that only appears when you ask a non-obvious question. That's where the real value lives.

**📬 Connect**
Subhrajyoti Guha
Data Analyst | Business-First Thinking | Excel · SQL · Python · Power BI

Open to opportunities in data analytics, business intelligence, and operations analytics.

This project was completed as part of the Newton School × AstroSage data analysis program

<img width="1839" height="505" alt="Capture" src="https://github.com/user-attachments/assets/da5fd620-ba14-4235-862b-3a0a810b5cd5" />
