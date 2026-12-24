# Gabriela Medrano T 👋

### Turning data into clearer decisions for policy, communities, and the environment

Hello! I'm Gabriela, a fisheries engineer and former business intelligence analyst now pursuing an [M.S. in Computational Analysis and Public Policy](https://capp.uchicago.edu/) at the University of Chicago (expected June 2027).

🌐 [gmedranotorres.github.io](https://gmedranotorres.github.io) · [LinkedIn](https://www.linkedin.com/in/gabrielam1995/) · gmedranotorres@uchicago.edu

I enjoy working through the entire life of a data project: understanding the problem, organizing imperfect information, choosing an appropriate method, and presenting the result in a form that people can actually use.

> My favorite projects begin with a messy, real-world question and end with a useful, understandable tool.

---

## Featured projects

| Project | What it does | Built with |
| --- | --- | --- |
| [**Vigilancia**](https://github.com/gmedranotorres/vigilancia-chicago) · [live](https://vigilancia-chicago.streamlit.app) | Compares EPA inspections, penalties, and follow-through in Chicago's environmental justice neighborhoods and the rest of the city | Python, Polars, Streamlit, pydeck, EPA data |
| [**Patrocinio**](https://github.com/gmedranotorres/patrocinio) · [live](https://projectdbspatrociniov2.vercel.app) | Shows which Chicago employers file visas for data roles, and which of them are hiring now | Next.js, TypeScript, Supabase, Python |
| [**State Housing Reform Simulator**](https://github.com/gmedranotorres/housing-reform-simulator) · [live](https://wisconsin-housing-reform.streamlit.app/) | Estimates how many more homes a state gets from ADUs, no parking minimums, or lower fees, with a range for each | Python, Streamlit, Census data |
| [**COFI Community Outreach Dashboard**](https://github.com/gmedranotorres/cofi-dashboard) · [live](https://gmedranotorres.github.io/cofi-dashboard/) | Maps a nonprofit's door-knocking and outreach across Chicago neighborhoods, updated from field reports | JavaScript, Leaflet, Google Apps Script |
| [**WTI Oil Direction Classifier**](https://github.com/gmedranotorres/crude-classifiers) | Predicts whether crude oil prices rise the next day from market data and news coverage, comparing six models (team project) | Python, scikit-learn, XGBoost, PyTorch |
| [**MortgageMatch**](https://github.com/gmedranotorres/mortgagematch) · [live](https://mortgagematch.onrender.com) | Dashboard of mortgage approvals and denials across Illinois counties, lenders, and incomes | Python, pandas, Dash, Altair |
| [**Estaciones**](https://github.com/gmedranotorres/estaciones) · [live](https://projectdbs-a5-live-data-system.vercel.app) | Follows Divvy bike stations live, without refreshing | Next.js, Supabase, cron worker |

---

## More projects

### Also in 2026

- **Invenergy transformer data pipeline** (UChicago Data Science Clinic, client project): a Python pipeline that extracts data from power-transformer PDF reports, such as nameplates, oil and dissolved-gas lab reports, and electrical field tests, and loads it into structured database tables for a renewable-energy company
- **[Predicting next-day WTI crude oil direction](https://github.com/gmedranotorres/crude-classifiers)** (team project, Machine Learning for Public Policy): a classification dataset combining market and macro-financial variables with GDELT oil-news coverage, comparing regularized logistic regression, random forests, XGBoost, and a neural network on a time-ordered split

### More from Design, Build, Ship

Other projects from the same course:

- [**Estaciones**](https://github.com/gmedranotorres/estaciones): a [live Divvy station tracker](https://projectdbs-a5-live-data-system.vercel.app) that updates only the stations that changed
- [**Seguimiento**](https://github.com/gmedranotorres/seguimiento): a [job-application tracker](https://seguimiento-omega-one.vercel.app) built around a weekly follow-up check-in, with sign-in and job search
- [**Hyde Park Study Spots**](https://github.com/gmedranotorres/hyde-park-study-spots): a [study-spot guide](https://hyde-park-study-spots.vercel.app) for UChicago students, built on three mood boards and my own design system
- [**Landing page prototypes**](https://github.com/gmedranotorres/landing-page-prototypes): [twenty-five versions](https://gmedranotorres.github.io/landing-page-prototypes/) of my landing page, from wide exploration to one final design

---

## Methods and technology

| Area | Tools and methods |
| --- | --- |
| Analysis and modeling | Python, R, SAS, Stata, pandas, Polars, NumPy, scikit-learn, statsmodels, XGBoost |
| Data management | SQL, SSMS, PostgreSQL, Supabase, DuckDB, SQLite, ETL workflows |
| Web apps and dashboards | Dash, Streamlit, Next.js, TypeScript, JavaScript, Leaflet, Altair, pydeck |
| Visualization and mapping | Power BI, DAX, Excel, GeoJSON, ArcGIS, QGIS |
| Search and retrieval | Elasticsearch, ChromaDB |
| Development | Git, GitHub, GitHub Pages, Vercel, Google Apps Script, Flask |
| Policy research | Causal inference, program evaluation, econometrics, geospatial analysis |

---

## More about me and my work

<details>
<summary><b>Projects with a practical purpose: what I built and how</b></summary>

### Vigilancia: environmental enforcement in Chicago's neighborhoods

When an environmental violation is found at a Chicago facility, what happens next, and does it depend on the neighborhood? [Vigilancia](https://vigilancia-chicago.streamlit.app) ([code](https://github.com/gmedranotorres/vigilancia-chicago)) follows U.S. EPA and Illinois EPA records for air, water, and hazardous waste facilities since 2010, and compares the city's environmental justice (EJ) neighborhoods with the rest of the city.

- Combined about 8 GB of EPA enforcement records, including a 16.8 GB water discharge file filtered down to Chicago, with the city's 2023 EJ Index, Census tracts, and 2020 population
- Facilities in EJ neighborhoods are inspected about twice as often (22% against 12%), and violators there are more likely to pay a penalty (35% against 20%)
- Found the exception in water: 8 of 13 EJ permits with violations got no recorded response within a year, against 1 of 22 elsewhere, mostly industrial sites on the Southeast Side
- Checked state records to rule out missing data, and caught and fixed my own errors along the way, such as misplaced water permits and penalties recorded twice
- Built a map app where anyone can explore tracts and facilities, with 95% ranges on every comparison

### Patrocinio: which Chicago employers sponsor visas for data jobs

International students searching for US jobs can't easily tell which ones are open to them. [Patrocinio](https://projectdbspatrociniov2.vercel.app) ([code](https://github.com/gmedranotorres/patrocinio)) combines U.S. Department of Labor visa filings with live job boards to show which Chicago employers have filed for visas for data roles, and which of those employers are hiring now.

- Reduced 2.4 million federal filing records (four Excel files, 420 MB) to the 10,385 Chicago filings and grouped them by employer
- Wrote rules that sort job titles into five data role families, tested on real titles, so "Collections Analyst" no longer counts as a data job
- Matched employers to their job boards on Greenhouse, Lever, and Ashby, with a name check that rejected 38 of 81 wrong guesses
- A daily job rechecks every board, so saved jobs are marked "No longer posted" when they close
- Users sign in to save jobs and track their applications; tested with four people before planning version 2

### State Housing Reform Simulator

Built with team CAPPies Girls for the Housing Data and Technology Innovation Challenge. [The simulator](https://github.com/gmedranotorres/housing-reform-simulator) estimates how many more homes a state would get over five years if it legalized accessory dwelling units, dropped parking minimums, or cut development fees in half.

- Works for any U.S. state using only national Census data, with Wisconsin as the showcase
- Gives a best estimate and a likely range for each reform, from 2,000 simulations, and shows which assumptions matter most
- Keeps every assumption, with low, central, and high values and sources, in one file that users can change from the app
- 40 automated tests, including hand-calculated checks

### Mapping outreach across Chicago neighborhoods

During my internship with [Community Organizing and Family Issues (COFI)](https://cofionline.org/), I built a [neighborhood-level dashboard](https://gmedranotorres.github.io/cofi-dashboard/) for the organization's outreach data.

- Connected a Google Form and Sheet to the dashboard through Google Apps Script, so new field reports appear without anyone updating the site
- Standardized inconsistent neighborhood names so form responses match the city's boundaries
- Designed a map colored by the metric staff choose, with filters by date, community, and activity
- Returned only counts from the data endpoint, never names or contact details, because the dashboard is public
- Documented the setup so staff could maintain it after the internship

### MortgageMatch: exploring mortgage lending in Illinois

For a Data for Decisions team project at UChicago, I helped develop [MortgageMatch](https://github.com/gmedranotorres/mortgagematch), an interactive dashboard of mortgage approval and denial patterns across Illinois ([live demo](https://mortgagematch.onrender.com); the first visit can take a minute to wake up). My copy includes fixes I made after the course, such as a corrected Census join and income filter.

- Combined application-level Home Mortgage Disclosure Act (HMDA) records, county indicators from the Census American Community Survey, and HMDA lender data
- The pipeline downloads, cleans, and merges the sources, and builds approval outcomes, income ranges, and loan amount bands
- Users filter applicants by age and income and compare outcomes across counties, lenders, and income groups

</details>

<details>
<summary><b>The path that brought me here</b></summary>

I began my career in Peru, where I studied fisheries engineering and researched food technology and the sustainable use of aquatic resources. My undergraduate research studied how a clay-derived additive affects the texture and stability of gel products made from giant squid (*Dosidicus gigas*), asking how an abundant marine resource can become a higher-value product. A semester in Spain added hands-on food-science research.

I then moved into business intelligence at Teleperformance Peru (2021–2025) and Baufest Peru (2025), where I:

- Extracted and transformed data from SQL sources
- Built and maintained more than 30 Power BI dashboards (20+ at Teleperformance, 10 at Baufest), with measures and indicators in DAX
- Turned stakeholder questions into measurable reporting requirements
- Explained findings to colleagues with different levels of technical experience

That experience taught me that a dashboard is only valuable when its definitions are trustworthy and its audience knows what to do with the information. Since moving to Chicago, I have also interned with COFI and tutored K–8 students through UChicago's Neighborhood Schools Program. At UChicago, I am bringing these parts of my background together to work on environmental and public-sector questions, especially enforcement, resource allocation, and access to services.

</details>

<details>
<summary><b>Questions that motivate me</b></summary>

- How can environmental monitoring data lead to stronger enforcement and better policy?
- Where are public services or community outreach failing to reach the people who need them?
- When can machine learning improve targeting while keeping decisions transparent?
- How can maps make geographic inequality easier to see and address?

</details>

<details>
<summary><b>How I approach a project</b></summary>

1. **Begin with the decision.** Who needs the analysis, and what should they be able to do with it?
2. **Examine the data honestly.** Missing values, inconsistent definitions, and duplicates come before modeling.
3. **Build a traceable workflow.** Someone else should be able to follow every step and assumption.
4. **Challenge the result.** Is the interpretation supported by the evidence?
5. **Deliver for the audience.** A model, map, dashboard, or written explanation, always in a form its users can use.

</details>

---

I work in Spanish and English, and I especially value projects where technical teams work closely with researchers, policymakers, and community organizations. Thanks for stopping by!
