# Data Jobs Dashboard 2

A Power BI dashboard analyzing data jobs to help job seekers understand the job market and make informed decisions.

You can find the dashboard file [here](Salary_Dashboard_2.pbix).

**Skills used in this project**:
- **Dashboard design**: The dashboard was created to provide a visually appealing overview of most important metrics.
- **Data modeling**: The data was structured to allow for efficient analysis and visualization and insights.
- **Power Query**: Data was transformed and cleaned using Power Query to ensure accuracy and relevance.

![schedule_dim_steps](../assets/schedule_dim_steps.png)
![skills_steps](../assets/skills_steps.png)
- **DAX calculations**: Used to create measures and calculated columns for advanced analytics. For example, the following are the calculations for Job Count Score and Job Count Score Worldwide:
```DAX
Job Count Score = 
CALCULATE(
    DISTINCTCOUNT(job_postings_fact[job_title_short]),
    ALL(job_postings_fact)
)*
DIVIDE(
    COUNTROWS(job_postings_fact),
    CALCULATE(
        COUNTROWS(job_postings_fact),
        ALL(job_postings_fact[job_title_short])
    )
)
```
```dax
Job Count Score Worldwide = 
CALCULATE(
    [Job Count Score],
    ALL(job_postings_fact[job_country])
)
```

## Overview

![dashboard_2](../assets/dashboard_2.png)

The second dashboard was designed to provide the most important metrics at a glance. It includes comparisons between different jobs such as average skills required or job count score (count of distinct jobs * count of jobs for the tiltle / all jobs, 1 meaning it's the average), as well as providing the ability to narrow down to a country and compare the job market in that country to the global one. The dashboard also includes a combined chart showcasing the 10 most common skills required for the job, as well as their average salary.