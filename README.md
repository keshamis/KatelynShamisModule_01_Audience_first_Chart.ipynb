# KatelynShamisModule_01_Audience_first_Chart.ipynb
Visulization and Intended Audience
    This examines how workshop attendance varies across neighborhoods.
    The intended audience is a community-event coordinator.
Data Source and Restrictions
    The data represents workshop attendance and seating capacity.
    The data represents an example and is not atual observations.
Project Files
  KatelynShamisModule_01_Audience_First_Chart.ipynb contains the Python code 
  tableau_workshops_tidy.csv contains the file exported from Python to use in Tableau
  KS Tableau Mod2.twb contains the comparison to Google Colab 
  m01_claim_check.csv used to compare Python and Tableau results 
  m01_after_chart.png contains visualization of attendance in November 2026 
  README.md contains explanation of data
Python Notebook Link
  Open the Colab notebook: https://colab.research.google.com/drive/1qOV9GBtVQyyXaCkIjF4JWH-LuN3EQol-?authuser=1#scrollTo=2a008d59
  Run all
  Locate outputs 
Chart Selection and Tableau Filters
  The selected chart month and year is November 2026
  The dimension is Neighborhood 
  The Tableau data source is: tableau_workshops_tidy.csv
  The comparison uses neighborhood as the matching dimension. The attendance is compared using the corresponding Python and Tableau values. 
  Tableau aggregation is SUM(Attendance Visits)
Python and Tableau Claim Check
  The claim check compares the Python attendance to the actual Tableau values for each neighborhood.
  The comparison worksheet includes: Neighborhood, Checked Python Value, Actual Tableau Value, and Difference 
  The expected result is that the Python and Tableau values have a difference of 0 for each neighborhood when the same data, filters, and aggregation are used.
  The comparison and supporting worksheet evidence are included in the Tableau workbook.
Tableau Evidence
    Tableau workbook: KS Tableau Mod2.twb
    The workbook contains the selected November 2026 chart and the Python and Tableau comparison worksheet. 
This repository documents the November 2026 Tableau visualization and Python claim-check process for comparing workshop attendance across neighborhoods. 
