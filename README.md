# telecom-churn-analysis
Exploratory data analysis of 7,043 telecom customers in Python (pandas, matplotlib, seaborn). Shows who churns and when, with insights on contract, tenure and services, plus retention recommendations.

# Telecom Customer Churn Analysis

I wanted to find out which customers leave a telecom company and when. I went through a dataset of 7,043 customers and compared the ones who left with the ones who stayed.

# What I found
1,869 of 7,043 customers left. That is about 26.5%, or roughly 1 in 4.
Contract type made the biggest difference. 43% of month-to-month customers left, against 11% on one-year contracts and 3% on two-year contracts.
Most people leave in their first year. Churn is 47.4% in the first 12 months and 6.6% after five years.
Fiber optic customers left more often (42%) than DSL customers (19%). Fiber on a month-to-month contract was the worst group, with 54.6% gone.
Customers with online security or tech support left much less (about 15%) than customers without them (about 42%).
Electronic check payers (45%) and senior citizens (42%) also left more. Gender made no difference.

These are patterns in the data. They don't prove what causes someone to leave.

# What I did

I cleaned the data in Excel and Python (pandas). The TotalCharges column was stored as text, so I converted it to numbers. Then I made charts with matplotlib and seaborn to compare churn across demographics, services, billing and tenure.

A few customers had unusually high total charges or tenure. They turned out to be real long-term customers, so I kept them in.

# Ideas for the business
Offer something to move month-to-month customers onto longer contracts.
Pay more attention to new customers in their first year.
Bundle security and tech support with fiber plans.
Files
churn_analysis.ipynb: the notebook with all the code and charts
docs/: a written walkthrough and the slides

# Run it yourself
Install the libraries: pip install pandas matplotlib seaborn jupyter
Save the dataset as telecom_customer.csv in the same folder as the notebook.
Open the notebook and run the cells from top to bottom.
Data


What I want to do next
Work out how much monthly revenue is lost to churn.
Build a model that predicts which customers are likely to leave.
