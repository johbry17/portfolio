# SQL Field Notes: Project Outlines

## 1. The City Has a Complaint Department
*What can a city's 311 service requests tell us about how government works, what residents care about, and where public services fall short?*

### Concept
Investigate municipal 311 service requests to understand the geographic and temporal distribution of public service demands and how effectively government responds. Use complaint records as an imperfect administrative record of the relationship between residents and local government.

A central analytical distinction: 311 records measure reported problems, not necessarily the prevalence of underlying problems. Reporting behavior, awareness, access, and expectations all influence what gets recorded.

### Research Questions
- What types of problems generate the most service requests?
- How does service demand vary across neighborhoods?
- Are there seasonal, temporal, or long-term patterns?
- How long does government take to resolve different types of requests?
- Do response and resolution times vary geographically?
- Are certain service categories consistently slower to resolve?
- How might reporting behavior influence observed geographic patterns?

### Data Sources
- DC 311 Service Requests: https://opendata.dc.gov/
- Census American Community Survey: https://www.census.gov/programs-surveys/acs
- DC neighborhood boundaries and geographic data: https://opendata.dc.gov/
- Potential supplementary agency performance and budget data.

### Methodology
1. Import and organize 311 records in PostgreSQL.
2. Inspect data types, historical coverage, duplicates, missing values, and inconsistencies.
3. Standardize categories, dates, geographic identifiers, and resolution fields.
4. Integrate Census population and demographic data.
5. Develop analytical SQL queries using JOINs, CTEs, window functions, CASE expressions, date functions, conditional aggregation, and percentiles.
6. Normalize request counts by population where appropriate.
7. Analyze geographic and temporal patterns using Python/R and GIS tools.
8. Validate findings and document limitations.

### Potential Visualizations
- Service requests by category and neighborhood.
- Requests per 1,000 residents.
- Monthly and annual demand trends.
- Resolution-time distributions by service category.
- Neighborhood comparisons of median resolution times.
- Agency performance comparisons.
- Service category versus neighborhood heatmap.

### Narrative Structure
1. **The City's Inbox:** What residents ask government to fix.
2. **The Geography of Complaints:** Where requests originate and how demand varies.
3. **The Government's Response:** How quickly different problems are addressed.
4. **Reading Between the Complaints:** What the data reveals, obscures, and cannot establish.

### Technical Demonstrations
- PostgreSQL relational database design.
- Multi-table joins and data integration.
- CTEs, window functions, and complex aggregations.
- Date/time analysis.
- Data cleaning and validation.
- Indexing and query optimization.
- Geographic aggregation and potentially PostGIS.

### Deliverables
- Quarto Field Note: Overview, Analysis, Data, Methods.
- PostgreSQL schema and reproducible SQL scripts.
- Data dictionary and source documentation.
- Maps and visualizations.
- GitHub repository and README.

### Portfolio Relevance
Urban analytics, civic technology, public-sector performance measurement, geographic analysis, policy research, and applied SQL.

---

## 2. The Geography of America's Great Outdoors
*Who has access to America's public lands, where are recreational opportunities concentrated, and what does the geography of public lands tell us about environmental equity?*

### Concept
Investigate the geographic distribution, accessibility, and use of America's public lands. Examine how protected areas and recreational opportunities relate to population centers, demographics, visitation, and regional geography.

The central distinction: geographic proximity is not the same as practical accessibility. Roads, transit, terrain, entry restrictions, and facilities all influence whether people can actually use public lands.

### Research Questions
- Where are federally managed public lands concentrated?
- How does public land distribution relate to population distribution?
- Which population centers have relatively easy access to recreational opportunities?
- Which parks receive the most visitors, and how has visitation changed?
- How does visitation relate to park size and infrastructure?
- Are recreational opportunities concentrated in particular regions?
- How does access vary across communities with different demographic characteristics?

### Data Sources
- National Park Service Visitor Use Statistics: https://irma.nps.gov/Stats/
- NPS GIS data: https://irma.nps.gov/DataStore/
- USGS Protected Areas Database (PAD-US): https://www.usgs.gov/programs/gap-analysis-project/science/pad-us-data-overview
- Census American Community Survey: https://www.census.gov/programs-surveys/acs
- Census TIGER/Line geographic data: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html
- Bureau of Land Management: https://www.blm.gov/
- US Forest Service: https://www.fs.usda.gov/

### Methodology
1. Acquire park boundaries, protected-area data, annual visitation statistics, and Census population data.
2. Design a relational PostgreSQL database with appropriate geographic identifiers.
3. Use PostGIS to manage spatial data and perform geographic analysis.
4. Standardize park identifiers, reconcile geographic datasets, and investigate overlapping protected areas.
5. Distinguish public access from protected status and account for differences in land management categories.
6. Use SQL for relational joins, CTEs, window functions, rankings, annual trends, spatial joins, proximity calculations, and area calculations.
7. Analyze accessibility and visitation patterns using Python/R and GIS tools.
8. Validate findings and document methodological limitations.

### Potential Visualizations
- Map of federally managed public lands by category.
- Public land acreage by state or region.
- National park visitation rankings.
- Historical visitation trends.
- Population within 25, 50, or 100 miles of public lands.
- Map of population centers and nearby recreational opportunities.
- Public land acreage relative to regional population.
- Regional comparisons of visitation relative to park size.

### Narrative Structure
1. **A Nation of Public Lands:** Where America's public lands are located and how much territory they encompass.
2. **The Geography of Access:** How public lands relate to where Americans live.
3. **The Places People Actually Visit:** What visitation data reveals about recreational use.
4. **Public Land, Public Opportunity:** What accessibility and visitation patterns reveal about the distribution of recreational resources.

### Technical Demonstrations
- PostgreSQL relational database design.
- PostGIS spatial database management.
- Spatial joins and geographic intersections.
- Distance and proximity calculations.
- CTEs and window functions.
- Multi-source data integration.
- Temporal analysis and geographic aggregation.
- Data validation and reproducibility.

### Deliverables
- Quarto Field Note: Overview, Analysis, Data, Methods.
- PostgreSQL/PostGIS database schema and SQL scripts.
- Data dictionary and source documentation.
- Maps and interactive geographic visualizations.
- Reproducible analytical workflow.
- GitHub repository and README.

### Portfolio Relevance
Environmental analysis, GIS, spatial databases, conservation, public land management, recreational accessibility, and environmental policy.

---

## 3. Project Comparison and Sequencing

| Dimension | City Complaints | Great Outdoors |
|---|---|---|
| Primary discipline | Urban policy | Environmental policy |
| Central theme | Public service delivery | Public resource access |
| SQL | Very strong | Very strong |
| PostGIS | Useful | Central |
| Data integration | 311, ACS, boundaries | NPS, PAD-US, ACS, GIS |
| Storytelling | Government and residents | Geography and opportunity |
| Policy relevance | High | High |
| Complexity | Moderate | Moderate–high |
| Portfolio differentiation | Civic data / urban analytics | Environmental GIS / spatial analytics |

### Recommended Sequence

**First: The City Has a Complaint Department**

Establish a strong applied SQL project demonstrating relational database design, data integration, analytical querying, validation, and public-sector research.

**Second: The Geography of America's Great Outdoors**

Build on the first project with spatial databases and PostGIS, demonstrating a meaningful expansion into geographic data engineering and environmental analysis.

### Overall Portfolio Objective

Both projects should demonstrate the ability to:
- Formulate meaningful research questions.
- Acquire and integrate real-world datasets.
- Design and query relational databases.
- Use SQL as a substantive analytical tool.
- Validate results and acknowledge uncertainty.
- Translate complex findings into accessible visualizations and narratives.
- Produce reproducible, well-documented research.

The objective is not to demonstrate SQL syntax in isolation. It is to demonstrate the ability to use PostgreSQL to investigate real-world problems and communicate defensible findings.