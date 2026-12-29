# FieldTrack-Operations-Analysis
An Excel-based analysis of field operations, examining assignment completion, staff performance, delivery timelines, target achievement and transport expenditure.


## Project Overview

FieldTrack Operations is a data analytics project built around a fictional field operations programme. It examines how assignments are distributed and completed across different states, activities and field officers.

The project uses a synthetic dataset of 1,500 unique field assignments to investigate operational performance, identify delivery gaps and assess how well completed activities meet their planned targets.

I developed this project to explore a practical question: how can organisations use operational data to understand field performance and make better management decisions?

Rather than focusing only on summary figures, the analysis examines several dimensions of performance, including completion rates, timeliness, output achievement and transport expenditure.

## Business Problem

Organisations that coordinate field activities often manage assignments across multiple locations, teams and activity types. Tracking the number of assignments completed provides useful information, but it does not tell the whole story.

Management also needs to understand:

- Which locations have stronger or weaker completion rates?
- Which activities experience more delays?
- How does performance differ across field officers?
- How much does field transportation cost?
- Are completed assignments meeting their planned output targets?
- Are assignments being completed within their expected timelines?

Without examining these indicators together, managers risk overlooking operational weaknesses that affect programme delivery.

This project uses Excel to examine these questions and present the findings in a format that supports operational decision-making.

## Project Objectives

The main objectives were to:

1. Prepare an operational dataset for analysis by addressing duplicates, inconsistent entries and data quality issues.
2. Measure assignment completion across states and activity types.
3. Compare performance across field officers.
4. Examine completion timeliness against planned deadlines.
5. Assess actual output achievement against assignment targets.
6. Analyse transport expenditure across states and activities.
7. Present the findings through an interactive Excel dashboard and practical recommendations.

## Analytical Questions

The analysis was guided by seven questions:

1. Which states recorded the highest and lowest assignment completion rates?
2. Which activity types had stronger or weaker completion performance?
3. How did completion rates differ across field officers?
4. How did transport expenditure vary across states and activities?
5. Which activities recorded the highest number of late assignments?
6. How well did completed assignments meet their planned output targets?
7. What operational improvements should management consider based on the findings?

## Dataset Description

The project uses a fictional dataset created to represent field assignment operations in Nigeria.

The original dataset contained 1,512 records. It included 1,500 unique assignments and 12 repeated records, which were identified and removed during data preparation.

The dataset contains 13 original columns:

| Column | Description |
|---|---|
| Assignment_ID | Unique assignment reference |
| Field_Officer | Officer responsible for the assignment |
| State | State where the activity took place |
| LGA | Local Government Area |
| Activity_Type | Type of field activity |
| Assignment_Date | Date the assignment was issued |
| Due_Date | Expected completion deadline |
| Completion_Date | Recorded completion date |
| Status | Assignment status |
| Target_Units | Planned output |
| Actual_Units | Recorded output |
| Supervisor | Assigned supervisor |
| Transport_Cost_NGN | Recorded transportation expenditure in naira |

The dataset includes eight Nigerian states: Adamawa, Bauchi, Benue, Gombe, Kogi, Nasarawa, Plateau and Taraba.

It covers six activity types: Community Meeting, Data Verification, Facility Support, Follow-Up Visit, Household Visit and Training.

All records, names, organisations and operational figures are fictional. The dataset does not contain real programme or beneficiary information.

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data analysis, calculations and reporting |
| Power Query | Data preparation, transformation and validation |
| PivotTables | Performance summaries and comparisons |
| Excel formulas | Completion rates, achievement ratios and other calculations |
| Excel Charts | Visual presentation of operational findings |

## Data Preparation

Before beginning the analysis, I reviewed the dataset to identify issues that could affect the reliability of the results.

The preparation process included the following steps.

### 1. Duplicate Identification

The original dataset contained 12 repeated records.

I checked the complete records and removed exact duplicates, reducing the dataset from 1,512 to 1,500 unique assignments.

### 2. Text Standardisation

Several text fields contained inconsistent capitalisation, spacing and status labels.

I standardised relevant text columns and consolidated status variations into consistent categories:

- COMPLETED
- IN PROGRESS
- DELAYED
- CANCELLED

This made it easier to group and compare records during analysis.

### 3. Missing Value Assessment

I identified missing values in several fields:

| Field | Missing Records |
|---|---:|
| Field_Officer | 8 |
| LGA | 10 |
| Actual_Units | 12 |
| Transport_Cost_NGN | 9 |

Missing values were not automatically replaced with invented information.

Records with missing officer names were retained in the overall assignment totals but excluded from individual officer comparisons.

Missing transport costs were excluded from cost calculations.

### 4. Date Validation

I converted the assignment, due and completion date fields into date formats.

I also checked the relationship between assignment dates and completion dates.

A validation column was used to identify completed assignments with missing or invalid date relationships. The available records returned valid completion dates or no completion date, with no completion date earlier than its assignment date.

### 5. Numeric Validation

Target units, actual units and transport expenditure were converted into appropriate numeric formats.

I checked the numeric fields for errors and negative values.

### 6. Additional Analytical Fields

Two calculated fields were introduced to extend the analysis.

Timeliness:

This compares the completion date with the due date for completed assignments.

- On Time: Completed on or before the due date.
- Late: Completed after the due date.
- Cannot Assess: Required date information is missing.

Target Achievement:

This compares actual output with planned output for completed assignments.

The calculation uses:

Target Achievement = Actual Units / Target Units

Values below 100% indicate output below target. Values above 100% indicate output above target.

## Analysis and Findings

The cleaned dataset contained 1,500 unique assignments.

The analysis covered six main areas.

### 1. State Performance

The analysis compared total assignments, completed assignments and completion rates across the eight states.

| State | Total Assignments | Completed | Completion Rate |
|---|---:|---:|---:|
| Adamawa | 210 | 126 | 60% |
| Bauchi | 200 | 131 | 66% |
| Benue | 189 | 119 | 63% |
| Gombe | 197 | 129 | 65% |
| Kogi | 175 | 116 | 66% |
| Nasarawa | 164 | 104 | 63% |
| Plateau | 177 | 105 | 59% |
| Taraba | 188 | 124 | 66% |

Key finding:

Bauchi, Kogi and Taraba recorded the highest completion rates at approximately 66%. Plateau recorded the lowest rate at approximately 59%.

This comparison helps identify locations where management might review assignment planning, supervision and delivery processes.

### 2. Activity Performance

This analysis examined completion rates across the six activity types.

| Activity Type | Total Assignments | Completed | Completion Rate |
|---|---:|---:|---:|
| Community Meeting | 248 | 170 | 68.55% |
| Data Verification | 240 | 149 | 62.08% |
| Facility Support | 258 | 155 | 60.08% |
| Follow-Up Visit | 261 | 165 | 63.22% |
| Household Visit | 259 | 167 | 64.48% |
| Training | 234 | 148 | 63.25% |

Key finding:

Community Meetings recorded the highest completion rate at approximately 68.55%, while Facility Support recorded the lowest at approximately 60.08%.

This difference suggests that management should examine whether certain activity types require different scheduling, staffing or coordination arrangements.

### 3. Field Officer Performance

I compared assignment completion across field officers using assignment counts and completion rates.

Selected findings:

- Fatima Sani recorded the highest completion rate at approximately 71.91%.
- Grace Peter followed at approximately 71.11%.
- Hauwa Bello recorded approximately 70.19%.
- David Eze recorded the lowest completion rate at approximately 53.33%.

Eight assignments had missing officer names. These records remained in the overall dataset but were excluded from individual officer comparisons.

Key finding:

Performance differed across officers. These differences provide a starting point for reviewing workload distribution, assignment complexity and supervisory support.

The figures should not be treated as a direct measure of individual effectiveness without considering differences in assigned workloads and operating conditions.

### 4. Transport Expenditure

The transport analysis examined total and average recorded transportation costs across states and activity types.

Total recorded transport expenditure was ₦52,225,043.

State-level findings:

| State | Total Transport Cost | Average Transport Cost |
|---|---:|---:|
| Adamawa | ₦7,073,457 | ₦34,007 |
| Bauchi | ₦6,370,204 | ₦32,173 |
| Benue | ₦6,501,884 | ₦34,769 |
| Gombe | ₦7,164,560 | ₦36,368 |
| Kogi | ₦6,287,227 | ₦36,342 |
| Nasarawa | ₦5,711,349 | ₦34,825 |
| Plateau | ₦6,299,464 | ₦35,590 |
| Taraba | ₦6,816,898 | ₦36,454 |

Key finding:

Gombe recorded the highest total transport expenditure at ₦7,164,560. Taraba recorded the highest average transport cost at ₦36,454, while Bauchi recorded the lowest average at ₦32,173.

The analysis also showed differences in transport expenditure across activity types.

These figures help management identify where further cost reviews and transport planning might be useful. They do not establish that higher transport expenditure causes better or worse assignment completion.

Nine records had missing transport costs, so the reported expenditure represents recorded costs only.

### 5. Timeliness Performance

This analysis compared completion dates with planned deadlines for completed assignments.

The results were:

| Timeliness Category | Assignments |
|---|---:|
| On Time | 406 |
| Late | 539 |
| Cannot Assess | 9 |
| Total Completed Assignments | 954 |

Of the 954 completed assignments, 945 had sufficient date information for assessment.

Approximately 42.96% of assessable completed assignments were finished on time.

Activity-level findings:

| Activity Type | On-Time Rate |
|---|---:|
| Community Meeting | 41.42% |
| Data Verification | 46.26% |
| Facility Support | 46.45% |
| Follow-Up Visit | 34.97% |
| Household Visit | 45.78% |
| Training | 43.45% |

Key finding:

Follow-Up Visits recorded the weakest on-time performance at approximately 34.97%. Facility Support recorded the highest at approximately 46.45%.

The results indicate that assignment completion and timely delivery are separate performance measures. An assignment can be completed while still missing its deadline.

### 6. Target Achievement

This analysis measured actual output against planned targets for completed assignments.

| Activity Type | Completed Assignments | Average Target Achievement |
|---|---:|---:|
| Community Meeting | 170 | 100.00% |
| Data Verification | 149 | 99.47% |
| Facility Support | 155 | 101.21% |
| Follow-Up Visit | 165 | 101.05% |
| Household Visit | 167 | 101.17% |
| Training | 148 | 101.36% |
| Overall | 954 | 100.71% |

Key finding:

Completed assignments recorded an average target achievement of 100.71%.

Training recorded the highest average achievement at approximately 101.36%, while Data Verification recorded the lowest at approximately 99.47%.

The results suggest that completed assignments generally met their planned output targets. However, meeting an output target does not automatically mean that an assignment was completed on time or met quality expectations.

## Overall Operational Insights

Three important observations emerged from the analysis.

First, completion rates differed across states and activity types. This provides a basis for reviewing how assignments are planned, allocated and supervised.

Second, output achievement was generally close to or above planned targets, but timeliness remained a challenge. Only 406 of the 945 completed assignments with assessable dates were completed on time.

Third, transport expenditure varied across locations and activity types. These differences deserve further review alongside assignment volume and operating requirements.

Together, these findings show why operational performance should be assessed through multiple indicators rather than completion counts alone.

## Recommendations

Based on the findings, I recommend the following management actions:

1. Review Follow-Up Visit scheduling and coordination to understand why it recorded the weakest on-time performance.
2. Examine Facility Support delivery processes, as it recorded the lowest overall completion rate.
3. Review assignment distribution and supervision across states, particularly where completion rates are lower.
4. Investigate differences in officer performance alongside workload, assignment difficulty and available support.
5. Review transport planning and expenditure patterns before making cost adjustments.
6. Strengthen deadline monitoring through regular tracking of assignments approaching their due dates.
7. Continue monitoring output achievement while introducing separate checks for quality and timeliness.
8. Improve record completeness, especially officer names, location information, actual output and transport expenditure.

These recommendations identify areas for management review. Further operational evidence would be needed before attributing the observed performance differences to specific causes.

## Dashboard

The Excel dashboard brings the main performance indicators together.

It includes:

- Assignment completion by state.
- Completion rates by activity type.
- Field officer performance.
- On-time completion by activity.
- Average target achievement.
- Transport expenditure comparisons.

The dashboard is designed to help users move from detailed worksheet analysis to a quick operational overview.

## Project Limitations

This project uses synthetic data. Its findings demonstrate an analytical approach and should not be interpreted as evidence of the performance of a real organisation or programme.

The dataset also has several limitations:

- Some records contain missing information.
- The dataset does not capture all factors that influence field performance.
- Completion rates do not independently measure the quality of delivered activities.
- Target achievement does not establish whether outputs met quality standards.
- Transport expenditure comparisons do not account for all possible differences in distance, terrain or operating conditions.
- The analysis is descriptive and does not establish causal relationships.

These limitations define the scope of the conclusions and identify areas for further investigation.

## How to Use This Project

1. Download the Excel workbook from this repository.
2. Open the workbook using Microsoft Excel.
3. Review the cleaned dataset and analysis worksheets.
4. Explore the PivotTables and dashboard charts.
5. Examine the calculations and findings to understand the analytical approach.

## What This Project Demonstrates

This project demonstrates my ability to:

- Prepare and validate operational datasets.
- Use Power Query for data transformation.
- Apply Excel formulas to operational performance measures.
- Build PivotTables for structured comparisons.
- Analyse completion, timeliness, output achievement and expenditure.
- Develop dashboards for management reporting.
- Interpret analytical findings and translate them into practical recommendations.

The focus was on using data to answer operational questions and support better decisions.



## Project Documentation

For a detailed explanation of the project's objectives, dataset, data preparation process, analytical methods, key findings, and operational recommendations, see the [Project Methodology](documentation/project_methodology.md).

## Author

George Zacharia

Data Analytics | Field Operations | Performance Reporting

---

**Dataset disclosure:** All data used in this project is synthetic and was created for educational and portfolio demonstration purposes.
