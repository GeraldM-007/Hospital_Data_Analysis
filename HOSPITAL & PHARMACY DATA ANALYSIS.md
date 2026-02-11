You are a Junior Data Analyst working a county referral hospital. The hospital management wants to understand patient visits, disease patterns and pharmacy performance. The data provided is messy and comes from different departments.
## Objective
Use power BI to clean, model, analyze and visualize the data to support decision-making
## Deliverables
1. Cleaned and modeled power BI report
2. One-page executive dashboard
3. Short written insights (400-600 words)

## Implementation

### Data cleaning
Verified the data as clean as the tables do not contain blanks, errors or repetition and the text, date and numbers fields are all standardized.

![[Pasted image 20260208151948.png]](attachments/[Pasted image 20260208151948.png])

![[Pasted image 20260208152006.png]](attachments/Pasted image 20260208152006.png)

![[Pasted image 20260208152055.png]](attachments/Pasted image 20260208152055.png)

### Data Modeling
The data is modeled correctly with the relationships also defined correctly

![[Pasted image 20260208153156.png]](attachments/Pasted image 20260208153156.png)

The visits table is the facts table (*Fact: a hospital visit happened)* while the Patients table(provides details about the patient who visited the hospital and the Pharmacy_Transactions table (provide more information about the patient/visit).

The Visits table and the Patients tables are related using the patient ID as every patients visit is recorded using the patients ID. The Visits table is related to the Pharmacy_Transactions table using the Visit ID and not the patient ID as a patient can visit the hospital multiple times and in the multiple times by from the pharmacy thus making visit ID unique and the primary key.

### 1. Which diseases are most common across counties?

![[Pasted image 20260208210818.png]](attachments/Pasted image 20260208210818.png)

Used a visualization of a clustered column chart with counties on the y-axis and count of diagnosed diseases on the X axis.
### 2. Does a higher number of patient visits always lead to higher pharmacy revenue?

![[Pasted image 20260208231723.png]](attachments/Pasted image 20260208231723.png)

Using a clustered column chart of Months against Count of visits using the number of times a visit ID was recorded, we are able to visualize the number of visits in a month. Using a line graph of month against Sum total cost in the pharmacy, we are able to tell amount spent by patients in a month. Combining the two, we are able to observe the trend of number of visits against the total cost spent/pharmacy revenue.
**conclusion:** From the visualization, we can tell that High number of patients does not always lead to higher pharmacy revenue.

### 3. Which departments generate the highest pharmacy costs?

![[Pasted image 20260208212356.png]](attachments/Pasted image 20260208212356.png)

Using a pie chart displaying a sum of total cost by department, we can be able to tell that the Inpatient department generates the highest pharmacy cost as it generates 34.41% of the total costs.

### 4. Are there age groups that consume more medication that others?

To get age groups, first we create a new column in the patients table, categorizing the patients to their age groups using their recorded age.

![[Pasted image 20260208213131.png]](attachments/Pasted image 20260208213131.png)

Obtained WHOs age group classification guide. 

![[Pasted image 20260208213246.png]](attachments/Pasted image 20260208213246.png)

Created a new column named Age_Group in the patients table. Now with the patients classified in age groups, we can now be able to determine which age group consumes more medications than the other.

![[Pasted image 20260208214146.png]](attachmnets/Pasted image 20260208214146.png)

By creating a donut chart showing the count of drag categories bought by each age group, we are able to conclude that the elderly age group consumes more medication is the elderly age group contributing 37.43% of the total drugs sold by the pharmacy. 
### 5. Are some diagnosis associated with longer hospital stays but lower pharmacy spending?

![[Pasted image 20260208220157.png]](attachments/Pasted image 20260208220157.png)

Using a clustered column chart of Diagnosis against length of stay days, we are able to track how long patients diagnosed with a certain disease stayed at the hospital. Combining this with a line chart of Diagnosis against Total cost spent in the pharmacy, we visualize how each disease diagnosis and total days spent compare against spending.

### Dashboard

![[Pasted image 20260211072555.png]](attachments/Pasted image 20260211072555.png)

This dashboard is interactive, allowing users to filter visuals by County, Diagnosis or Time in months. It provides users with KPIs, shows the performance of different drug categories, shows the comparison of different departments in terms of the total visits they get and also the diseases trends over time in months.
