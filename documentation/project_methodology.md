# FieldTrack Operations Analysis: Project Methodology

## 1. Project Background

FieldTrack Operations Analysis examines how field assignments are completed, how delivery timelines perform, and how operational resources are used across eight Nigerian states.

The project uses a fictional field operations dataset to demonstrate how Excel can support operational monitoring, performance assessment, and decision-making.

## 2. Project Objectives

The analysis aimed to:

- Measure assignment completion across states and activity types.
- Examine field officer performance.
- Assess whether completed assignments met their deadlines.
- Compare actual output against assigned targets.
- Examine transport expenditure across states and activities.
- Identify operational areas requiring management attention.

## 3. Dataset Description

The original dataset contained 1,512 records and 13 columns.

After removing 12 exact duplicate records, the working dataset contained 1,500 unique assignments.

The dataset included assignment identifiers, field officers, locations, activity types, dates, assignment status, output targets, actual output, supervisors, and transport expenditure.

All records, names, locations, and organisations in this project are fictional. The dataset does not represent actual programme operations.

## 4. Data Preparation and Quality Checks

I used Microsoft Excel and Power Query to prepare the dataset for analysis.

The preparation process included:

1. Removing 12 exact duplicate records by comparing all columns.
2. Standardising text entries and correcting inconsistent capitalisation and spacing.
3. Standardising assignment status into four categories: COMPLETED, IN PROGRESS, DELAYED, and CANCELLED.
4. Converting date fields into date format.
5. Converting numerical fields into appropriate numeric formats.
6. Checking missing values across important fields.
7. Reviewing date consistency and checking for invalid date sequences.
8. Creating calculated fields for timeliness and target achievement.

Missing values were retained where replacing them would have introduced unsupported information.

For example, assignments without completion dates were not treated as completed assignments.

## 5. Calculated Measures

### Assignment Completion Rate

Completion Rate = Completed Assignments / Total Assignments × 100

This measure shows the proportion of all recorded assignments marked as completed.

### On-Time Completion Rate

On-Time Rate = On-Time Completed Assignments / Assessable Completed Assignments × 100

Assignments classified as "Cannot Assess" were excluded from this calculation because their timeliness could not be established.

### Target Achievement

Target Achievement = Actual Units / Target Units × 100

This measure compares actual output with the assigned target for completed assignments with valid target and output values.

The analysis uses the average of individual assignment achievement ratios. It is not a weighted achievement rate based on total output.

### Transport Expenditure

Transport expenditure was analysed using recorded transport costs. Records with missing transport costs were excluded from expenditure totals and averages.

## 6. Analytical Approach

I used Excel PivotTables to examine operational performance across different dimensions.

The analysis covered:

- State-level assignment completion.
- Activity-level completion rates.
- Field officer assignment outcomes.
- Transport expenditure by state and activity.
- On-time completion by activity type.
- Average target achievement by activity type.

I then used the results to build an Excel dashboard containing key performance indicators and charts.

## 7. Key Findings

The cleaned dataset produced the following results:

| Indicator | Result |
|---|---:|
| Total assignments | 1,500 |
| Completed assignments | 954 |
| Overall completion rate | 63.60% |
| Delayed assignments | 189 |
| Recorded transport expenditure | ₦52,225,043 |
| Assessable completed assignments | 945 |
| On-time completed assignments | 406 |
| On-time completion rate | 42.96% |
| Average target achievement | 100.71% |

Additional findings:

- Bauchi, Kogi, and Taraba recorded the highest state completion rates at 66%.
- Follow-Up Visits recorded the lowest on-time completion rate at 34.97%.
- Facility Support recorded the highest on-time completion rate at 46.45%.
- Training recorded the highest average target achievement at 101.36%.
- Data Verification recorded the lowest average target achievement at 99.47%.
- Taraba recorded the highest average transport cost per assignment at approximately ₦36,454.

## 8. Operational Recommendations

Based on the findings, the following actions are recommended:

1. Review the causes of delayed assignments, especially Follow-Up Visits.
2. Examine differences in field delivery performance across states.
3. Investigate operational practices associated with stronger completion rates.
4. Review transport planning in locations with higher average expenditure.
5. Monitor actual output against targets throughout implementation.
6. Improve the completeness of assignment records, especially officer, supervisor, output, and transport fields.

These recommendations identify areas for further investigation. The dataset does not establish the causes of the observed performance differences.

## 9. Limitations

This project uses synthetic data. Its findings demonstrate an analytical approach rather than actual organisational performance.

Other limitations include:

- Missing values in selected fields.
- No independent evidence to verify recorded assignment outcomes.
- No additional information explaining why assignments were delayed or cancelled.
- Transport expenditure analysis excludes records with missing costs.
- Target achievement is based on the average of individual assignment ratios, not a weighted total-output calculation.

## 10. Tools Used

- Microsoft Excel
- Power Query
- Excel PivotTables
- Excel Charts and Dashboard

## 11. Project Outcome

The project demonstrates how raw operational records can be transformed into structured information for performance monitoring.

It combines data preparation, operational analysis, performance measurement, and dashboard reporting to support practical management decisions.
