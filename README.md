Dennis 671673

# AI Influence on Students - Power BI Dashboard

## Project Overview

This Power BI dashboard analyzes how students' use of generative AI relates to academic performance, skill retention, study habits, and institutional policy context. The dashboard is built around the question of whether AI usage supports learning outcomes or creates risks such as dependency, reduced retention, or weaker GPA improvement.

## Main Objectives

1. Determine how AI usage correlates with academic improvement or decline.
2. Determine whether heavy AI reliance affects long-term knowledge retention.
3. Compare student outcomes under different institutional AI policies.
4. Determine which disciplines benefit most, or suffer most, from AI adoption.

## Dataset Variables Used

The dashboard uses variables such as:

- `Student_ID`
- `Weekly_GenAI_Hours`
- `Traditional_Study_Hours`
- `Pre_Semester_GPA`
- `Post_Semester_GPA`
- `GPA Change` / `Overall GPA increase/decrease`
- `Skill_Retention_Score`
- `Perceived_AI_Dependency`
- `Prompt_Engineering_Skill`
- `Primary_Use_Case`
- `Institutional Policy`
- `Branch` / discipline category
- `AI Use Category` / `Ai_use_Ordinal`

## Key Transformations

The following transformations were used or recommended in Power Query and Power BI:

| Transformation | Purpose |
|---|---|
| Data type changes | Ensures GPA, scores, hours, and IDs are interpreted correctly. |
| Custom columns | Creates new analytical fields such as GPA change. |
| Conditional columns | Groups AI usage into categories such as light, medium, and heavy users. |
| Binning / intervals | Converts study hours into readable ranges such as 0-3, 4-6, and 7-9 hours. |
| Vectorisation / ordinal encoding | Converts ordered categories such as prompt skill or AI usage level into numeric codes. |
| Slicers | Enables dashboard users to filter by institutional policy, branch, and other categories. |
| Matrices and grouped summaries | Allows comparison of outcomes across policy, branch, and AI-use groups. |

## Suggested Measures

Use measures instead of raw sums for GPA and score analysis.

```DAX
Total Students = DISTINCTCOUNT('YourTable'[Student_ID])
Average GenAI Hours = AVERAGE('YourTable'[Weekly_GenAI_Hours])
Average Traditional Study Hours = AVERAGE('YourTable'[Traditional_Study_Hours])
Average Pre GPA = AVERAGE('YourTable'[Pre_Semester_GPA])
Average Post GPA = AVERAGE('YourTable'[Post_Semester_GPA])
Average GPA Change = AVERAGE('YourTable'[GPA Change])
Average Skill Retention = AVERAGE('YourTable'[Skill_Retention_Score])
Average AI Dependency = AVERAGE('YourTable'[Perceived_AI_Dependency])
```

## Dashboard Pages

### Page 1 - Objectives
Introduces the main research objectives of the dashboard.

### Page 2 - GPA Improvement or Decline
Shows how GPA change differs across AI usage levels and prompt engineering skill groups.

### Page 3 - Skill Retention and AI Reliance
Explores whether AI dependency and usage intensity are associated with differences in skill retention.

### Page 4 - Institutional Policy Comparison
Compares AI hours, traditional study hours, perceived AI dependency, and skill retention under different institutional policy settings. Includes a slicer for institutional policy and a chart showing primary AI use cases.

### Page 5 - Discipline / Branch Comparison
Compares pre-semester and post-semester GPA patterns across branches and AI use levels.

### Page 6 - Insights
Summarizes the key findings from the analysis.

## Main Insights

- GPA improvement appears to decrease as AI usage increases. Heavy AI users show the lowest GPA improvement, while light and medium users show slightly higher improvement.
- Light and medium AI users appear to have better skill retention than heavy users.
- AI use is common across institutional environments, regardless of whether the institutional policy is supportive, neutral, or restrictive.
- Students spend more than 8 hours per week using AI on average, which suggests that generative AI has become a meaningful part of study behavior.
- Differences by discipline exist, but the changes are small. Arts shows the highest improvement, at about 2 percent GPA improvement.

## Recommendations

1. Use average-based measures for GPA and skill scores instead of sums.
2. Keep the AI use categories because they make interpretation easier than raw weekly hours alone.
3. Add slicers for branch, institutional policy, AI use category, and prompt engineering skill.
4. Include a scatter plot of Weekly GenAI Hours against Skill Retention Score to explore the relationship between usage intensity and learning retention.
5. Use matrix visuals to compare outcomes across AI use categories and disciplines.
6. Interpret the dashboard as showing associations, not direct causation.

## How to Open the Project

1. Open Power BI Desktop.
2. Load the `.pbix` file.
3. Refresh the data if needed.
4. Check the data model relationships.
5. Review measures to ensure GPA and score fields are summarized using averages.
6. Use slicers to explore different student groups.

## Notes

- GPA, skill retention, and dependency scores should generally be analyzed using averages.
- Pie charts should only be used for proportions, such as primary AI use case share.
- Bar charts, column charts, matrices, and scatter plots are better for comparison and relationship analysis.
- A map visual is only applicable if the dataset contains geographical fields such as country, county, campus, or region.
