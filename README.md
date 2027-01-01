# Hi, I'm Max 👋

**Fourth-year Industrial Engineering and Management student at Ben-Gurion University of the Negev · B.Sc. expected July 2027 · GPA 86.46**

**Meitar honours program** (Faculty of Engineering Sciences): bachelor's and master's in five years, on a research track with a thesis. My thesis is on food security networks.

I'm looking for roles as a **data analyst, business analyst, data engineer or data scientist**.

📫 [maximgluhov@gmail.com](mailto:maximgluhov@gmail.com) · [LinkedIn](https://www.linkedin.com/in/maxgluhov)

**Experience: SAP ERP HR, IDF Manpower Directorate (June 2019 to February 2022).** I maintained a critical SAP module for soldier welfare and benefits, resolved hundreds of system incidents, including ones affecting payroll eligibility, found and fixed the bug behind a recurring error in a grant for lone soldiers, and gathered requirements for an SAP-based HR reporting system.

These are five team course projects where I did most of the work.

| Project | What it shows | Headline result | Main tools |
|---|---|---|---|
| [Food Supply Chain](#food-supply-chain-intelligence) | BI, data warehouse, statistics | 88.4% of delivered food is imported (simulated data) | Power BI, DAX, Python |
| [SocksRock](#socksrock) | SQL and database design | Pairs sold up 56% in 2024, Vintage +104% (made-up data) | SQL Server, T-SQL, Power BI |
| [Passenger Satisfaction](#airline-passenger-satisfaction) | Machine learning | F1 0.883 on held-out data | Python, scikit-learn |
| [Queuechella](#queuechella) | Simulation and decision-making | About 42% more visitors admitted | Python, NumPy, SciPy |
| [Studio Positive](#studio-positive) | Business and systems analysis | Studio changed how it collects leads | BPMN, UML |

**Also:** Python (pandas, statsmodels), Excel and Power Pivot, star-schema and ERD modelling, ETL, hypothesis testing, Git, pytest.

---

## Food Supply Chain Intelligence

**Where does a country's food come from, and how much room do local producers have to make more of it?**

I built a star-schema warehouse, a Python ETL with data-quality checks, a five-page Power BI report and three statistical tests. The operational data is simulated.

- **Recommendation:** use idle local capacity before adding import sources. Israeli producers use 39.3% of theirs (42.7% across all producers, against an 85% target)
- A classic ANOVA missed a difference in transport-cost share between transport modes for meat (p = 0.66); Welch and Kruskal-Wallis found it (p < 0.001)
- The ETL fixed size classes that marked all 233 producers small, zero-capacity records and a fact-to-fact join

<a href="https://github.com/MaxGluhov26/business-intelligence-project"><img src="assets/food-supply-dashboard.png" width="100%" alt="Power BI executive overview: import dependency, capacity utilization and imported tonnage, with utilization by product category and imports by source country"></a>

[**Open the project →**](https://github.com/MaxGluhov26/business-intelligence-project)

## SocksRock

**A database for a custom-sock shop, and the analysis of what sells.**

I designed the ERD and built it in SQL Server with constraints, triggers, stored procedures, analytical queries and a two-page Power BI report. The data is made up: 10 years, 200 customers, 6,890 orders and about 20,000 cart lines.

- Pairs sold grew about 56% in 2024. Vintage designs grew fastest, at 104%
- Orders keep their own prices and coupon, so later price changes don't rewrite past revenue
- Coupon orders show no consistent basket-size effect: bigger in three years, smaller in three

<a href="https://github.com/MaxGluhov26/database-design-sql-project"><img src="assets/socksrock-dashboard.png" width="100%" alt="Power BI executive dashboard: revenue, orders and average order value, with revenue and pairs sold by year"></a>

[**Open the project →**](https://github.com/MaxGluhov26/database-design-sql-project)

## Airline Passenger Satisfaction

**Who is satisfied, and can we predict it?**

I ran hypothesis tests and clustering on a 9,000-passenger survey, then built an ensemble of a decision tree and a neural network.

- F1 of 0.883 and ROC-AUC of 0.963 on 1,800 held-out passengers (always guessing one answer scores at best 0.61 F1)
- Only 16% of personal travellers are satisfied even in the top quarter of service ratings, against 96% of loyal business travellers
- **So what:** judge service segment by segment, and trial a Wi-Fi upgrade, since Wi-Fi is the service rating that matters most to the model

<a href="https://github.com/MaxGluhov26/machine-learning-project"><img src="assets/passenger-satisfaction.png" width="80%" alt="Share of satisfied passengers by average service rating, for business and personal travellers"></a>

[**Open the project →**](https://github.com/MaxGluhov26/machine-learning-project)

## Queuechella

**A festival has 1,000,000 NIS for improvements. Where does it break, and what should it buy?**

I wrote a discrete-event simulation engine from scratch in Python for both festival days. The entrance is the bottleneck.

- **Answer:** buy automatic ticket gates, a marketing campaign and welcome gift bags
- In the simulation, turned-away visitors drop from about 530 to 0, admissions rise about 42% and income about 36%
- Screened all 42 affordable plans and picked from the best five with Rinott's procedure; the body-art queue still gets worse

<a href="https://github.com/MaxGluhov26/simulation-project"><img src="assets/festival-gate-queue.png" width="80%" alt="People waiting at the festival entrance, today and with the recommended plan"></a>

[**Open the project →**](https://github.com/MaxGluhov26/simulation-project)

## Studio Positive

**A busy university gym was losing time between its tools. Where, and what system would fix it?**

The business analysis showcase: manager interviews and staff and customer surveys, eleven problems split into cause and effect, BPMN process models, UML diagrams and wireframes.

- One failure: sales leads are retyped by hand from Monday.com into the membership app, then left stale. Receptionists rated handling new leads 2.86 out of 5
- **Proposal:** create the lead card automatically, detect the purchase and update its status
- **What changed:** because of the project, the studio changed how it collects leads. It now uses a dedicated platform with automatic WhatsApp replies
- 42 functional and 5 non-functional requirements, each functional one traced to a use case or process

<a href="https://github.com/MaxGluhov26/information-systems-analysis-design"><img src="assets/studio-lead-handoff.svg" width="80%" alt="Lead handling today, retyped by hand, against the proposed automatic flow"></a>

[**Open the project →**](https://github.com/MaxGluhov26/information-systems-analysis-design)
