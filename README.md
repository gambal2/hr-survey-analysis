# HR Survey Analysis

About 1,500 government employees in Washington state answered ten questions about their work. I cleaned the responses in Python and Excel and charted them for an HR leadership team. 77% of the answers are positive. The Sheriff's Department is the exception, at 51.5%.

[View the project page](https://gambal2.github.io/hr-survey-analysis/)

![HR Survey Analysis](HR_Survey_Analysis_Thumbnail.png)

## The project

For this guided project I played an HR Associate just hired by the Seattle Department of Public Works. The city had surveyed its employees about job satisfaction, and I was asked to go through the responses and prepare a visual summary for the HR leadership team.

The role is made up but the answers are real. They come from an employee survey by Pierce County, Washington, across 21 departments. The file has 14,725 rows, one per person per question. I did the whole project twice, once in a Jupyter notebook and once in Excel, and both gave me the same numbers.

People are clearest about what's expected of them. That question averages 3.49 out of 4. "I have a best friend at work" is last at 2.60, though it also has the most "Not Applicable" answers, so I wouldn't read too much into it. The one I'd act on is recognition: 35% disagree that they got any praise for good work in the last seven days.

Then I split the results by department. Everyone outside the Sheriff's Department is at 80.9% favorable. Inside it, 73% say they haven't been recognized lately, and only 36% are satisfied with their job.

The survey can't say why. There's no respondent ID, so I can't link one person's answers together, and the file doesn't say how many people in each department were asked. Two departments are also very small, with fewer than 100 responses each across all ten questions.

I also built a project page where you can switch between chart types and look at any department.

**Tools:** Python, pandas, matplotlib, Jupyter, Microsoft Excel, HTML, CSS, JavaScript

## Objectives, tasks and how I solved them

![Raw data preview](screenshots/272.png)

### Objective 1: Explore and profile the data to correct any quality issues

**Calculate the minimum, maximum, count, and number of blanks for each numerical field**<br>
Every value is inside the range it should be. Response is the only field with blanks, 135 of them.

**Remove any records with blank responses**<br>
All 135 are marked Incomplete, so dropping them only removes surveys people didn't finish.

**Remove any records containing duplicate values across all fields**<br>
15 rows were exact copies. That leaves 14,575 records, each with its own Response ID.

**Calculate the count or frequency of each value in the Department and Question fields, and standardize any inconsistencies you find**<br>
The departments were fine. The questions weren't: there were 12 versions of 10 questions. Question 7 was written with both "&" and "and", and question 10 sometimes had a space at the end. You can't see that space in a normal table, so I printed the values with `repr` to find it.

![Record counts before and after cleaning, with the standardized questions](screenshots/273.png)

### Objective 2: Prepare and reformat the data for visualization

**Create a new tab named "Chart Source", and generate a unique list of survey questions**<br>
In Excel, one `UNIQUE` formula returns all ten. In Python, grouping by question does the same job.

**For each question, calculate the count of records associated with each response type (1-4) and the average response, excluding zeros**<br>
`COUNTIFS` and `AVERAGEIFS` in Excel. A zero means Not Applicable, and leaving those in would drag the averages down. There were 394, which leaves 14,181 answers.

**Add new columns to convert the counts into percentages, based on the total responses for 1, 2, 3 or 4**<br>
Each count divided by its question's total. The totals aren't the same for every question, so percentages are the fair way to compare them.

**Copy and paste the data as values, then sort the questions descending by average response**<br>
Pasted values don't update, so I added a check that compares them with the live formulas. They match.

![Questions sorted by average response](screenshots/274.png)

### Objective 3: Visualize the data and identify key insights and recommendations

**Visualize the percentages as a 100% stacked bar chart, showing the question with the highest average response at the top**<br>
"I know what is expected of me at work" is at the top. 93% agree or strongly agree with it.

**Update colors to shades of orange or red for negative responses (1,2), and shades of blue for positive responses (3,4)**<br>
Red and orange for disagree, blues for agree. The darker shade is the stronger opinion.

**Add data labels and remove the x-axis, title and vertical gridlines, then format individual chart elements to improve readability**<br>
With the percentages inside the bars, the axis has nothing left to do. In the notebook I left slices under 3% without a label because the text doesn't fit.

**Based on your findings, what insights or recommendations might you bring to the HR leadership team?**<br>
Start with the Sheriff's Department, and talk to people there before picking a fix. Give supervisors a simple weekly habit for recognizing good work, then check question 3 again in the next survey. I'd also set shared expectations for how supervisors handle performance, since that question is third from the bottom at 2.95.

**Bonus: Modify the chart to vertically align the bars so that positive responses skew to the right and negative responses skew to the left**<br>
Each bar starts with an invisible segment that pushes it across until disagree and agree meet on the same line. The calculated column is the largest negative share minus that question's own.

![Survey results as a Likert chart](screenshots/275.png)

### Final project question

**For survey question #10, how many respondents answered either 1 (strongly disagree) or 2 (disagree)?**<br>
345. That's 96 who strongly disagree and 249 who disagree, or 24% of the 1,452 people who rated their job satisfaction.

### Project page

![Project page](screenshots/271.png)

## Files

| File | What it is |
|---|---|
| `HR Survey Analysis.ipynb` | The full analysis in Python, with outputs |
| `HR Survey Analysis.xlsx` | The same analysis in Excel, with live formulas |
| `HR Employee Survey Responses.xlsx` | The raw data |
| `index.html` | The project page |
| `Project_Writeup.md` | The write-up on its own |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook "HR Survey Analysis.ipynb"
```

Keep the raw data file in the same folder as the notebook.

## Data

Employee survey responses from Pierce County, WA, from the [Maven Analytics dataset](https://mavenanalytics.io/data-playground/employee-survey-responses). This was a guided project.
