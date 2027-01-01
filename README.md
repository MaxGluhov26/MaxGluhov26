# Hi, I'm Max 👋

I like taking messy data, building a clean model for it, and turning the results into a decision someone can act on. Most of my work is in SQL, Python and Power BI, with some simulation and machine learning on the side.

I'm looking for roles as a **data analyst, business analyst, data engineer or data scientist**.

📫 [maximgluhov@gmail.com](mailto:maximgluhov@gmail.com) · [LinkedIn](https://www.linkedin.com/in/maxgluhov)

---

## Featured projects

Five course projects from Ben-Gurion University of the Negev. They were team projects, and the project pages say what my part was.

### 1. [Food Supply Chain Intelligence](https://github.com/MaxGluhov26/business-intelligence-project) · *Business Intelligence*

**Where does a country's food come from, and how much room do local producers have to make more of it?**

A star-schema warehouse, a Python ETL with data-quality checks, a five-page Power BI report and three statistical tests. The operational data is simulated.

- 88.4% of delivered food is imported, while Israeli producers use 39.3% of their capacity
- A classic ANOVA found no cost difference between transport modes for meat (p = 0.66). Its assumptions didn't hold, and Welch's ANOVA and Kruskal-Wallis both found one (p < 0.001)
- The ETL fixed every producer being classed as small, zero-capacity records and a fact-to-fact join

**Tools:** Power BI (PBIP, DAX) · Python (pandas, statsmodels, SciPy) · Excel and Power Pivot

<a href="https://github.com/MaxGluhov26/business-intelligence-project"><img src="assets/food-supply-dashboard.png" width="80%" alt="Power BI executive overview of import dependency, capacity utilization and landed cost"></a>

### 2. [Queuechella](https://github.com/MaxGluhov26/simulation-project) · *Simulation*

**Where does a music festival break, and which fix is worth the money?**

A discrete-event simulation of a two-day festival. The entrance is the bottleneck, and the plan I picked from 42 affordable combinations admits about 42% more visitors in the simulation.

- Screened all 42 plans on the same simulated weekends, then used Rinott's procedure to choose among the best five
- Turned-away visitors drop from about 530 to 0, and income rises about 36%
- The plan doesn't fix everything: more groups give up at the body-art tent

**Tools:** Python (NumPy, pandas, SciPy) · pytest · input modelling and goodness-of-fit tests

<a href="https://github.com/MaxGluhov26/simulation-project"><img src="assets/festival-gate-queue.png" width="80%" alt="People waiting at the festival entrance, today and with the recommended plan"></a>

### 3. [Airline Passenger Satisfaction](https://github.com/MaxGluhov26/machine-learning-project) · *Machine Learning*

**Who is satisfied, and can we predict it?**

Analysis and hypothesis tests on a 9,000-passenger survey, passenger segments from clustering, and an ensemble of a decision tree and a neural network that reaches an F1 of 0.88 on held-out data.

- Only 16% of personal travellers are satisfied even in the top quarter of service ratings, against 96% of loyal business travellers
- In-flight Wi-Fi is the most important service rating in the final model
- 0.883 F1 and 0.963 ROC-AUC on 1,800 held-out passengers

**Tools:** Python (scikit-learn, pandas, SciPy) · cross-validation · clustering · threshold tuning

<a href="https://github.com/MaxGluhov26/machine-learning-project"><img src="assets/passenger-satisfaction.png" width="80%" alt="Share of satisfied passengers by average service rating, for business and personal travellers"></a>

### 4. [Studio Positive](https://github.com/MaxGluhov26/information-systems-analysis-design) · *Information Systems Analysis and Design*

**A busy university gym was losing time between its tools. Where, and what system would fix it?**

Manager interviews and staff and customer surveys, eleven business problems split into cause and effect, BPMN process models, UML diagrams, traced requirements and wireframes.

- Traced a concrete failure: sales leads typed by hand from one tool into another, then left stale
- 42 functional and 5 non-functional requirements, each functional one traced to a use case or process

**Tools:** BPMN 2.0 · UML · PlantUML · requirements elicitation · root-cause analysis

### 5. [SocksRock](https://github.com/MaxGluhov26/database-design-sql-project) · *Databases*

**A database for a custom-sock shop, and the analysis of what sells.**

ERD and normalised design, a SQL Server build with constraints, a trigger and stored procedures, analytical queries and a two-page Power BI report. The data is made up.

- Queries answer business questions, such as which designs grew fastest and who the best coupon customers are
- Orders keep their own prices and coupon, so later price changes don't rewrite past revenue
- Data-quality checks cover the rules that span several tables

**Tools:** SQL Server 2022 (T-SQL) · Power BI (PBIP, DAX) · Python · Graphviz

---

## Skills at a glance

| Area | What I use |
|---|---|
| **Languages** | SQL (T-SQL), Python, DAX |
| **Data and analytics** | pandas, NumPy, SciPy, statsmodels, scikit-learn |
| **BI and reporting** | Power BI (PBIP, DAX), Excel and Power Pivot, KPI and dashboard design |
| **Modelling** | Star schema, ERD and normalisation, BPMN and UML |
| **Data engineering** | ETL pipelines, data-quality checks, relational constraints, stored procedures |
| **Statistics and simulation** | Hypothesis testing, goodness-of-fit, discrete-event simulation, ranking and selection |
