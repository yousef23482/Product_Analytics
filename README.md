# 📊 Product Feature Adoption & User Engagement Analytics

An end-to-end Product Analytics project built with **SQLite**, **Python (Pandas)**, and **Matplotlib**. This project models a relational B2B SaaS product telemetry database (`users`, `features`, `feature_events`), measures feature adoption and repeat usage habits, evaluates the relationship between core feature stickiness and churn, and examines engagement across subscription tiers, company sizes, and post-signup lifecycle windows.

---

## 🎯 Business Problem & Objective
Product and growth teams often track top-line signups without visibility into what users actually do inside the application. High signup volume fails to drive sustainable revenue if users ignore key retention features, try capabilities once without forming habits, or underutilize higher-tier functionality.

**Key Objectives:**
1. Design a clean 3-table relational schema (`users`, `features`, `feature_events`) with strict chronological integrity (`event_timestamp >= signup_date`).
2. Quantify reach (`adoption_rate_pct`) vs. habit depth (`avg_events_per_adopter`) across 7 product features.
3. Measure the impact of core stickiness feature adoption on customer churn.
4. Compare adoption and engagement across subscription plan tiers (`Starter`, `Growth`, `Enterprise`), company sizes (`SMB`, `Mid-Market`, `Enterprise`), and post-signup lifecycle windows.

---

## 🗄️ Data Architecture & Hygiene
* **`users` (600 rows):** Account signup date (`signup_date`), subscription tier (`plan_tier`), company segment (`company_size`), and churn outcome (`is_churned`).
* **`features` (7 rows):** Product capability catalog (`feature_name`, `feature_category`) and retention classification (`is_core_stickiness_driver`).
* **`feature_events` (10,833 rows):** Granular usage logs linking `user_id` and `feature_id` with `event_timestamp` and `session_duration_sec`.
* **Integrity Verification:** Validated `0` pre-signup event anomalies (`date(event_timestamp) < date(signup_date)`) before running analytical queries.

---

## 📈 Key Findings & Visual Insights

### 1. Feature Adoption & Repeat Usage Habits
* **Primary Habit Builders:** `Automated Reports` (**91.5%** adoption, **5.0** events/adopter) and `Team Workspaces` (**89.2%** adoption, **4.5** events/adopter) lead both reach and repeat engagement, averaging ~7.7–7.9 minutes per session.
* **Strong Integration Usage:** `API Integrations` achieves **85.8%** adoption with **3.6** events per adopter.
* **Core Retention Opportunity (`Workflow Rules`):** Although flagged as a core stickiness driver (`core_driver = 1`), `Workflow Rules` shows only **65.3%** adoption and **2.1** events per adopter—representing the largest onboarding opportunity among core features.
* **Occasional / Compliance Utilities:** `CSV Bulk Export` (**75.3%**, **2.6** events/adopter) and `Audit Logs` (**53.7%**, **1.6** events/adopter) behave as periodic utility tools rather than daily workflows.

| Feature Name | Category | Core Driver | Unique Adopters | Adoption Rate (%) | Total Events | Avg Events / Adopter | Avg Session (Mins) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Automated Reports** | Reporting | Yes | 549 | 91.5% | 2,727 | 5.0 | 7.9 |
| **Team Workspaces** | Collaboration | Yes | 535 | 89.2% | 2,395 | 4.5 | 7.7 |
| **API Integrations** | Automation | Yes | 515 | 85.8% | 1,867 | 3.6 | 7.7 |
| **Custom Dashboards** | Reporting | No | 471 | 78.5% | 1,345 | 2.9 | 7.6 |
| **CSV Bulk Export** | Core Workflow | No | 452 | 75.3% | 1,156 | 2.6 | 7.6 |
| **Workflow Rules** | Automation | Yes | 392 | 65.3% | 813 | 2.1 | 7.6 |
| **Audit Logs** | Core Workflow | No | 322 | 53.7% | 530 | 1.6 | 7.5 |

![Feature Adoption Rate Across Product](feature_adoption.png)

---

### 2. Core Feature Stickiness vs. Churn Impact
* **Retention & Activity Gap:** Users who adopted at least one core stickiness feature (`n = 595`) exhibited a **13.8% churn rate** and averaged **18.2 total events**, whereas non-core adopters (`n = 5`) had an **80.0% churn rate** and averaged **2.0 events**.
* **Analytical Note on Sample Size:** Because the non-core segment represents a small sample (`n = 5`), the `80.0%` figure serves as a directional signal of low-engagement churn risk rather than a large-sample benchmark.

![Churn Rate by Core Feature Adoption](stickiness_churn.png)

---

### 3. Feature Adoption by Subscription Plan Tier
* **Consistent Core Usage Across Tiers:** `Automated Reports` (89.8%–92.4%), `Team Workspaces` (88.2%–90.5%), and `API Integrations` (85.5%–86.4%) remain high across `Starter`, `Growth`, and `Enterprise`.
* **Cross-Tier Automation Gap:** `Workflow Rules` underperforms across every tier—including `Enterprise` (**61.9%**) and `Growth` (**68.6%**)—indicating a product discovery and setup opportunity across the entire customer base.
* **Governance Adoption:** `Audit Logs` adoption rises from **49.6%** in `Starter` to **56.8%** in both `Growth` and `Enterprise`, reflecting greater compliance needs in larger organizations.

| Feature Name | Starter (%) | Growth (%) | Enterprise (%) |
| :--- | :---: | :---: | :---: |
| **Automated Reports** | 92.4% | 91.4% | 89.8% |
| **Team Workspaces** | 88.2% | 90.5% | 89.0% |
| **API Integrations** | 85.5% | 85.9% | 86.4% |
| **CSV Bulk Export** | 75.6% | 74.5% | 76.3% |
| **Custom Dashboards** | 77.9% | 81.4% | 74.6% |
| **Workflow Rules** | 64.1% | 68.6% | 61.9% |
| **Audit Logs** | 49.6% | 56.8% | 56.8% |

![Feature Adoption Rate by Subscription Plan Tier](tier_adoption.png)

---

### 4. Company Size & Post-Signup Lifecycle Engagement
* **Segment Engagement Depth:** Per-user event aggregation across `SMB`, `Mid-Market`, and `Enterprise` accounts evaluates whether organizational size shifts engagement depth or churn exposure.

![Engagement and Churn by Company Size](company_size_engagement.png)

* **Post-Signup Lifecycle Distribution:** Grouping all 10,833 events into four post-signup windows (`Days 0–7`, `Days 8–30`, `Days 31–60`, `Days 61–90`) tracks event volume and active user participation from initial onboarding through Month 3.

![Feature Events Across Post-Signup Lifecycle Windows](lifecycle_engagement.png)

---

## 💡 Product Recommendations
1. **Launch Guided Onboarding for `Workflow Rules`:** Add pre-built automation templates during Week 1 onboarding and in-app triggers after a user creates their first `Automated Report` to lift adoption from 65.3% toward the 85%+ core benchmark.
2. **Trigger Early Low-Engagement Alerts:** Flag accounts with fewer than 3 feature events or zero core-driver interactions in their first 14 days for automated onboarding nudges or customer success outreach.
3. **Package Governance & Reporting for Expansion:** Highlight `Audit Logs` and `Custom Dashboards` during `Starter`-to-`Growth` upgrade prompts where multi-user collaboration and compliance visibility become critical.

---

## 🛠️ Tech Stack & Repository Structure
* **Tech Stack:** `SQLite3`, `Python`, `Pandas`, `NumPy`, `Matplotlib`

```text
├── product_analytics.db          # Relational SQLite database (users, features, feature_events)
├── product_adoption.ipynb        # End-to-end SQL & Python analysis and visualization notebook
├── feature_adoption.png          # Feature adoption rate chart (core vs. secondary drivers)
├── stickiness_churn.png          # Churn rate comparison by core feature adoption
├── tier_adoption.png             # Grouped adoption comparison across plan tiers
├── company_size_engagement.png   # Engagement and churn breakdown by company size
├── lifecycle_engagement.png      # Event volume across post-signup lifecycle windows
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation
