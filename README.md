# COVID-19 Global Data Analysis Using SQL Server

## Project Overview

This project explores and analyzes global COVID-19 cases, deaths, and vaccination trends using SQL Server. The objective is to extract meaningful insights from large-scale healthcare datasets through data exploration, aggregation, joins, window functions, Common Table Expressions (CTEs), temporary tables, and views.

The analysis focuses on understanding the spread of COVID-19 across different countries and continents, evaluating mortality rates, measuring infection rates relative to population, and examining vaccination progress worldwide.

---

## Tools & Technologies

* SQL Server
* Microsoft Excel
* SQL Queries
* Window Functions
* Common Table Expressions (CTEs)
* Temporary Tables
* Database Views

---

## Dataset Information

### CovidDeaths Dataset

Contains information related to:

* Location
* Date
* Population
* Total Cases
* New Cases
* Total Deaths
* New Deaths
* Continent

### CovidVaccinations Dataset

Contains information related to:

* Location
* Date
* New Vaccinations
* Total Vaccinations
* Vaccination Progress

---

## Business Questions Answered

### 1. Total Cases vs Total Deaths

Analyzed the relationship between confirmed COVID-19 cases and reported deaths to estimate mortality rates.

### 2. Total Cases vs Population

Measured the percentage of the population infected in different countries.

### 3. Countries with Highest Infection Rates

Identified countries with the highest infection rates relative to their population.

### 4. Countries with Highest Death Counts

Determined countries reporting the highest number of COVID-19 deaths.

### 5. Death Analysis by Continent

Compared total death counts across continents.

### 6. Global COVID-19 Statistics

Calculated:

* Total Cases
* Total Deaths
* Global Death Percentage

### 7. Vaccination Progress Analysis

Examined vaccination rollouts by calculating cumulative vaccinations and vaccination percentages relative to population.

---

## SQL Concepts Demonstrated

### Data Filtering

```sql
WHERE continent IS NOT NULL
```

### Aggregation Functions

```sql
SUM()
MAX()
COUNT()
```

### Joins

```sql
INNER JOIN
```

### Window Functions

```sql
SUM() OVER(PARTITION BY ...)
```

### Common Table Expressions (CTEs)

```sql
WITH CTE AS (...)
```

### Temporary Tables

```sql
#TempTable
```

### Views

```sql
CREATE VIEW
```

---

## Key Insights

* Infection rates varied significantly across countries.
* Some countries experienced disproportionately high death counts.
* Vaccination campaigns showed different adoption rates across regions.
* Global death percentages provided a high-level view of the pandemic's severity.
* Population size played an important role when comparing infection and mortality statistics.

---

## Database Objects Created

### Views

* PercentPopulationVaccinated
* GlobalDeaths
* Death_by_Continent
* CountryWithHighestDeaths
* HighestInfectionRate
* TotalCasesPercentageInfected
* TotalCasesvsTotalDeaths
* CasesvsDeaths

These views can be reused for reporting, dashboard development, and further analysis.

---

## Learning Outcomes

Through this project, the following SQL skills were strengthened:

* Data exploration and querying
* Data aggregation and summarization
* Multi-table joins
* Window functions
* CTEs
* Temporary tables
* View creation
* Analytical thinking
* Data-driven decision making

---

## Conclusion

This project demonstrates how SQL can be used to transform raw healthcare data into meaningful insights. By analyzing COVID-19 cases, deaths, and vaccination trends, the project showcases practical data analysis techniques commonly used by Data Analysts and Business Intelligence professionals.
