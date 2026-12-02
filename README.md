# Student Performance in Mathematics

[View the project website](https://aaravrollsdice-netizen.github.io/advanced-math-student-performance/)

## Research question

How are weekly study time and absences related to students' final maths grades?

## Data source

This project uses 395 student records from the mathematics file in the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student+performance). The notebook downloads the public dataset directly.

## Analyses and findings

1. **Study time and grades.** I compared the average final grade across four weekly study-time groups. Students reporting 5 to 10 hours averaged 11.40 out of 20, the highest group average. Students reporting under 2 hours averaged 10.05. Group sizes varied, and other factors such as prior attainment could help explain the differences.
2. **Absences and grades.** The Pearson correlation was 0.034, indicating very little linear association between the total number of absences and final maths grades in this sample.

## Reproduce the analysis

Open [the notebook](Student_Performance_Advanced_Math.ipynb) in Google Colab or Jupyter and run all cells. The Python dependencies are pandas, requests and matplotlib. The notebook generates both figures.

- [Study time and grades (PDF)](study_time_and_grades.pdf)
- [Absences and grades (PDF)](absences_and_grades.pdf)

## Repository structure

- `index.html` presents the question, charts and findings.
- `Student_Performance_Advanced_Math.ipynb` downloads the source data and runs both analyses.
- The two PDF files are the exported charts.
